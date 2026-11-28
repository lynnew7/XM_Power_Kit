# boot_crc（boot_crc.c）

> 组件文档 | 代码行数：55 | 最后核对：`bd51f29`

## 一、总作用

标准 CRC-32（反射多项式 0xEDB88320，等效 zlib / PKZIP 的 `crc32`）。bootloader 里所有完整性校验——OTA 记录、80 字节包头、`BOOTOK.BIN`、以及固件包整体——都调用这四个函数。
它刻意做成"查表 + 可分段累计"的形式：固件包可能是几 MB，只能分块读、分块算；表是 256 项的 ROM 常量（约 1KB 的 flash），不是运行时生成，省 RAM 也省启动时间。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `Boot_Crc32_Init` | 函数 | `Inc/boot.h:167` | 初始化累计值（当前实现直接返回 0，见下文"陷阱"） |
| `Boot_Crc32_Update` | 函数 | `Inc/boot.h:168` | 增量累加一段数据：`crc = Boot_Crc32_Update(crc, data, len)` |
| `Boot_Crc32` | 函数 | `Inc/boot.h:169` | 一次算完整段 |
| `Boot_Crc32_Legacy` | 函数 | `Inc/boot.h:170` | 兼容早期固件的错误写法（见第五节） |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `uint32_t Boot_Crc32_Init(void)` | `boot_crc.c:13` | 返回 0。名字看着像"初始化寄存器"，实际是"初始累计值"，因为表算法内部自带取反 |
| `uint32_t Boot_Crc32_Update(uint32_t crc, const void *data, uint32_t len)` | `boot_crc.c:27` | 先 `crc = ~crc`，再逐字节 `idx = (crc ^ byte) & 0xFF; crc = (crc >> 8) ^ table[idx]`，最后再取反返回；首次调用必须传 0 |
| `uint32_t Boot_Crc32(const void *data, uint32_t len)` | `boot_crc.c:44` | `Boot_Crc32_Update(0, data, len)` 的语法糖；单块数据的常用入口 |
| `uint32_t Boot_Crc32_Legacy(const void *data, uint32_t len)` | `boot_crc.c:50` | `Boot_Crc32_Update(0xFFFFFFFF, data, len)`，内部寄存器从 0 开始，等价于"非标准初值"的 CRC-32 |

补充说明 `Init`：它存在的意义是给上层一个不写死 0 的写法（`crc = Boot_Crc32_Init(); 循环 crc = Boot_Crc32_Update(crc, ...)`），这样以后若要换成标准 CRC-32（初值 0xFFFFFFFF），只需改 `Init` 的值与 `Update` 里的取反逻辑，调用方不动。
## 四、依赖关系

- 依赖：仅 `stdint.h` 与 `stddef.h`，无 HAL、无其他 bootloader 模块；这张表放在 `.rodata`，占 flash 1KB
- 被依赖：[boot_state](boot_state.md)（`record_crc` 算 52 字节记录的 CRC）、[boot_img](boot_img.md)（包头 `head_crc`、镜像 `image_crc`）、[boot_ota](boot_ota.md)（`BOOTOK.BIN` 的 CRC，经 [boot_img](boot_img.md) 间接）、[boot_proto](boot_proto.md)（向上位机回报的 CRC 值）

## 五、约束与陷阱

- **首次调用必须传 0，不能传 0xFFFFFFFF**：因为 `Update` 内部第一步就取反，传 0xFFFFFFFF 会得到非标准结果。这是本项目最容易踩的坑，也正是 `Boot_Crc32_Legacy` 存在的原因。
- **`Boot_Crc32_Legacy` 不能删**（`boot_crc.c:50`）：早期固件（以及早期 OTA 工具）用了错误初值，历史 `BOOTOK.BIN` 里存的就是这种值。删掉它会让已经升级过的老设备在回滚路径上校验失败。
- **分段调用必须首尾顺序**：`Update` 无状态（表在 ROM，状态在参数里），但"先尾后头"会得到不同结果；[boot_img](boot_img.md) 逐块读文件时必须从 offset 0 顺序累加。
- **`len` 为 0 时安全**：循环不执行，但两次取反仍然发生，`Update(0, p, 0)` 返回 0，`Update(0x1234, p, 0)` 返回 0x1234，行为一致、可放心在空文件上调用。
- **结果不缓存**：每次都要重新遍历；几 MB 的包在 21MHz SPI 上是"读得慢"瓶颈，不是"算得慢"瓶颈，无需优化。
- **不要拿它当加密校验**：CRC-32 是检错码，能挡住随机位翻转，挡不住恶意构造；升级通道是本地 USB，威胁模型不在本文件范围内。

## 六、待确认

- `Boot_Crc32_Init` 的返回值语义（0 还是 0xFFFFFFFF）在 `Inc/boot.h:167` 没有注释说明，靠调用方约定；建议后续在头文件补一行说明。
- `Boot_Crc32_Legacy` 目前只在老版本兼容路径使用，是否还有现役设备依赖它、可以下线，需要与 OTA 工具维护方确认（参见 [boot_ota](boot_ota.md) 的 `BOOTOK.BIN` 校验）。
- 表中数值未与 `zlib.crc32` 做过自动化比对测试；当前仅靠"结果与上位机工具一致"实测确认。
