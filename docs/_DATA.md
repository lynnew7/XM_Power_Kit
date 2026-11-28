# 数据速查（工具实测，非人工转录）

> 生成于提交 `bd51f29`。改动任务、栈大小或内存布局后请重新运行本文末尾的生成命令。

## 一、Flash / RAM 占用（build/Release 实测，`arm-none-eabi-size`）

| 镜像 | text | data | bss | 约束 |
|---|---|---|---|---|
| 应用 `XM_Power_Kit.elf` | 172992 B | 33540 B | 72568 B | 链接地址 0x08010000，应用区上限 448 KB (458752 B) |
| Bootloader `XM_Power_Kit_Boot.elf` | 43564 B | 468 B | 39388 B | 链接地址 0x08000000，上限 48 KB (49152 B) |

读表要点：

- 实际写入 Flash 的量约为 `text + data`（约 201 KB / 448 KB，余量约 250 KB）。
- `data + bss` 是 RAM **静态**占用，约 103.6 KB；本芯片 SRAM 共 128 KB，
  另有 FreeRTOS 堆 `ucHeap` **32 KB**（地址 0x10000000，即 CCM 区，见下表），
  因此余量非常薄——新增全局缓冲前务必重新 size 一次。
- Bootloader 的 48 KB 上限只剩约 5.5 KB，改 bootloader 要特别小心。

## 二、FW 大符号（应用镜像，按 size 降序取前 25）

| 符号 | 地址 | 大小 | 归属提示 |
|---|---|---|---|
| `ucHeap` | 0x10000000 | 32768 | FreeRTOS 堆（CCM） |
| `glyph_pool` | 0x20001327 | 8192 | 字形缓存池 |
| `grid_data` | 0x08037a04 | 7622 | 示波器网格（.rodata） |
| `DSO_ADC_BUFFER` | 0x2000a5a4 | 5632 | 示波器 ADC DMA 缓冲 |
| `fs` | 0x2000f84c | 4148 | FATFS 工作区 |
| `fft_real` / `fft_imag` | 0x2000851c / 0x2000751c | 各 4096 | FFT 输入/输出 |
| `Start_PageSelectTask` | 0x0802fb00 | 3260 | 页面切换任务栈 |
| `pixel_flush_buf` | 0x20003732 | 3200 | LCD 像素刷屏缓冲 |
| `stretched_buf` | 0x200061d8 | 2881 | 波形拉伸缓冲 |
| `samples` | 0x2000c53c | 3192 | —— |
| `dso_scratch` | 0x20009528 | 3216 | 示波器临时区 |
| `block_buf` | 0x2000bbde | 2080 | Flash 块缓冲 |
| `FFT_TW_SIN` / `FFT_TW_COS` | 0x08036154 / 0x08036958 | 各 2052 | 窗函数/旋转因子常量表（.rodata） |
| `fft_amp_sq` | 0x20006d1c | 2048 | 幅度平方 |
| `cal_main_page_handler` | 0x080268b4 | 4020 | 校准主页面 |
| `dsp_graph_page_refresh_handler` | 0x0802285c | 1664 | 电源曲线页刷新 |

> 注：`Start_XXX` 是任务函数本体，体积含栈上大数组；`*.lto_priv.0` 后缀是 LTO 把 static 变量改名后的结果，
> 建议看名字前半段即可。

## 三、FreeRTOS 任务表（`Core/Src/freertos.c:64-161` 实测）

| 任务 | 句柄变量 | 栈 (words × 4B) | 优先级 | 创建位置 |
|---|---|---|---|---|
| InitTask | `InitTaskHandle` | 384 × 4 = 1536 B | osPriorityRealtime7 | freertos.c:337 |
| SensorTask | `SensorTaskHandle` | 192 × 4 = 768 B | osPriorityRealtime | freertos.c:340 |
| LcdFlushTask | `LcdFlushTaskHandle` | 512 × 4 = 2048 B | osPriorityHigh1 | freertos.c:343 |
| PageSelectTask | `PageSelectTaskHandle` | 512 × 4 = 2048 B | osPriorityHigh | freertos.c:346 |
| GuiTask | `GuiTaskHandle` | 512 × 4 = 2048 B | osPriorityNormal | freertos.c:349 |
| DpsCoreTask | `DpsCoreTaskHandle` | 512 × 4 = 2048 B | osPriorityNormal | freertos.c:352 |
| IndevDetectTask | `IndevDetectTaskHandle` | 128 × 4 = 512 B | osPriorityNormal4 | freertos.c:355 |
| PIDTask | `PIDTaskHandle` | 256 × 4 = 1024 B | osPriorityNormal1 | freertos.c:358 |
| CalibrateTask | `CalibrateTaskHandle` | 512 × 4 = 2048 B | osPriorityNormal | freertos.c:361 |
| AwgTask | `AwgTaskHandle` | 256 × 4 = 1024 B | osPriorityNormal | freertos.c:364 |
| DmmCoreTask | `DmmCoreTaskHandle` | 512 × 4 = 2048 B | osPriorityNormal | freertos.c:367 |
| PdTask | `PdTaskHandle` | 512 × 4 = 2048 B | osPriorityNormal | freertos.c:370 |
| DsoCoreTask | `DsoCoreTaskHandle` | 512 × 4 = 2048 B | osPriorityNormal | freertos.c:373 |
| SerialCoreTask | `SerialCoreTaskHandle` | 384 × 4 = 1536 B | osPriorityRealtime1 | freertos.c:376 |

容易看错的地方：

- `stack_size` 的单位是 **word（4 字节）**，不是字节。把 "512" 当成字节是最常见的事故。
- 所有 APP 任务优先级都是 osPriorityNormal，彼此互不抢占；
  **唯一的高实时任务**是 SerialCoreTask（Realtime1）、SensorTask（Realtime）和 InitTask（Realtime7）。

## 四、同步对象（`Core/Src/freertos.c`）

| 对象 | 类型 | 容量 | 说明 |
|---|---|---|---|
| `LcdMsgQueueHandle` | 队列 | 48 × sizeof(refresh_msg_t*) | GFX 绘制命令队列；**满了会阻塞生产者** |
| `KeyEventQueueHandle` | 队列 | 8 × sizeof(KeyEventMsg_t) | 按键事件 |
| `AppSwitchQueueHandle` | 队列 | 1 × sizeof(AppListType) | APP 切换请求（深度 1，会覆盖语义） |
| `BeezerQueueHandle` | 队列 | 8 × uint16_t | 蜂鸣器时长 |
| `SerialReqQueueHandle` | 队列 | 3 × ProtoFrame_t | 上位机请求帧 |
| `IIC1_MutexHandle` / `IIC3_MutexHandle` | 互斥锁 | —— | I2C 总线 |
| `Flash_MutexHandle` | 互斥锁 | —— | 外部 Flash/FATFS |
| `FLASH_TX/RX_Cplt_SemHandle` | 信号量 | 1 | W25Qxx DMA 完成 |
| `LCD_DMA_Cplt_SemHandle` | 信号量 | 1 | LCD DMA 完成 |

## 五、重新生成命令

```bash
arm-none-eabi-size build/Release/XM_Power_Kit.elf build/Release/Bootloader/XM_Power_Kit_Boot.elf
arm-none-eabi-nm --print-size --size-sort -S build/Release/XM_Power_Kit.elf | tail -30
grep -nE '_attributes =|\.stack_size|\.priority' Core/Src/freertos.c
```
