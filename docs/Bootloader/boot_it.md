# boot_it（boot_it.c）

> 组件文档 | 代码行数：75 | 最后核对：`bd51f29`

## 一、总作用

bootloader 的**异常与节拍最小集合**：SysTick 只做 `HAL_IncTick`；HardFault / MemManage / BusFault / UsageFault 四个异常统一交给 `Boot_Panic`。
Panic 的展示方式是"把故障画到屏上"：背光强制点亮、整屏填暗红、LED 按故障阶段闪 N 次，然后无限循环。bootloader 没有串口调试口，屏幕是现场唯一的反馈渠道。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `Boot_Panic` | 函数 | `Inc/boot.h:190` | 不返回；参数是故障阶段号，通常传 `g_boot_stage` |
| `SysTick_Handler` | 中断 | 启动文件弱符号，由本文件强符号覆盖 | `HAL_IncTick()`，为 `HAL_GetTick/HAL_Delay` 提供时基 |
| `HardFault_Handler` / `MemManage_Handler` / `BusFault_Handler` / `UsageFault_Handler` | 中断 | 同上 | 全部转 `Boot_Panic(g_boot_stage)` |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static void panic_wait(volatile uint32_t loops)` | `boot_it.c:14` | 纯忙等循环，**刻意不用 `HAL_Delay`**（时基可能已经不可用，见第五节） |
| `void Boot_Panic(uint32_t stage)` | `boot_it.c:27` | 点亮背光 → 若 `g_boot_lcd_ready` 则整屏填 0x8000（暗红）→ 死循环：灭 LED → `panic_wait(6000000)` → 闪 `stage+1` 次（最多 8 次，亮 600000、灭 400000 个空循环） |
| `void SysTick_Handler(void)` | `boot_it.c:52` | 仅 `HAL_IncTick()` |
| `void HardFault_Handler(void)` | `boot_it.c:57` | `Boot_Panic(g_boot_stage)` |
| `void MemManage_Handler(void)` | `boot_it.c:62` | 同上 |
| `void BusFault_Handler(void)` | `boot_it.c:67` | 同上 |
| `void UsageFault_Handler(void)` | `boot_it.c:72` | 同上 |

闪灯次数的含义：**闪烁次数 = 故障时卡在哪一阶段 + 1**。`g_boot_stage` 在 [boot_main](boot_main.md) 的上电流程里逐段递增，现场数灯就知道挂在第几步，不必拆机接调试器。上限 8 次是为了防止 `g_boot_stage` 异常大时长时间看不到一次完整闪烁。

## 四、依赖关系

- 依赖：`stm32f4xx_hal`（`HAL_IncTick`）、[boot_lcd](boot_lcd.md)（`Boot_Lcd_Backlight` / `Boot_Lcd_Fill`）、[boot_main](boot_main.md) 导出的 `g_boot_stage` 与 `g_boot_lcd_ready`，以及 LED 宏 `BOOT_LED_*` 相关定义
- 被依赖：无直接调用者——中断入口靠启动文件的"弱符号转强符号"接管，不出现在调用图上；[boot_usb](boot_usb.md) 的 `Error_Handler` 也会主动调 `Boot_Panic`。

## 五、约束与陷阱

- **不用 `HAL_Delay` 是刻意的**（`boot_it.c:14`）：异常可能发生在 `HAL_Init` 之前（SysTick 未配置、`uwTick` 永不递增），那时 `HAL_Delay` 会死等。还原或重构代码时**不要顺手改成 HAL_Delay**。
- **空循环计时代与主频和优化等级强相关**：168MHz 下 600 万个空循环约半秒；把编译优化从 `-O0` 改成 `-Os` 后单个空循环的指令数变化，会让闪烁节奏肉眼可辨地变快或变慢。它只是给人看的指示，不需要精确。
- **`Boot_Panic` 里对 LCD 的调用是条件性的**（`boot_it.c:30-36`）：只有在 `g_boot_lcd_ready` 为真时才写屏。因为 LCD 走 FSMC，若故障恰好是"FSMC 配置区被踩"，再去写屏会二次 Fault（此时 HardFault 嵌套，程序跑飞）。因此任何在 LCD 初始化之前发生的故障只能靠 LED 看出来。
- **背光是无条件先点亮的**：`Boot_Lcd_Backlight(true)` 只操作 PA9 的 `BSRR`，不依赖时基与 FSMC，即使在外设都没初始化时也能执行；这样至少能保证屏幕不是黑的，操作者知道设备"活着但报错"。
- **Panic 不返回、不复位**：没有看门狗来兜底，设备会停在暗红屏 + 闪灯状态直到断电。这是有意的"保留现场"，代价是无人值守场景下必须有人断电。
- **四个 Fault 的优先级相同**：若在某 Fault 处理中再次触发 Fault 会锁死在 HardFault（优先级相同不会抢占，但会重新进入），LED 闪烁可能看不到第一轮以后的变化。

## 六、待确认

- 是否要加 `SCB->CFSR/HFSR` 的读取与显示（当前只显示阶段号，看不到具体 fault 类型），可作为调试版固件的可选增强。
- 空循环次数（6000000 / 600000 / 400000）是在 168MHz、`-O2` 下凭观感调的，没有标定实测量值；换优化等级后是否需要重调待实测。
- 产品是否需要在 Panic 后延时自动复位（而非无限循环），取决于现场运维策略，当前实现选择了"不自动复位"。
