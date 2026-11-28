# boot_usb（boot_usb.c）

> 组件文档 | 代码行数：189 | 最后核对：`bd51f29`

## 一、总作用

USB FS 虚拟串口（CDC-ACM）的设备侧实现：把 USB 收到的字节塞进一个环形缓冲供主循环取用，并把主循环要发的帧交给 USB 中断发出去。
它是 bootloader **唯一**与外界交互的通道：上位机通过它读信息（SYS_INFO）、写文件（FS_*）、发起升级（OTA_APPLY），协议编解码在 [boot_proto](boot_proto.md)。
整个 bootloader 没有 CubeMX 生成的 `usb_device.c` 和 `stm32f4xx_it.c`，所以初始化与 OTG 中断向量都由本文件自己完成。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `Boot_Usb_Init` | 函数 | `Inc/boot.h:303` | 注册 CDC 类并启动设备 |
| `Boot_Usb_Configured` | 函数 | `Inc/boot.h:304` | 主机是否已完成枚举配置 |
| `Boot_Usb_Read` | 函数 | `Inc/boot.h:305` | 从环形缓冲取字节 |
| `Boot_Usb_Send` | 函数 | `Inc/boot.h:306` | 阻塞发送一帧（等待上一次发送完成） |
| `hUsbDeviceFS` | 全局 | `boot_usb.c` | `USBD_HandleTypeDef`，供 `USBD_CDC_*` 回调链使用 |
| `CDC_*_FS` 五个 | USB 类回调 | `usbd_cdc_if.h` | 由 `USBD_CDC` 调用，用户不要直接调 |
| `OTG_FS_IRQHandler` | 中断 | 启动文件弱符号 | 转 `HAL_PCD_IRQHandler(&hpcd_USB_OTG_FS)` |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `void Error_Handler(void)` | `boot_usb.c:38` | 直接 `Boot_Panic(g_boot_stage)`，把 USB 初始化失败变成"闪灯"可见 |
| `uint8_t CDC_Init_FS(void)` | `boot_usb.c:44` | 置 `s_configured = 1`、`s_tx_done = 1`，把 `s_usb_rx` 设为接收缓冲并启动接收 |
| `uint8_t CDC_DeInit_FS(void)` | `boot_usb.c:55` | 清 `s_configured`，停接收 |
| `uint8_t CDC_Control_FS(...)` | `boot_usb.c:61` | 空实现，返回成功；CDC 类控制请求不改变行为 |
| `uint8_t CDC_Receive_FS(uint8_t *Buf, uint32_t *Len)` | `boot_usb.c:69` | 逐字节写入环形缓冲 `s_rx`（缓冲满则**丢弃新数据**）→ 重新 `SetRxBuffer` 与 `ReceivePacket` |
| `uint8_t CDC_TransmitCplt_FS(...)` | `boot_usb.c:90` | 置 `s_tx_done = 1`，唤醒 `Boot_Usb_Send` |
| `void Boot_Usb_Init(void)` | `boot_usb.c:109` | `USBD_Init`（FS 描述符）→ `USBD_RegisterClass`（CDC）→ `USBD_CDC_RegisterInterface` → `USBD_Start` |
| `void OTG_FS_IRQHandler(void)` | `boot_usb.c:131` | `HAL_PCD_IRQHandler(&hpcd_USB_OTG_FS)` |
| `bool Boot_Usb_Configured(void)` | `boot_usb.c:136` | 返回 `s_configured` |
| `uint32_t Boot_Usb_Read(uint8_t *dst, uint32_t max_len)` | `boot_usb.c:142` | 从环形缓冲取出不超过 `max_len` 字节，返回实际取出数 |
| `bool Boot_Usb_Send(const uint8_t *data, uint32_t len)` | `boot_usb.c:154` | 未配置、长度为 0 或超过 `PROTO_FRAME_MAX` 直接返回 false；否则等 `s_tx_done`（最多 500ms）→ 拷进 `s_tx` → `USBD_CDC_TransmitPacket` |

缓冲设计（关键）：环形缓冲 `s_rx[1024]` 与驱动收包缓冲 `s_usb_rx[64]` **是两个独立数组**。原因写在 `boot_usb.c:28-30`：若直接把 `s_rx` 当驱动缓冲，下一个 OUT 包会覆盖 `s_rx[0..63]`，小于 64 字节的帧还没被主循环取走就被冲掉，大文件传输会卡住。

## 四、依赖关系

- 依赖：STM32 USB Device 库（`usbd_core`、`usbd_cdc`、`usbd_desc`、`usbd_cdc_if`）、HAL PCD、`hpcd_USB_OTG_FS` 全局句柄、`SerialCoreTask.h` 的 `PROTO_FRAME_MAX`、[boot_it](boot_it.md) 的 `Boot_Panic`、`g_boot_stage`
- 被依赖：[boot_proto](boot_proto.md)（唯一使用者）、[boot_main](boot_main.md)（初始化与"USB 已连接"提示）

## 五、约束与陷阱

- **接收缓冲必须与环形缓冲分开**（`boot_usb.c:28-30`）：这是本项目踩过的坑，注释里写得很清楚。把 `s_usb_rx` 合并回 `s_rx` 会让小于 64 字节的帧在被读取前就被下一个包覆盖，现象是"大文件传到一半卡住"，而小数据包测试一切正常——非常难查。
- **缓冲满时丢弃新数据，不是丢弃旧数据**（`boot_usb.c:69-89`）：主循环如果长时间不取数据（例如正在擦 Flash），USB 侧会静默丢字节，上位机的帧会解析失败。协议层靠帧头重新同步（[boot_proto](boot_proto.md)），但要意识到**升级时必须让主循环保持轮询**，不能在擦除循环里长时间不调 `Boot_Proto_Poll`。
- **`Boot_Usb_Send` 失败返回值经常被忽略**（`boot_usb.c:154-188`）：长帧发送在 500ms 内没完成就返回 false，但调用方多半只关心"发了"，不检查结果。表现为"上位机偶尔收不到应答"。若出现间歇性超时，先查上位机是否及时读走了数据。
- **发送缓冲 `s_tx` 只有一帧**：发送未完成前，第二次调用会等（最多 500ms），不存在队列。多帧连发时要意识到主循环这里是阻塞的。
- **`CDC_Control_FS` 是空实现**：上位机改波特率、DTR/RTS 等请求一律被当成"接受"但无实际作用。虚拟串口本身与波特率无关，这没问题；但如果某些上位机靠 DTR 判断"设备在线"，要注意这里没有回应语义。
- **`Error_Handler` 直接 Panic**（`boot_usb.c:38`）：USB 初始化失败会让设备停在暗红屏闪烁，而不是"降级为无 USB 维护模式"。当前设计认为 USB 是维护模式的必要通道，没有它就没有意义。
- **OTG 中断向量必须由本文件提供**：bootloader 不带 `stm32f4xx_it.c`，若删掉 `OTG_FS_IRQHandler`，链接不会报错但 USB 永远不工作（默认弱符号空转）。
- **USB 时钟配置不在本文件**：`48MHz` 的 PLL 配置在 [boot_main](boot_main.md) 的 `Boot_Clock_Init` 里，改时钟时两边要对齐，否则枚举失败。

## 六、待确认

- `BOOT_USB_RX_SIZE=1024` 的余量是否够用：满速文件传输时主循环若被 Flash 擦除占住，1024 字节约等于 16 个 64 字节包；实测升级时长与丢包率未记录。
- `s_tx_done` 的 500ms 超时是经验值，没有与主机侧的实际行为（例如 Windows 的 CDC 驱动超时）对标。
- 是否需要在 `CDC_Control_FS` 里响应 `SET_CONTROL_LINE_STATE` 以支持某些上位机的连接检测，取决于上位机实现，当前未做。
