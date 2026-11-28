# boot_state（boot_state.c）

> 组件文档 | 代码行数：101 | 最后核对：`bd51f29`

## 一、总作用

它负责维护**内部 Flash `0x0800C000`（sector 3）上的 OTA 状态记录**：加载时校验魔数与 CRC、损坏就重置成默认值并立即写回；保存时整体擦扇区再按字写入。
同时提供整块 bootloader 唯一的"直写寄存器擦扇区"原语 `Boot_IntFlash_EraseSector`，[boot_img](boot_img.md) 搬应用镜像时也复用它。
主固件**只读不写**这块区域（`OtaService.c:88-99` 的 `read_record`），所以这里的写入时机决定了两个固件对"当前状态"的共识。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `BOOT_STATE_ADDR` | 宏 `0x0800C000U` | `Inc/boot.h:17` | 记录基址，同文件也是 sector 3 基址 |
| `BOOT_REC_MAGIC` | 宏 `0x374B4D58U` | `Inc/boot.h:45` | 'XMK7'，主固件 `OtaService.c:29` 同值 |
| `boot_record_t` | 结构体 56 字节 | `Inc/boot.h:53` | 布局即 Flash 布局，**无填充**：`magic@0 serial@4 state@8 fail_count@12 version@16[32] token@48 crc@52` |
| `Boot_State_Load` | 函数 | `Inc/boot.h:173` | 读并校验，失败则重置+回写 |
| `Boot_State_Save` | 函数 | `Inc/boot.h:174` | 计算 CRC、擦 sector 3、逐字写回 |
| `Boot_IntFlash_EraseSector` | 函数 | `Inc/boot.h:204` | 直写 `FLASH->CR` 擦除指定扇区 |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `bool Boot_IntFlash_EraseSector(uint32_t sector)` | `boot_state.c:16` | 设 `PSIZE=x32` → `SER=1` + `SNB=sector` → `STRT=1`，忙等 `BSY` 清零，读 `SR` 的错误位判断成败，最后清 `SER/SNB/STRT` 并写 `SR` 清所有错误标志。**不负责 `HAL_FLASH_Unlock/Lock`**，由调用方保证 |
| `static uint32_t record_crc(const boot_record_t *rec)` | `boot_state.c:41` | `Boot_Crc32(rec, offsetof(boot_record_t, crc))`，即只覆盖 `crc` 之前的 52 字节 |
| `static bool record_ok(const boot_record_t *rec)` | `boot_state.c:47` | 标准 CRC 或 `Boot_Crc32_Legacy` 任一匹配即认为记录有效（兼容早期"初值传错"固件写下的记录） |
| `void Boot_State_Load(boot_record_t *rec)` | `boot_state.c:55` | 直接按指针拷出整块记录；若 `magic` 不对或 CRC 不匹配 → `memset` 清零 + 写 `magic` + `state=IDLE` + **立刻 `Boot_State_Save`** 回写一份合法记录 |
| `bool Boot_State_Save(const boot_record_t *rec)` | `boot_state.c:73` | 拷贝入参 → 重算 `crc` → `HAL_FLASH_Unlock` + 清标志 → `Boot_IntFlash_EraseSector(3)` → 按 4 字节字 `HAL_FLASH_Program(FLASH_TYPEPROGRAM_WORD)` 写 14 个字 → `HAL_FLASH_Lock`。返回 false 表示擦除或任一编程失败 |

## 四、依赖关系

- 依赖：[boot_crc](boot_crc.md)（`Boot_Crc32`/`Boot_Crc32_Legacy`）、`stm32f4xx_hal_flash`（`HAL_FLASH_Unlock/Lock/Program`）、`string.h`
- 被依赖：[boot_ota](boot_ota.md)（`Boot_State_Load/Save`）、[boot_img](boot_img.md)（`Boot_IntFlash_EraseSector`）、[boot_proto](boot_proto.md)（`Boot_State_Load` 给 `OTA_APPLY` 取 `token`）
- 对端：[OtaService](../UserCode/Task/OtaService.md) 只读同址记录，**故意不校验 CRC**（`OtaService.c:92-95`）

## 五、约束与陷阱

- **sector 3 只能由 bootloader 写**（`boot_state.c:3-5`、`boot_state.c:85`）：一次保存要擦掉整个 16KB 扇区，**应用侧任何时刻都不能写这个地址**。
- **`Boot_State_Load` 在记录非法时必须立刻写回**（`boot_state.c:62-70` 有显式注释）：主固件靠 `flash->token` 直接算升级令牌，记录非法会让令牌算错、请求被当成"已消费"→ 表现为"点了升级却直接进主程序"。**不要为了省一次擦写而删掉回写**。
- **`Boot_IntFlash_EraseSector` 不包含 Unlock/Lock**：在 `HAL_FLASH_Unlock()` 之外调用会因为 `LOCK` 位直接失败（返回 false）。**调用前必须 `HAL_FLASH_Unlock()`，之后 `HAL_FLASH_Lock()`**。
- **`SNB` 只有 4 位**（`boot_state.c:14` 的 `SNB_SHIFT=3`，寄存器字段 3~6 位）：`sector` 传 0~11 之外的值会静默出错；`boot_state.c:23` 用 `0xFUL << SNB_SHIFT` 清字段，超过 15 的扇区号会越界。
- **`PSIZE` 被强制为 x32**（`boot_state.c:21`）：24V 供电下 x32 编程无需软件配合即可工作，但若板子 VBAT < 2.7V 需要改成 x8/x16。
- **擦除后没有 `__DSB()` / 无数据缓存的问题不存在**（F4 无 cache），但**擦写期间会阻塞整个 CPU 约 20~40ms/扇区**，bootloader 没有看门狗，可以接受。
- **记录是"整块擦写"而没有双备份**：`Boot_State_Save` 中途掉电会得到一份 CRC 错的记录 → 下次 `Boot_State_Load` 会把它重置成 `IDLE + fail_count=0`（升级状态丢失，但应用仍可启动）。
- **`boot_state.c:4` 注释写"sector3"**：STM32F407VE 的扇区编号从 0 起，`BOOT_STATE_ADDR=0x0800C000` 确实是 sector 3，注释正确；但 [boot.h](boot_h.md) 的 `boot.h:17` 注释写"sector1"，两者矛盾，**以代码和地址为准**。

## 六、待确认

- **`Inc/boot.h:16-18` 与 `boot_state.c:4` 的扇区编号描述互相矛盾**：boot.h 把 bootloader 记作 "sector0"、状态记录记作 "sector1"、应用记作 "sector2 起"，而 boot_state.c 与 [boot_img](boot_img.md) 的 `sector_index_of` 都按 0/1/2/3/4… 计（`0x0800C000` = sector 3、`0x08010000` = sector 4）。代码实际使用的是 **0/1/2=bootloader、3=状态、4~7=应用**。
- `Boot_State_Save` 失败时调用方（`boot_ota.c:128-132`）会画"写入失败"，但此时应用镜像其实已经写进内部 Flash 了，只是记录没更新——下次上电时 `WAIT_BOOTOK` 状态丢失，新固件被当成"稳定版本"直接运行，**不会再自动回滚**。
