# FLASH（Flash.c / Flash.h）

> 组件文档 | 代码行数：883 | 最后核对：`bd51f29`

## 一、总作用

W25Q32~W25Q512 系列 SPI NOR Flash 驱动，挂在 SPI1（DMA）+ PD6 片选上，是整个系统的"硬盘"。
它在 `InitTask` 里以 `FLASH_Init()` 完成 JEDEC ID 自动识别、容量参数计算与 3/4 字节地址模式选择，
之后只被 FATFS 的 `disk_read/disk_write` 间接调用，为字库/图片/参数文件/OTA 提供块设备。
驱动本身**不获取互斥锁**，串行化完全由调用方（`FATFS/diskio.c` 的 `Flash_MutexHandle`）负责。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `FLASH_Init(void)` | 函数 | `Flash.h:111` | 唤醒芯片 → 读 JEDEC ID / 90h ID → 匹配型号 → 算容量/扇区/块/页数 → 4 字节模式使能 → 绑定函数指针。**所有 FLASH 操作前必须先调用** |
| `FLASH_ReadID(void)` | 函数 | `Flash.h:119` | 90h 指令读 2 字节设备 ID，失败返回 0xFF。`diskio.c:35` 用它做 `disk_initialize` 的在线判断 |
| `FLASH_ReadJEDECID(void)` | 函数 | `Flash.h:127` | 9Fh 指令读 3 字节 JEDEC ID，失败返回 0xFF |
| `FLASH_EraseSector(uint32_t addr)` | 函数 | `Flash.h:136` | 擦除 addr 所在 4KB 扇区（地址自动向下对齐），经函数指针分发到 3B/4B 实现 |
| `FLASH_EraseChip(void)` | 函数 | `Flash.h:145` | 整片擦除，超时 100s；**本工程无调用方**，慎用 |
| `FLASH_Read(uint32_t addr, uint8_t *buffer, uint32_t length)` | 函数 | `Flash.h:156` | 任意地址任意长度读，走 DMA；经函数指针分发 |
| `FLASH_WritePage(uint32_t addr, const uint8_t *data, uint32_t len)` | 函数 | `Flash.h:167` | 页编程，`len` 最大 256B，**不带擦除**；跨页时会被截断到当前页尾 |
| `FLASH_Write(uint32_t addr, const uint8_t *data, const uint32_t len)` | 函数 | `Flash.h:178` | 任意长度写入，按扇区处理"读-判-擦-写"，扇区内未覆盖数据保留（见约束） |
| `FLASH_TOTAL_SIZE/FLASH_MAX_ADDR/FLASH_SECTOR_COUNT/FLASH_BLOCK_COUNT/FLASH_PAGE_COUNT` | 全局变量 | `Flash.h:89-93`（定义 `Flash.c:59-63`） | `FLASH_Init` 按 ID 填充的派生容量参数 |
| `FLASH_ChipID` / `FLASH_JEDEC_ID` / `FLASH_ChipModel` | 全局变量 | `Flash.h:96-98`（定义 `Flash.c:64-66`） | 芯片识别结果（`FLASH_JEDEC_ID` 是**拼好的 3 字节 ID**，不是厂商码） |
| `FLASH_Is4ByteAddrMode` | 全局变量 | `Flash.h:101`（定义 `Flash.c:67`） | true 表示当前处于 4 字节地址模式（Q256/Q512） |
| `DMA_TX_Cplt_Flag` / `DMA_RX_Cplt_Flag` | 全局变量 | `Flash.c:41-42` | 裸机/中断上下文下用于忙等的完成标志（RTOS 任务上下文不用） |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `void HAL_SPI_TxCpltCallback(SPI_HandleTypeDef *hspi)` | `Flash.c:76` | SPI1 发送 DMA 完成中断里置 `DMA_TX_Cplt_Flag` 并释放 `FLASH_TX_Cplt_SemHandle` |
| `void HAL_SPI_RxCpltCallback(SPI_HandleTypeDef *hspi)` | `Flash.c:86` | 同上，接收方向，释放 `FLASH_RX_Cplt_SemHandle` |
| `static SPI_SendByte(const uint8_t data)` | `Flash.c:97` | 阻塞发 1 字节（命令/状态读取用），超时 500ms |
| `static SPI_RecvByte(uint8_t *data)` | `Flash.c:103` | 阻塞收 1 字节 |
| `static SPI_SendBytes(const uint8_t *data, uint32_t len)` | `Flash.c:108` | 阻塞发多字节（90h 读 ID 的 4 字节命令包） |
| `static SPI_RecvBytes(uint8_t *data, uint32_t len)` | `Flash.c:112` | 阻塞收多字节（读 ID 结果） |
| `static inline SPI_Send3ByteAddr(uint32_t addr)` | `Flash.c:118` | 发 3 字节大端地址 |
| `static inline SPI_Send4ByteAddr(uint32_t addr)` | `Flash.c:129` | 发 4 字节大端地址 |
| `static SPI_SendData(const uint8_t *data, const uint32_t length)` | `Flash.c:142` | DMA 发送任意长数据，按 65535 字节分块；**ISR 里忙等标志，任务里等信号量** |
| `static SPI_RecvData(uint8_t *buf, const uint32_t length)` | `Flash.c:175` | DMA 接收任意长数据，分块与等待策略同上 |
| `static FLASH_ReadStatusReg1(void)` | `Flash.c:209` | 05h 读状态寄存器 1（bit0=BUSY，bit1=WEL） |
| `static FLASH_WaitBusy(const Flash_Timeout time_ms)` | `Flash.c:223` | 轮询 BUSY 直到清零；任务里 `osDelay(1)` 让出 CPU，ISR 里空转 NOP |
| `static FLASH_WriteEnable(void)` | `Flash.c:255` | 06h 写使能并回读 WEL 位确认，最多重试 3 次；用于页编程/擦除前的 3B/4B 实现，`FLASH_Write` 内部不再重复加锁 |
| `static FLASH_Enable4ByteAddr(void)` | `Flash.c:274` | B7h 使能 4 字节地址模式，仅在 `FLASH_Init` 里对 Q256/Q512 调用 |
| `static FLASH_WakeUp(void)` | `Flash.c:283` | ABh 唤醒，`FLASH_Init` 第一步 |
| `static FLASH_Read_3B(uint32_t addr, uint8_t *buffer, uint32_t length)` | `Flash.c:292` | 03h 读数据（3 字节地址）+ DMA 接收 |
| `static FLASH_WritePage_3B(const uint32_t addr, const uint8_t *data, const uint32_t len)` | `Flash.c:310` | 02h 页编程（3 字节地址），实际写入长度被裁剪到页边界，之后 `FLASH_WaitBusy(TIMEOUT_PAGE_PROGRAM)` |
| `static FLASH_EraseSector_3B(const uint32_t addr)` | `Flash.c:336` | 20h 扇区擦除（3 字节地址），超时 200ms |
| `static FLASH_Read_4B(uint32_t addr, uint8_t *buffer, uint32_t length)` | `Flash.c:355` | 13h 读数据（4 字节地址） |
| `static FLASH_WritePage_4B(const uint32_t addr, const uint8_t *data, const uint32_t len)` | `Flash.c:373` | 12h 页编程（4 字节地址） |
| `static FLASH_EraseSector_4B(const uint32_t addr)` | `Flash.c:399` | 21h 扇区擦除（4 字节地址） |
| `FLASH_Init(void)` | `Flash.c:419` | 唤醒 → 读 ID → `switch(FLASH_JEDEC_ID)` 匹配 5 种型号 → `FLASH_MAX_ADDR = TOTAL_SIZE-1` 等派生量 → 4B 模式下发 B7h → 绑定 `p_FLASH_Read/p_FLASH_WritePage/p_FLASH_EraseSector` 函数指针 |
| `FLASH_ReadID(void)` | `Flash.c:514` | 阻塞发 90h+3 字节哑元，收 2 字节 |
| `FLASH_ReadJEDECID(void)` | `Flash.c:530` | 阻塞发 9Fh，收 3 字节拼成 `0xEF4018` 形式 |
| `FLASH_EraseSector(const uint32_t addr)` | `Flash.c:546` | 分发到已绑定的 3B/4B 擦除 |
| `FLASH_EraseChip(void)` | `Flash.c:553` | 写使能 → C7h → `FLASH_WaitBusy(TIMEOUT_ERASE_CHIP=100s)` |
| `FLASH_Read(uint32_t addr,uint8_t* buffer,uint32_t length)` | `Flash.c:568` | 分发到 `p_FLASH_Read` |
| `FLASH_WritePage(const uint32_t addr, const uint8_t *data, const uint32_t len)` | `Flash.c:575` | 分发到 `p_FLASH_WritePage` |
| `FLASH_Write(const uint32_t addr, const uint8_t *data, const uint32_t len)` | `Flash.c:582` | 循环按扇区切分：① 先只读本次要写的区间，用 `(old & new) != new` 判断是否出现 0→1（需擦除）；② 整扇区写入才允许擦除；③ 分块 1KB 回写，未被新数据整块覆盖的块会先读回再 memcpy，最后按 4 页调用 `FLASH_WritePage` |

## 四、依赖关系

- 依赖：`spi.h`（`hspi1`，SPI1 主机，`XM_Power_Kit_V7.ioc:546-551` 36MBit/s，PB3/PB4/PB5）、`Core/Src/freertos.c` 创建的 `FLASH_TX_Cplt_SemHandle` / `FLASH_RX_Cplt_SemHandle`（`os_handles.h:49-50`）、DMA2_Stream0/Stream3
- 被依赖：`FATFS`（`diskio.c:76` 读、`diskio.c:107` 写、`diskio.c:35` 初始化探测）、`UserCode/Task/InitTask.c:153`（`FLASH_Init`），进而被 [graphics](graphics.md)/[font](font.md)/[images](images.md) 经文件系统间接使用

## 五、约束与陷阱

- **互斥锁必须由调用方加**：`FLASH_Read/Write/EraseSector/WritePage` 自身不加锁，多任务并发会撕裂一次"命令+地址+数据"事务。现行唯一调用者 `diskio.c:74`/`:107` 已用 `Flash_MutexHandle` 包住；`Flash_MutexHandle` 是**非递归**互斥量，`UserCode/Manager/UserDefineManage.c:187` 明确说明**外层不能再拿它**（会自锁），新代码若直接调 FLASH 接口也必须自己加这把锁。
- **DMA 信号量要求**：`SPI_SendData/SPI_RecvData`（`Flash.c:142`、`Flash.c:175`）在任务上下文等信号量、在 ISR（`__get_IPSR()!=0`）里忙等标志位，因此 FLASH 读写**可以在中断里调用但会长时间阻塞**；信号量初值为 0（`freertos.c:297-300`），只能由 `HAL_SPI_TxCpltCallback` 释放，禁止在别处 Acquire。
- **`FLASH_Write` 只能整扇区落笔**：需要擦除且写入区间不是完整 4KB 扇区时直接返回 `HAL_ERROR`（`Flash.c:645-648`），因为只留了 1KB 缓冲（`FLASH_WRITE_CHUNK_SIZE`，`Flash.c:47`）无法快照 4KB。FATFS 的 `FF_MAX_SS=4096`（`FATFS/ffconf.h:42`）保证 `disk_write` 总是整扇区，**这块保证不能改小**。
- **扇区缓冲预算**：为省 3KB RAM，写缓冲取 1KB（4 页）而非 4KB；`FLASH_WRITE_CHUNK_SIZE` 必须同时是 `FLASH_SECTOR_SIZE` 的约数、`FLASH_PAGE_SIZE` 的倍数（`Flash.c:49-54` 有 `#error` 检查）。
- **型号表写死，只认 Winbond 5 种**：`Flash.c:437-474` 只接受 `0xEF4016/17/18/19/20`，其它 ID 一律 `HAL_ERROR` 且 `FLASH_TOTAL_SIZE=0`；换芯片必须改这张表。`Flash.h:26-30` 里的 `ID_Qxxx` 宏是**另一套编码（0xEF21 等 2 字节形式），代码里没有使用**。
- **地址模式在初始化时一次性决定**：`FLASH_Is4ByteAddrMode` 只由型号决定（Q32/Q64/Q128 用 3B，Q256/Q512 用 4B），驱动**从不调用** `FLASH_CMD_DISABLE_4BYTE`；上电后若芯片残留 4 字节模式而型号是 3B 芯片，会读不到正确 ID。函数指针 `p_FLASH_*` 在 `FLASH_Init` 之前全是 NULL，任何读写会直接返回 `HAL_ERROR`（`Flash.c:548/570/577`）。
- **超时值**（`Flash.h:33-38`）：SPI 500ms、扇区擦除 200ms、整片擦除 100s、页编程 3ms。`FLASH_Write` 一次整扇区写 = 1 次擦除 + 16 次页编程，最长可达 200ms+，**不能在时间敏感任务里同步调用**。
- **中断回调重名风险**：`HAL_SPI_TxCpltCallback`/`HAL_SPI_RxCpltCallback` 是 HAL 弱函数，`Flash.c:76/86` 已经实现；工程里若再加一份同名实现会链接冲突，且回调里只判断 `SPI1`，其它 SPI 的 DMA 完成不会有人处理。

## 六、待确认

- `Flash.c:294/357` 的越界判断用 `addr + length > FLASH_MAX_ADDR`，读末尾 1 字节时会误判为非法（最大值应为 `addr + length - 1`）；`FLASH_Write` 里的同样判断写对了（`Flash.c:592`）。
- `FLASH_WaitBusy` 的超时换算 `time_ms * osKernelGetTickFreq()` 与 `osKernelGetTickCount()` 节拍一致与否取决于节拍频率设置；ISR 里算出的超时按 1ms 轮询速率计，实际墙钟时间可能偏大/偏小。
- `FLASH_Write` 未整块覆盖的分支（`Flash.c:667-684`）在"未擦除"情况下读回原数据再覆盖，若覆盖区间出现 0→1 本应报错——现由前面的预扫描拦住，但预扫描按 1KB 块跳读，跨块边界的情形值得实测。
- `FLASH_ReadID` 返回 0xFF（而非 0xFFFF），`diskio.c:35` 的 `!= 0` 判断因此对"读失败"和"ID=0x00FF"无法区分。
