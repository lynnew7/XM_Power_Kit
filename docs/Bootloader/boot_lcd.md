# boot_lcd（boot_lcd.c）

> 组件文档 | 代码行数：291 | 最后核对：`bd51f29`

## 一、总作用

320×240 ST7789 屏的**寄存器级最小驱动**：FSMC 并行总线 + 直接寄存器配置（不走 `MX_FSMC_Init`），只实现"填色块"与"贴位图"两个绘图原语，所有界面元素都由 [boot_ui](boot_ui.md) 用这两者拼出来。
为什么另写一份：bootloader 不带 CubeMX 生成的 `fsmc.c`，也不把 HAL 的 FSMC 句柄体系引进来。这里把同样的时序参数直接写进 `FSMC_BCR1` 与 `FSMC_BTR1`，效果与主固件的 `MX_FSMC_Init` 一致（见第五节对照）。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `Boot_Lcd_Init` | 函数 | `Inc/boot.h:207` | 引脚 → 背光 → FSMC → 硬复位 → 面板初始化；**恒返回 true** |
| `Boot_Lcd_Fill` | 函数 | `Inc/boot.h:213` | 矩形填色，自带边界裁剪 |
| `Boot_Lcd_Blit` | 函数 | `Inc/boot.h:214` | 贴 RGB565 位图，自带边界裁剪 |
| `Boot_Lcd_SetWindow` | 函数 | `Inc/boot.h:212` | 设绘图窗口（`0x2A` / `0x2B`）并进入写显存（`0x2C`） |
| `Boot_Lcd_Backlight` | 函数 | `Inc/boot.h:193` | PA9 推挽开关背光，不依赖任何时基 |
| `Boot_Lcd_BacklightPwm` | 函数 | `Inc/boot.h:195` | PA9 改由 TIM1_CH2 输出 1kHz PWM，占空比 0~100 |
| `Boot_Lcd_SetInversion` | 函数 | `Inc/boot.h:209` | 发反显开关命令，面板硬复位后必须补发 |
| `Boot_Lcd_SetOrientation` | 函数 | `Inc/boot.h:211` | 用 `lcd_orientation.h` 组合 MADCTL 位 |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static void lcd_cmd(uint8_t cmd)` | `boot_lcd.c:27` | 向 `LCD_CMD` 地址写一个字节 |
| `static void lcd_data(uint8_t data)` | `boot_lcd.c:32` | 向 `LCD_DATA` 地址写一个字节 |
| `void Boot_Lcd_SetWindow(uint16_t x0, uint16_t y0, uint16_t x1, uint16_t y1)` | `boot_lcd.c:37` | `0x2A` 发 x0/x1 大端、`0x2B` 发 y0/y1、`0x2C` 进入写显存 |
| `void Boot_Lcd_Fill(uint16_t x0, uint16_t y0, uint16_t x1, uint16_t y1, uint16_t color)` | `boot_lcd.c:54` | 越界先裁剪（x1 夹到 319、y1 夹到 239，起点超过终点直接返回）→ 设窗 → 逐点写颜色。**纯软件循环，无 DMA** |
| `void Boot_Lcd_Blit(uint16_t x, uint16_t y, uint16_t w, uint16_t h, const uint16_t *pix)` | `boot_lcd.c:71` | 同样裁剪后逐点从 `pix` 拷贝；像素源按行主序，每行 `w` 个 |
| `static void boot_fsmc_init(void)` | `boot_lcd.c:89` | 开 FSMC 与 GPIO 时钟 → PE7~15、PD0/1/4/5/7~11/14/15 全 **AF12** → 直写 `BCR1`（使能 + 写使能 + 16 位宽）与 `BTR1`（ADDSET5、ADDHLD15、DATAST5、BUSTURN15、CLKDIV16、DATLAT17） |
| `static void lcd_hw_reset(void)` | `boot_lcd.c:116` | PC3 高 10ms → 低 5ms → 高 10ms |
| `static void lcd_panel_init(void)` | `boot_lcd.c:126` | ST7789 上电序列：像素格式 `0x3A` 设为 RGB565、VCOM `0xC5`、MADCTL `0x36`、porch `0xB2`、电源 `0xBB` 到 `0xC6`、`0xD0` / `0xD6`、伽马 `0xE0` / `0xE1`、`0x11` 退出睡眠 +120ms、`0x29` 开显示 |
| `void Boot_Lcd_Backlight(bool on)` | `boot_lcd.c:223` | 先把 PA9 配成推挽输出，再拉高或拉低 |
| `void Boot_Lcd_BacklightPwm(uint8_t percent)` | `boot_lcd.c:232` | PA9 切到 AF1（TIM1_CH2），`PSC=167`、`ARR=999` → 1kHz，`CCR2 = percent*10` |
| `void Boot_Lcd_SetInversion(bool on)` | `boot_lcd.c:260` | 发 `0x21` 或 `0x20` |
| `void Boot_Lcd_SetOrientation(bool rotate180, bool flip_horizontal)` | `boot_lcd.c:266` | 用 `LCD_Orientation_Madctl`（方向 3、`rotate180`、`flip_horizontal`）组合位后重发 `0x36` |
| `bool Boot_Lcd_Init(void)` | `boot_lcd.c:273` | PC3 先置高再配成输出 → `Boot_Lcd_Backlight(true)` → `boot_fsmc_init()` → `lcd_hw_reset()` → `lcd_panel_init()` → 置 `g_boot_lcd_ready = 1`，返回 true |

## 四、依赖关系

- 依赖：`lcd_orientation.h`（MADCTL 位组合）、`Inc/boot.h`（`g_boot_lcd_ready`）、直接寄存器访问 FSMC 与 GPIOD/G PIOE/GPIOC/GPIOA/TIM1
- 被依赖：[boot_ui](boot_ui.md)（全部绘制）、[boot_font](boot_font.md)（贴字模）、[boot_it](boot_it.md)（崩溃时点背光与填暗红）、[boot_main](boot_main.md)（初始化与上电顺序）、[boot_selftest](boot_selftest.md)（经 boot_ui 间接）

## 五、约束与陷阱

- **FSMC 时序是硬编码的，且必须与主固件 `MX_FSMC_Init` 保持一致**：当前 `boot_lcd.c:89-114` 与 `Core/Src/fsmc.c:57-65` 的 `BCR1` / `BTR1` 数值逐位相同。应用跳转后不会重置 FSMC，两侧参数不一致会表现为"bootloader 界面正常、应用界面雪花"这类难查的问题。改任一侧必须同步。
- **A16 借用地址线作为 RS**：命令口 `0x60000000`、数据口 `0x60020000`。这意味着 FSMC 的地址线接法不能随便改，换板子时这两个宏要一起改。
- **`Boot_Lcd_Init` 恒返回 true**（`boot_lcd.c:273-289`）：没有读 ID 校验（该屏的 ID 读回命令不一定接通），所以"屏没焊好、排线断"也会走完流程并置 `g_boot_lcd_ready`。屏是否真的在，只能靠人眼看。
- **面板硬复位后必须补发反显设置**：该面板出厂默认开反显，硬复位会清掉之前设置的状态；[boot_main](boot_main.md) 在初始化后按默认参数补发反显命令，若删掉这一步界面会变成"白底青字"。
- **绘图是纯软件逐点写，没有 DMA**：整屏 320×240 = 76800 点，清屏在 168MHz 下需数十毫秒；升级页每次进度更新只重绘进度条区域正是这个原因。别在循环里频繁整屏重绘，否则升级速度会被显示拖慢。
- **`Boot_Lcd_Backlight` 特意不依赖 `HAL_Init`**：它只操作 GPIO 寄存器，所以能在 `main()` 第一行就点亮屏，让上电到出图之间的黑屏时间最短。而 `Boot_Lcd_BacklightPwm` 用 TIM1，必须在时钟都开好之后调用，两者不能互换。
- **背光 PWM 选 1kHz 是为了避免音频噪声**：更低频率会让人耳听到屏幕啸叫，更高频率受 `ARR` 设计限制。改分频时请保持在 1kHz 附近。
- **MADCTL 在初始化里写死横屏方向**：随后 `Boot_Lcd_SetOrientation` 可以改，但初始化那一刻必须是 bootloader 画界面用的方向，否则第一帧是花的。

## 六、待确认

- `boot_fsmc_init` 里 `BCR1` / `BTR1` 的具体数值没有行内注释说明来源，需与 `Core/Src/fsmc.c` 人工对照（本次核对结论是逐位一致）。
- 屏幕型号（ST7789 控制器、320×240、并口转接板）与实物批次是否变化，仓库内无记录。
- `Boot_Lcd_Blit` 未做源位图越界检查，只按 `w` × `h` 读指针；调用方须自己保证 `pix` 至少有 `w` × `h` 个元素。
