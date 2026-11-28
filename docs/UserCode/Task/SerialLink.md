# SerialLink（SerialLink.c）

> 组件文档 | 代码行数：210 | 最后核对：`bd51f29`

## 一、总作用

物理链路层：把协议层组好的字节块从 USB CDC 或 USART3（蓝牙）发出去，并把两条链路收到的字节交给 [SerialProto](SerialProto.md) 组帧。USB 侧发送是「登记 `CDC_Transmit_FS` 指针 → 轮询等 `TxState` 清零」的阻塞式；蓝牙侧是「DMA1_Stream1 循环接收 + IDLE 中断切包」收、「TXE/TC 中断逐字节」发、任务阻塞在信号量上。它还负责运行时改写 USART3 波特率（`CMD_SYS_BT_BAUD` 的落地处）。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `SerialLink_Init(void)` | 函数 | `SerialCoreTask.h:128` | 建蓝牙 TX 完成信号量 + 启动 USART3 的 DMA 循环接收与 IDLE 中断 |
| `SerialLink_Send(LinkId_t, const uint8_t *, uint16_t)` | 函数 | `SerialCoreTask.h:129` | 按链路分派发送，返回实际发出的字节数，0 表示失败 |
| `SerialLink_UsbRx(const uint8_t *, uint32_t)` | 函数 | `SerialCoreTask.h:130` | **USB 中断中调用**，转 `SerialProto_Feed(LINK_USB, ...)`；调用者是 `USB_DEVICE/App/usbd_cdc_if.c:265` 的 `CDC_Receive_FS` |
| `SerialLink_GetBtBaud(void)` | 函数 | `SerialCoreTask.h:131` | 返回当前蓝牙波特率（默认 115200） |
| `SerialLink_SetBtBaud(uint32_t baud)` | 函数 | `SerialCoreTask.h:132` | 直接写 `USART3->BRR` 改波特率，并同步 `huart3.Init.BaudRate` |
| `USART3_IRQHandler(void)` | 中断 | `SerialLink.c:183` | 唯一的中断入口：IDLE/错误清标志 → 收包；TXE/TC 驱动发送 |

跨文件可见的全局变量：无（`s_bt_ring`、`s_bt_baud`、`s_bt_tx_*`、`s_bt_tx_sem` 全是文件私有 static）。

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static uint16_t link_send_usb(const uint8_t *data, uint16_t len)` | `SerialLink.c:31` | 循环等 `CDC_TransmitBusy()` 为假才提交，提交后再等 `TxState` 清零；起点与终点各 200ms 超时，超时返回 0；成功返回 len |
| `void SerialLink_UsbRx(const uint8_t *data, uint32_t len)` | `SerialLink.c:54` | 把 USB OUT 端点收到的字节喂给 `SerialProto_Feed(LINK_USB, ...)` |
| `static void bt_rx_drain(void)` | `SerialLink.c:75` | 用 `BT_RX_RING_SIZE - DMA1_Stream1->NDTR` 算出 DMA 写指针，把新增区间（含绕回时的「尾部+头部」两段）交给 `SerialProto_Feed(LINK_BT, ...)` |
| `static void bt_rx_start(void)` | `SerialLink.c:92` | 手写寄存器配置 DMA1_Stream1：PAR = `USART3->DR`、M0AR = `s_bt_ring`、NDTR = 512、通道 4、MINC + CIRC；置 `CR3.DMAR`、`CR1.IDLEIE|PEIE`，NVIC 优先级 6 |
| `static uint16_t link_send_bt(const uint8_t *data, uint16_t len)` | `SerialLink.c:118` | 登记 `s_bt_tx_ptr/len/pos`、置 `s_bt_tx_busy=1`、开 TXEIE；阻塞等信号量 1000ms，超时关中断清 busy 返回 0 |
| `uint32_t SerialLink_GetBtBaud(void)` | `SerialLink.c:141` | 返回 `s_bt_baud` |
| `void SerialLink_SetBtBaud(uint32_t baud)` | `SerialLink.c:145` | 范围 1200~921600 校验后按 `(PCLK1 + baud/2)/baud` 算 BRR（OVER8 = 0，最小 16），直接写 `USART3->BRR` |
| `void SerialLink_Init(void)` | `SerialLink.c:162` | 只在首次创建 `s_bt_tx_sem`（计数 1、初值 0），再 `bt_rx_start()` |
| `uint16_t SerialLink_Send(LinkId_t link, const uint8_t *data, uint16_t len)` | `SerialLink.c:169` | 空指针/零长/非法链路返回 0，否则转 `link_send_usb` 或 `link_send_bt` |
| `void USART3_IRQHandler(void)` | `SerialLink.c:183` | 读 SR；有 IDLE/ORE/FE/NE/PE 就读 DR 清标志，IDLE 时 `bt_rx_drain()`；TXEIE 时逐字节写 DR，写完后切到 TCIE；TC 时关 TCIE 并 `osSemaphoreRelease(s_bt_tx_sem)` |

## 四、依赖关系

- 依赖：HAL/CMSIS（`USART3`、`DMA1_Stream1`、`huart3`、`HAL_RCC_GetPCLK1Freq`）、USB 中间件（`CDC_Transmit_FS` / `CDC_TransmitBusy`，`USB_DEVICE/App/usbd_cdc_if.c:284/322`）、CMSIS-RTOS2（信号量与 `osDelay`）、[SerialProto](SerialProto.md)（`SerialProto_Feed`）
- 被依赖：[SerialProto](SerialProto.md)（`SerialProto_Send` 的最后一步）、[SerialCoreTask](SerialCoreTask.md)（`Serial_Init`、波特率读写）

## 五、约束与陷阱

- **USART3 中断优先级必须 ≥ 5**（`SerialLink.c:62`，`USART3_IRQ_PRIO = 6`），因为中断里要调 `osSemaphoreRelease`；`configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY` 为 5（`Core/Inc/FreeRTOSConfig.h:154`），数值小于 5 会触发 FreeRTOS 断言。USB 侧 `CDC_Receive_FS` 同样在中断里调 `SerialProto_Feed` → `osMessageQueuePut`，其 NVIC 优先级也必须 ≥ 5。
- **USB 发送缓冲区不能复用**：`CDC_Transmit_FS` 只登记指针（`USB_DEVICE/App/usbd_cdc_if.c:292`），数据由 USB 中断异步发出，所以 `link_send_usb` 必须等到 `TxState` 清零才返回（`SerialLink.c:34-45`）。协议层的 `s_tx`（`SerialProto.c:80`）正是靠这个约定才不需要双缓冲；`SerialLink_Send` 返回前**禁止**改动入参缓冲。
- **USB 超时 200ms、蓝牙 1000ms**（`SerialLink.c:29/60`）。USB 未连接时每次应答最多空转 200ms，而 SerialCoreTask 是最高优先级线程——断线时设备会明显卡顿；好在函数内用 `osDelay(1)` 让出 CPU，不会把系统锁死。
- **`s_bt_tx_busy` 是非原子软件门**（`SerialLink.c:119-127`）：「检查 busy → 置 busy」之间如果被另一个发送者打断，两个任务会共用同一组 `s_bt_tx_*`。目前只有 SerialCoreTask 往蓝牙发，**新增任何蓝牙发送方都要自己加锁**。
- **蓝牙接收环形缓冲 512 字节**（`SerialLink.c:59`），DMA 循环模式下如果两次 IDLE 中断之间主机连发超过 512 字节，旧数据会被 DMA 静默覆盖（无 NDTR 回绕检测）。主机遵守「一问一答」即可避免。
- **DMA1_Stream1 被独占**：`bt_rx_start` 直接 `DMA1_Stream1->CR = 0` 后忙等 `EN` 清零、`DMA1->LIFCR = 0x00000FC0` 清 Stream1 全部标志（`SerialLink.c:96-106`），其它外设不能占用该流。
- **`SerialLink_SetBtBaud` 绕开 `HAL_UART_Init`**（`SerialLink.c:151`）：重新初始化 UART 会重配引脚并清掉 `CR3.DMAR`，蓝牙接收会停；因此只改 `BRR`。代价是 `huart3.Init.BaudRate` 要**手工同步**，否则后续任何人调 `HAL_UART_Init(&huart3, ...)` 又会按旧值覆盖。该方法假设 `OVER8 = 0`。
- **改蓝牙波特率之前必须先把三件事做完**：①这次波特率要掉电保存（`SerialCoreTask.c:162` 写入 `0:/btcfg.bin`）；②应答已发出（`osDelay(50)`）；③蓝牙模块本身也改成同一个值。`SerialLink_SetBtBaud` **只改 MCU 侧**，模块不同步就再也连不上，只能靠 USB 再改回来。
- `SerialLink_Init` 不管 USB：USB 在 `InitTask.c:66` 的 `MX_USB_DEVICE_Init()` 里已经启动，本函数只负责蓝牙。

## 六、待确认

- `USART3_IRQHandler` 里 TXE 的处理没检查 `s_bt_tx_busy`，只检查 `TXEIE` 位；`link_send_bt` 在超时分支会关 `TXEIE|TCIE` 并清 busy，但发送指针仍指向调用方缓冲，若调用方在超时后立即复用该缓冲，且 TCIE 恰好还挂起一次，存在极小概率读到脏数据。
- `bt_rx_drain` 用 `512 - NDTR` 推断写指针，未处理「正好写满一圈、`pos == s_bt_rx_pos`」的情况，此时会被当成无数据。
- `link_send_usb` 在 `CDC_Transmit_FS` 返回 `USBD_FAIL` 时也会重试到 200ms 超时，没有区分「USB 未枚举」和「暂时忙」。
