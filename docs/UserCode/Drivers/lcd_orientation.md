# lcd_orientation（lcd_orientation.h）

> 组件文档 | 代码行数：47 | 最后核对：`bd51f29`

## 一、总作用

ST7789 MADCTL(0x36) 方向参数的**单一事实来源**：把"编译期基准方向 DIS_DIR"、"整机倒装 180°"、"面板左右镜像"
三个维度组合成一个 8 位 MADCTL 值。主程序与 bootloader 共用这一份头文件，避免两边各算一套出现方向不一致。
它只有宏和一个 `static inline`，没有任何 .c 文件。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `LCD_MADCTL_DIR0` = 0x00U | 宏 | `lcd_orientation.h:20` | 竖显：MY=0 MX=0 MV=0 |
| `LCD_MADCTL_DIR1` = 0xA0U | 宏 | `lcd_orientation.h:21` | 横显 90°：MY=1 MX=0 MV=1 |
| `LCD_MADCTL_DIR2` = 0xC0U | 宏 | `lcd_orientation.h:22` | 竖显 180°：MY=1 MX=1 MV=0 |
| `LCD_MADCTL_DIR3` = 0x60U | 宏 | `lcd_orientation.h:23` | 横显 270°：MY=0 MX=1 MV=1，**本机使用** |
| `LCD_MADCTL_ROTATE180_MASK` = 0xC0U | 宏 | `lcd_orientation.h:25` | MY|MX，180° 旋转时异或 |
| `LCD_MADCTL_MIRROR_H_MASK` = 0x80U | 宏 | `lcd_orientation.h:26` | 仅 MY，左右镜像时异或（**不能用 MX**） |
| `LCD_MADCTL_FOR_DIR(dir)` | 宏 | `lcd_orientation.h:29` | 把 `DIS_DIR`(0~3) 映射为基准 MADCTL；非 0/1/2 一律取 DIR3 |
| `static inline uint8_t LCD_Orientation_Madctl(uint8_t base, uint8_t rotate180, uint8_t flip_horizontal)` | 内联函数 | `lcd_orientation.h:34` | `base ^= rotate180?0xC0:0`，再 `^= flip_horizontal?0x80:0` |

## 三、目录（参数表与使用点）

| 项 | 位置 | 说明 |
|---|---|---|
| MADCTL 各方向基准值 | `lcd_orientation.h:20-23` | 见上表；`DIR3=0x60` 对应 320x240 横向正向 |
| 组合方式 | `lcd_orientation.h:34-45` | 180° ⇔ 翻转 MY+MX；左右镜像 ⇔ 只翻 MY；两者同时开 ⇔ 只剩 MY（上下镜像） |
| 本机取值 | `ST7789.h:27` `DIS_DIR=3` | `LCD_Init` 用 `LCD_MADCTL_FOR_DIR(DIS_DIR)` 写初值（`ST7789.c:117-126`） |
| 上电应用用户参数 | `UserCode/Task/InitTask.c:236` | `LCD_SetOrientation(UserParam.Screen_Rotate180, UserParam.Screen_FlipHorizontal)` |
| 设置页实时改方向 | `UserCode/Gui/gui_settings.c:262` / `:268` / `:498` | 改参数后立刻调用 `LCD_SetOrientation` 生效 |
| 实际写屏 | `ST7789.c:24-27` | 写 0x36 命令后写组合值 |

## 四、依赖关系

- 依赖：无（只含 `stdint.h`）
- 被依赖：[ST7789](ST7789.md)（`ST7789.c:3` 引入）、bootloader（同路径头文件）

## 五、约束与陷阱

- **左右镜像只能用 MY(0x80)，禁止用 MX(0x40)**：本机面板在 MV=1 横显下实测 MX 会同时左右+上下翻转（等价 180°），见 `lcd_orientation.h:16-17` 的明确注释。用 MX 做"左右镜像"会得到上下颠倒的画面。
- **180° 与镜像可叠加，不要当成互斥开关**：两个开关都打开时结果 = `base ^ 0xC0 ^ 0x80`，对 DIR3(0x60) 就是 0x20（只翻 MV），语义上等于"上下镜像"，是合法组合。
- **基准方向是编译期常量**：改 `DIS_DIR` 必须同时改 `LCD_MADCTL_FOR_DIR` 用的宏表和 `ST7789.h:27`，且 bootloader 里同样的 `DIS_DIR` 也要改，否则升级页方向与主程序不一致。
- **MADCTL 只管扫描方向，不管分辨率**：任何方向下窗口坐标仍是 0~319 / 0~239，竖屏显示需要上层自己交换坐标，驱动不会自动处理。
- **该头文件只有 inline 函数与宏**：放在头里由每个包含者各自内联，无链接符号，可安全在中断里调用。

## 六、待确认

- `lcd_orientation.h:12` 注释给出"180° 旋转 0x60 -> 0xA0"，而 `0xA0` 同时又是 `LCD_MADCTL_DIR1` 的值；数值上是巧合，改名时不要按名字想当然。
- bootloader 目录未在本组件范围内逐一核对是否真的包含本头文件（注释声称"共用一份"）。
