# boot_flash（boot_flash.c）

> 组件文档 | 代码行数：257 | 最后核对：`bd51f29`

## 一、总作用

它是 bootloader 专用的外部 SPI 条码 Flash（W25Qxx）极简轮询驱动，只做三件事：**读**、**页写（跨页自动拆分）**、**4KB 扇区擦除**，并**按 JEDEC ID 自动在 3 字节地址与 4 字节地址命令之间切换**。
应用侧那份 Flash 驱动依赖 FreeRTOS 与 DMA，bootloader 里这两样都没有，所以这里是独立的寄存器级最小实现，不做缓存、不加互斥、不用中断。
它是外部 Flash 上一切数据的地基：FATFS 的 diskio 层（[boot_fs](boot_fs.md)）、出厂文件生成（[boot_storage](boot_storage.md)）、固件包读取（[boot_img](boot_img.md)）最终都落到这几个函数上。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `Boot_Flash_Init` | 函数 | `Inc/boot.h:136` | 配 CS 与 SPI1 → 唤醒 → 读 JEDEC → 软复位 → 按容量选地址模式，返回是否成功 |
| `Boot_Flash_Size` | 函数 | `Inc/boot.h:137` | 返回容量字节数；0 表示未初始化成功 |
| `Boot_Flash_Read` | 函数 | `Inc/boot.h:138` | 任意长度顺序读，**无边界检查** |
| `Boot_Flash_Write` | 函数 | `Inc/boot.h:139` | 页写，自动跨页拆分；**不擦除** |
| `Boot_Flash_EraseSector` | 函数 | `Inc/boot.h:140` | 4KB 扇区擦除，等待上限 500ms |
| `FLASH_CS_PORT` / `FLASH_CS_PIN` | 宏 | `boot_flash.c:38-39` | 片选 = **GPD6**，低有效 |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `bool Boot_Flash_Init(void)` | `boot_flash.c:137` | 开 GPIOD 时钟 → GPD6 推挽上拉输出并拉高 → `spi_init()` → 发 0xAB 唤醒 + 1ms → 读 JEDEC 三字节（`id[0]` 为 0x00/0xFF 即返 false）→ `reset_chip()` → `id[2]>=0x19` 时发 0xB7 进 4 字节模式、容量取 32MB 或 64MB；否则 3 字节模式、容量 `1 << id[2]` |
| `uint32_t Boot_Flash_Size(void)` | `boot_flash.c:189` | 返回静态变量 `s_flash_size` |
| `void Boot_Flash_Read(uint32_t addr, void *dst, uint32_t len)` | `boot_flash.c:194` | 拉低 CS → 0x03/0x13 + 地址 → 逐字节发 0xFF 收 → 拉高；整段一次事务，**无超时** |
| `bool Boot_Flash_EraseSector(uint32_t addr)` | `boot_flash.c:208` | `write_enable()` → 0x20/0x21 + 地址 → `wait_ready(500)` |
| `bool Boot_Flash_Write(uint32_t addr, const void *src, uint32_t len)` | `boot_flash.c:223` | 循环：按 `PAGE_SIZE - (addr % PAGE_SIZE)` 取本页可写长度 → `write_enable` → 0x02/0x12 + 地址 + 数据 → `wait_ready(10)`；任一页失败立即返回 false |
| `static void spi_init(void)` | `boot_flash.c:45` | PB3=SCK / PB4=MISO / PB5=MOSI 全 **AF5**、最高速度、MISO 上拉；开 SPI1 时钟，`CR1 = MSTR\|SSM\|SSI\|BR_0\|SPE`（主机、软件 NSS、模式 0、**APB2/4 = 21MHz**） |
| `static inline uint8_t spi_xfer(uint8_t value)` | `boot_flash.c:66` | 阻塞单字节交换：等 `TXE` → 写 `DR` → 等 `RXNE` → 读 `DR` |
| `static uint8_t read_status(void)` | `boot_flash.c:79` | 读状态寄存器 1（0x05） |
| `static bool wait_ready(uint32_t timeout_ms)` | `boot_flash.c:89` | 轮询 `BUSY(bit0)`，超时返回 false；依赖 `HAL_GetTick` |
| `static bool write_enable(void)` | `boot_flash.c:102` | 发 0x06 后回读状态确认 `WEL(bit1)` 置位 |
| `static void send_addr(uint32_t addr)` | `boot_flash.c:111` | 4 字节模式发 4 字节地址，否则发 3 字节，高位在前 |
| `static void reset_chip(void)` | `boot_flash.c:123` | 0x66/0x99 软复位 + 1ms，把芯片恢复到上电默认的 3 字节模式 |

## 四、依赖关系

- 依赖：`stm32f4xx_hal`（`HAL_GetTick` / `HAL_Delay`）、直接寄存器访问 SPI1 / GPIOB / GPIOD、[boot_main](boot_main.md) 配出的 GPIO 与 RCC 时钟
- 被依赖：[boot_fs](boot_fs.md) 的 `disk_initialize/disk_read/disk_write/disk_ioctl`、[boot_storage](boot_storage.md) 与 [boot_img](boot_img.md)（经 FATFS 间接依赖）、[boot_selftest](boot_selftest.md) 的第 2 项自检（`Boot_Flash_Size`）

## 五、约束与陷阱

- **必须先软复位再决定地址模式**（`boot_flash.c:167-169`）：应用运行期间可能已把芯片切到 4 字节地址模式并留在那里，bootloader 上电若不先发 0x66/0x99，后续按 3 字节格式发出的读命令会被芯片按 4 字节解析，读回全是垃圾。这一步不可删。
- **3 字节模式的判断只看容量字节**（`boot_flash.c:171`）：条件为 `id[2] >= 0x19`，因此 **W25Q128（16MB，id[2]=0x18）仍走 3 字节**，地址恰好用满 0xFFFFFF，没有溢出。
- **容量按 2 的幂推算**（`boot_flash.c:183`）：`1 << id[2]` 对 Winbond W25Q 系列成立，对部分兼容料的非 2 次幂容量会算错，进而让 FATFS 的 `GET_SECTOR_COUNT` 与真实卷大小不符，格式化出错误的分区。
- **`Boot_Flash_Read` 没有超时**：若 PB3/4/5 的复用功能没配成 AF5（MISO 悬空），程序会停在等 `RXNE` 的轮询里，表现就是"卡死在读 Flash"；bootloader 没有看门狗兜底。现场排查先量这三个脚的复用配置。
- **`Boot_Flash_Write` 不擦除**：往未擦除区域写只会把 1 变 0，越写越乱但**仍返回 true**。所有写文件的路径都必须先经过扇区擦除（[boot_fs](boot_fs.md) 的 `disk_write` 就是"擦一扇区 + 写一扇区"）。
- **`wait_ready` 依赖 `HAL_GetTick`**：在 `HAL_Init()` 之前调用会立即超时失败。当前代码里它最早出现在 `g_boot_stage` 推进到 4 之后，改动上电顺序时要保持这个前提。
- **SPI1 分频固定 /4 = 21MHz**：3 字节读命令（0x03）在此频率下多数料可跑；若换成不支持高速读的替代料需降低 `BR` 预分频，同时会拉长 [boot_img](boot_img.md) 大包读取耗时、改变升级页进度条的节奏。
- 本文件**不碰内部 Flash**：内部 Flash 的擦写在 [boot_state](boot_state.md) 的 `Boot_IntFlash_EraseSector`。

## 六、待确认

- `boot_flash.c:62` 注释写"APB2 的一半"：APB2 = 84MHz，BR=001 是 /4 = 21MHz，恰好等于 APB1（42MHz）的一半，注释表述有歧义但结论数值正确。
- `Boot_Flash_Init` 读 JEDEC 后只判 `id[0]` 是否为 0x00/0xFF，未校验厂商码（Winbond 为 0xEF），兼容料能否放行完全取决于此。
- 软复位与 4 字节模式切换后都用 `HAL_Delay(1)`（手册为微秒级），余量充足但每次上电多约 2ms，是否收紧需实测。
- 现役样机上的实际 Flash 型号未在代码中固化，4 字节分支（`id[2]=0x19`）是否被覆盖到需上板确认。
