# boot_storage（boot_storage.c）

> 组件文档 | 代码行数：111 | 最后核对：`bd51f29`

## 一、总作用

**出厂文件的自愈式准备**：确保 `0:/font`、`0:/font/bootloader`、`0:/images`、`0:/ota` 四个目录存在，确保字库文件存在且大小正确，确保 `0:/uparam.bin` 存在。
核心原则只有一条：**只补缺，绝不覆盖用户数据**。字库不对就重写（它是只读资源，丢了界面就废），`uparam.bin` 只要存在就绝不碰（里面有用户校准值）。
它还提供 `Boot_Storage_Param16`，让维护模式能在不加载完整参数模块的情况下读出一个 16 位标量参数（当前用于屏参）。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `Boot_Storage_Provision` | 函数 | `Inc/boot.h:157` | 补目录/补字库/补参数文件，返回本次实际做了哪些动作的标志位 |
| `Boot_Storage_Param16` | 函数 | `Inc/boot.h:164` | 按参数下标读出低 16 位；越界或读失败回落到内嵌默认值 |
| `BOOT_PROV_DIRS` / `BOOT_PROV_FONT` / `BOOT_PROV_PARAM` | 宏 | `Inc/boot.h` | 0x01 / 0x02 / 0x04，本次"补了什么"的位标志 |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static bool write_file(const char *path, const uint8_t *data, uint32_t len)` | `boot_storage.c:22` | `FA_CREATE_ALWAYS` 打开 → 写 → 关；返回 `f_write` 结果为 OK **且实际写入字节数等于 `len`** |
| `uint32_t Boot_Storage_Provision(void)` | `boot_storage.c:43` | 见下方流程 |
| `uint16_t Boot_Storage_Param16(uint8_t index)` | `boot_storage.c:84` | 下标越界直接返回 0；否则先用内嵌默认值的低 2 字节兜底，再打开文件 `lseek(index*4)` 读 4 字节取低 16 位覆盖 |

### `Boot_Storage_Provision` 的判定流程

1. 依次 `f_mkdir` 四个目录；只要有一次创建成功，就在返回标志里置 `BOOT_PROV_DIRS`。
2. `f_stat(0:/font/bootloader/boot.bin)`：**文件不存在，或大小不等于内嵌字库的 `BLOB_SIZE`**，就用内嵌字库重写它并置 `BOOT_PROV_FONT`。
3. `f_stat(0:/uparam.bin)`：**仅当不存在**时，用 `boot_param_default`（62 个参数、248 字节）创建并置 `BOOT_PROV_PARAM`。

第 2 步用"大小不等"而不是"内容不等"来判定：字库是只读资源，大小对不上说明它坏了或被别的版本覆盖过，重写是安全的。第 3 步的关键是"仅当不存在"——只要文件在，哪怕内容全 0 也不动。

## 四、依赖关系

- 依赖：FATFS（经 [boot_fs](boot_fs.md)）、内嵌符号 `_binary_boot_font_bin_start` / `_binary_boot_font_bin_end`、`boot_param_default` 数组（[boot_param_default](boot_param_default.md)）、[boot_storage](boot_storage.md) 的目录与文件路径宏（[boot_h](boot_h.md)）
- 被依赖：[boot_main](boot_main.md)（文件系统就绪后调用一次）、[boot_selftest](boot_selftest.md) 第 3、4 项（读它返回的标志位决定显示"已创建"还是"就绪"）

## 五、约束与陷阱

- **`uparam.bin` 的存在即视为"有效"，绝不覆盖**（`boot_storage.c:70-83`）：用户校准值全在这个文件里，bootloader 若因为"版本升级了"就重写它，等于抹掉用户的整机标定——这是本模块最高优先级的禁忌。要加"版本字段比较"之类的新逻辑，必须由参数模块（应用侧）决定，不能放在 bootloader。
- **字库按大小判定会误伤**：如果以后生成的 boot.bin 与内嵌字库大小恰好相同但内容不同（例如换了字体但总字数不变），文件不会被重写，界面会显示旧字形。这不是故障，但排查时容易困惑。
- **`write_file` 校验了 `bw == len`**（`boot_storage.c:22-41`）：Flash 写一半失败（扇区擦除超时）会在这里被抓住并返回 false，但**此时文件已经被 `FA_CREATE_ALWAYS` 截断或部分写入**，可能留下残缺文件。上层只把结果记录下来显示，不做回滚。
- **目录创建失败不会中止流程**：即使 `f_mkdir` 全部失败，后续仍会尝试写字库与参数文件（通常也会失败）。返回值里只反映"至少成功了一个"，不区分具体哪个目录失败。
- **`Boot_Storage_Param16` 读的是"文件结尾大端/小端"**：`uparam.bin` 里每个参数占 4 字节、按 float 的小端存放，取低 2 字节即整数型参数的原值；对 float 型参数取低 16 位**没有物理意义**，只能用于"至少有个值"的兜底。当前它只被用来读屏参（枚举型）。
- **`Boot_Storage_Provision` 可以重复调用**：它幂等（已存在就跳过），但每次都会至少做 3 次 `f_stat`，正常情况几毫秒。放在上电流程里一次即可，不要放进循环。

## 六、待确认

- `0:/images` 目录在 bootloader 里没有任何写入者（应用侧才用），bootloader 建它是为了"格式化后应用能直接用"；两侧的目录约定是否稳定需与主固件侧确认。
- `Boot_Storage_Param16` 当前唯一的调用点是屏参读取；若后续要支持更多 16 位参数，建议改成带默认值参数的形式，而不是回到内嵌默认值表。
- 内嵌字库 `BLOB_SIZE` 与外部字库的实际大小是否一致，需在构建产物上核对。
