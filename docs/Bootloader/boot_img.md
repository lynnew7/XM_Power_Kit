# boot_img（boot_img.c）

> 组件文档 | 代码行数：443 | 最后核对：`bd51f29`

## 一、总作用

它是 OTA 的**数据搬运层**：解析外部 Flash 上的升级包（带 80 字节包头，或裸 `.bin`），把镜像按 512 字节块擦写进内部 Flash `0x08010000`，最后**回读整段镜像再算一次 CRC** 与包头比对。
同时提供"在 `/ota` 里找待安装包"的 `Boot_FindPackage`——它决定了"用户把编译产物直接丢进 `/ota` 也能升级"这一便利特性。
它是 bootloader 里除了 [boot_ui](boot_ui.md) 之外最大的文件，也是 FSMC/Flash 时序最敏感的一段。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `BOOT_PKG_HEAD_SIZE` | 宏 `80U` | `Inc/boot.h:66` | 包头长度 |
| `boot_pkg_info_t` | 结构体 | `Inc/boot.h:112` | `Boot_Pkg_Load` 的输出结构 |
| `Boot_Pkg_Load` | 函数 | `Inc/boot.h:128` | 解析 + 校验，不做任何写操作 |
| `Boot_Pkg_Flash` | 函数 | `Inc/boot.h:129` | 擦除 → 写入 → 回读校验 |
| `Boot_FindPackage` | 函数 | `Inc/boot.h:133` | 找待安装包路径 |
| `boot_progress_t` | 类型 | `Inc/boot.h:125` | `(stage, percent)`，stage 0=擦除、1=写入、2=回读 |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `bool Boot_Pkg_Load(const char *path, boot_pkg_info_t *info)` | `boot_img.c:103` | 见下方"解析流程"。**只读文件**，成功后 `info->reason = BOOT_PKG_OK` |
| `bool Boot_Pkg_Flash(const char *path, const boot_pkg_info_t *info, boot_progress_t progress)` | `boot_img.c:236` | `HAL_FLASH_Unlock` → 逐扇区擦 `sector_index_of(BOOT_APP_ADDR)…sector_index_of(write_end-1)` → 按 512B 块读文件、末尾补 `0xFF` 到 4 字节对齐、按字 `HAL_FLASH_Program` → `HAL_FLASH_Lock` → **从内部 Flash 回读整段算 CRC** 与 `info->want_crc` 比较（标准或 legacy 任一）。**任何失败都返回 false，不回滚** |
| `bool Boot_FindPackage(char *path, uint32_t size)` | `boot_img.c:400` | ① `f_stat("0:/ota/FW.BIN")` 且不是目录 → 直接返回该路径；② 否则 `f_opendir("0:/ota")` 遍历，跳过目录与 `PREV.BIN/BOOTOK.BIN/REQ.BIN`（不分大小写扩展名 `.bin`），取**第一个**匹配项。`size < 16` 直接 false |
| `static uint32_t sector_index_of(uint32_t addr)` | `boot_img.c:21` | 地址 → 扇区号（见下方扇区表）。**只看地址高位，不校验范围**：≥`0x08060000` 一律返回 7 |
| `static void clear_flash_flags(void)` | `boot_img.c:33` | 清 `EOP/OPERR/WRPERR/PGAERR/PGPERR/PGSERR` |
| `static bool ver_char(uint8_t c)` | `boot_img.c:52` | 版本串合法字符：`0-9`、`A-Z`、`a-z`、`.` |
| `static void ver_feed(ver_scan_t *s, const uint8_t *p, uint32_t n)` | `boot_img.c:59` | 逐字节喂入"裸镜像版本串嗅探"状态机：匹配前缀 `"STM32F407VE."` 后收集合法字符直到遇到非法字符或长度上限（31），之后 `done=1` 不再扫描。被 `Boot_Pkg_Load` 边算 CRC 边调用，**不额外读文件** |
| `static bool name_is_pkg(const char *n)` | `boot_img.c:360` | 排除 `PREV.BIN/BOOTOK.BIN/REQ.BIN`（区分大小写），再判断末 4 字符是否为 `.BIN/.bin/.Bin/.bIn…`（扩展名不区分大小写） |
| `static bool join_ota(char *path, uint32_t size, const char *name)` | `boot_img.c:381` | 拼 `"0:/ota/" + name`，带 `size` 边界保护；**路径超长时静默截断**而不是返回 false |

### 解析流程（`boot_img.c:103` ~ `boot_img.c:233`）

```
f_open(path)                                 失败 → reason=OPEN, false
info->file_size = f_size()
文件 >= 80 字节 且 前 8 字节 == "XMK7OTA1" :
    reason=HEAD; 任一条不满足即 false：
      head_crc == CRC32(前 48 字节)（标准或 legacy）
      load_addr == BOOT_APP_ADDR
      0 < image_size <= BOOT_APP_SIZE
      board[0]==0 或 board 前 15 字节 == "XM_Power_Kit_V7"
    → has_head=1, data_offset=80, image_size/want_crc/version 取自包头
否则按裸 .bin 处理:
    image_size = file_size，要求 1024 <= image_size <= 448KB（否则 reason=EMPTY, false）
    f_lseek(0) 回到文件头
统一：按 512B 块读 image_size 字节，同时算 crc(标准) 与 crc_old(legacy)
      裸镜像状态下同时 ver_feed() 嗅版本串
裸镜像：want_crc = crc；reason=OK；true
有包头：crc 或 crc_old 任一等于 want_crc → reason=OK；否则 reason=CRC, false
```

### 扇区表（`boot_img.c:21-31`）

| 地址区间 | 扇区 | 大小 |
|---|---|---|
| `< 0x08004000` | 0 | 16KB |
| `< 0x08008000` | 1 | 16KB |
| `< 0x0800C000` | 2 | 16KB |
| `< 0x08010000` | 3 | 16KB（OTA 状态记录） |
| `< 0x08020000` | 4 | 128KB |
| `< 0x08040000` | 5 | 128KB |
| `< 0x08060000` | 6 | 128KB |
| 其它 | 7 | 64KB（`0x08060000~0x0807FFFF`） |

## 四、依赖关系

- 依赖：[boot_state](boot_state.md) 的 `Boot_IntFlash_EraseSector`、[boot_crc](boot_crc.md)、`stm32f4xx_hal_flash`、FATFS（`f_open/f_read/f_lseek/f_stat/f_opendir/f_readdir`）、`string.h`
- 被依赖：[boot_ota](boot_ota.md)（`Boot_Pkg_Load`/`Boot_Pkg_Flash`/`Boot_FindPackage`）、[boot_proto](boot_proto.md)（`OTA_APPLY` 先 `Boot_FindPackage` 再 `Boot_Pkg_Load` 校验后写 REQ）

## 五、约束与陷阱

- **回读校验是最后一道门**（`boot_img.c:331-356`）：写完从内部 Flash 重新读 448KB 上限的内容算 CRC，与包头 `image_crc` 比对。**不要因为"写的时候已经校验过"就删掉它**——这是唯一能发现内部 Flash 位翻转/写入不完整的手段。
- **裸镜像的 `want_crc` 是自己算出来的**（`boot_img.c:216`）：裸 .bin 没有可比对的包头，所以"校验通过"只意味着"文件读得完整"，**不保证它是本机固件**。真正决定能不能用的是 [boot_app](boot_app.md) 的向量表检查。
- **裸镜像长度必须 ≥ `RAW_MIN_SIZE`(1024) 且 ≤ 448KB**（`boot_img.c:176`）：误放的 txt/log 因太小被拒；超过 448KB 会被拒（防止写穿到 `0x08080000` 之外）。
- **`board` 校验是"前缀比对"不是全等**：`boot_img.c:148-149` 只比较前 `strlen("XM_Power_Kit_V7")`=15 字节，`board[15]` 可以是任意值。机型串更长时（改机型）必须同时改这个宏，否则**旧包会被新机误接受**。
- **`Boot_Pkg_Flash` 擦除范围按 `write_end` 而不是按包头 `image_size`**：`boot_img.c:243` 先 `(end+3)&~3` 按字补齐再取 `sector_index_of(write_end-1)`。一个 1 字节的越界会多擦一整个扇区——目前无害（应用区都可擦），但**如果将来应用区尾部被挪作他用就会出问题**。
- **擦除失败后不会"回滚已擦的扇区"**：`Boot_Pkg_Flash` 中途失败 → 应用区已经是半新半旧/全 `0xFF` 状态 → `Boot_App_Valid` 会判无效 → 下次上电由 `Boot_Ota_Boot` 第 ③ 段用同一个包或 `PREV.BIN` 续装。**这正是"搬运中途掉电也能恢复"的机制来源**。
- **`s_buffer` 只有 512 字节**（`boot_img.c:18`）：`Boot_Pkg_Flash` 与 `Boot_Pkg_Load` 共用同一块缓冲，**两者不能并发调用**（bootloader 单线程，但改造成多任务时会踩）。
- **`join_ota` 超长静默截断**：`path[64]`，文件名超过约 56 字符会被截断成另一个不存在的路径，表现为"找不到升级包"而不是明确报错。
- **`name_is_pkg` 排除名单区分大小写**：如果 `/ota` 里存在 `prev.bin`（小写），它会被当成升级包——但 `PREV.BIN` 是唯一的回滚源，误删/误刷会导致下次回滚失败。**上传文件名建议保持大写**。
- **`Boot_FindPackage` 返回的 `path` 可能是非 FW.BIN 的名字**，`program()` 成功后按 `strcmp(path, BOOT_FILE_PREV)` 决定是否删除（`boot_ota.c:136`）：文件名大小写不同（`prev.bin`）时 `strcmp` 不相等 → 会被删除。
- **版本串嗅探只认前缀 `"STM32F407VE."`**（`boot_img.c:42`）：改用别的版本号格式后，裸镜像升级会让记录里的 `version` 为空，应用的 `Ota_BootConfirm` 版本比对失败 → **连续 3 次启动后自动回滚**。

## 六、待确认

- `boot_img.c:108` 初始化 `crc_old = 0xFFFFFFFFU` 后每轮调 `Boot_Crc32_Update`；`Boot_Crc32_Update` 内部先 `~crc`，所以 `crc_old` 这条线实际复现的是"旧固件把初值写成 0xFFFFFFFF"的算法（与 `Boot_Crc32_Legacy` 等价）。两处逻辑重复但没有共用函数，改算法时要同时改。
- `boot_img.c:386-390` 的 `join_ota` 在 `size` 不足以装下路径时静默截断并仍返回 `true`（只要 `i > 0`）。
- `sector_index_of` 对 `>= 0x08060000` 一律返回 7，若将来应用区超过 448KB（`0x08080000`）会擦到 bootloader 之外的地址却仍报"成功"。
