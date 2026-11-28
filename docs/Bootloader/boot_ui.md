# boot_ui（boot_ui.c）

> 组件文档 | 代码行数：334 | 最后核对：`bd51f29`

## 一、总作用

bootloader 的**界面层**：配色常量、行布局、数字格式化、42 条中文文案，以及两个页面的绘制入口（升级页带进度条，自检页带六项列表）。
它只依赖 [boot_lcd](boot_lcd.md) 的"填矩形"与"贴位图"和 [boot_font](boot_font.md) 的"画字"，不碰业务逻辑、不做判定——判定在 [boot_main](boot_main.md)、[boot_ota](boot_ota.md)、[boot_selftest](boot_selftest.md)，本模块只负责"把结论变成画面"。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `Boot_Ui_Screen` | 函数 | `Inc/boot.h:261` | 整屏重建（标题栏 + 底栏 + 可选进度条外框） |
| `Boot_Ui_Item` | 函数 | `Inc/boot.h:268` | 画一行"标签 + 值"，按状态着色 |
| `Boot_Ui_HasBar` | 函数 | `Inc/boot.h:269` | 当前页面是否带进度条 |
| `Boot_Ui_Package` | 函数 | `Inc/boot.h:263` | 画升级包的版本/大小/CRC 三行 |
| `Boot_Ui_Progress` | 函数 | `Inc/boot.h:264` | 更新进度条与百分比 |
| `Boot_Ui_Status` | 函数 | `Inc/boot.h:265` | 写状态行（成功用白字、失败用红字） |
| `Boot_Ui_Error` | 函数 | `Inc/boot.h:266` | 写错误行（恒红） |
| `Boot_Ui_Hint` | 函数 | `Inc/boot.h:267` | 写底部提示行 |
| `Boot_Ui_ClearLine` | 函数 | `Inc/boot.h:262` | 清除一整行 |
| `Boot_Txt_*` 42 条 | 常量 | `boot_ui.c:48-83` | 界面文案 |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static const char *fmt_u32(uint32_t v, char *buf)` | `boot_ui.c:91` | 无符号十进制 |
| `static const char *fmt_percent(uint32_t percent, char *buf)` | `boot_ui.c:117` | "NN%" |
| `static const char *fmt_kb(uint32_t bytes, char *buf)` | `boot_ui.c:132` | "12.3 KB" 形式（保留一位小数） |
| `static const char *fmt_crc(uint32_t crc, char *buf)` | `boot_ui.c:153` | "0x1234ABCD" 形式 |
| `static void draw_row(uint16_t y, const char *label, const char *value, uint16_t value_color)` | `boot_ui.c:167` | 清行 → 左侧灰标签 → 右侧彩色值 |
| `void Boot_Ui_ClearLine(uint16_t y)` | `boot_ui.c:181` | 用背景色填 `y` 到 `y+19` 的这一行 |
| `void Boot_Ui_Screen(const char *title, const char *footer, bool with_bar)` | `boot_ui.c:190` | 整屏填背景 → 画标题栏与分隔线 → 画底栏 → 若带进度条则画外框并把状态行/错误行定位到升级页行号，否则定位到自检页行号 → 记下 `s_with_bar` → 字库未就绪时画一个红块提示 → 复位进度缓存 |
| `void Boot_Ui_Item(uint8_t index, const char *label, const char *value, boot_item_state_e state)` | `boot_ui.c:236` | 第 `index` 行（自检页起点 + 22 像素行距），值按状态着色：通过绿、失败红、其余灰 |
| `bool Boot_Ui_HasBar(void)` | `boot_ui.c:258` | 返回上次 `Boot_Ui_Screen` 记录的模式 |
| `void Boot_Ui_Package(const char *version, uint32_t size, uint32_t crc)` | `boot_ui.c:263` | 升级页的版本/大小/CRC 三行 |
| `void Boot_Ui_Progress(uint32_t percent)` | `boot_ui.c:276` | 百分比与上次相同则直接返回；否则先清填充区，再按比例画进度条，右侧写百分比 |
| `void Boot_Ui_Status(const char *text, bool ok)` | `boot_ui.c:309` | 写状态行，颜色随 `ok` 变 |
| `void Boot_Ui_Error(const char *text)` | `boot_ui.c:318` | 写错误行（红） |
| `void Boot_Ui_Hint(const char *text, bool warn)` | `boot_ui.c:327` | 写固定行 `ROW_HINT`（清行后写字），与页面是否带进度条无关；`warn` 为真用红色、否则灰色 |

布局常量（改界面先看这张表）：`PAD_X=16`、底栏文字行 `ROW_FOOTER=216`；升级页版本 40、大小 62、CRC 84、进度条区域 16~264 × 106~125、状态 140、错误 166；自检页首行 44、行距 22、值列 108、状态行 176、提示行 196。配色：`COL_BG` 深藏青、`COL_TITLE` 橙、`COL_OK` 绿、`COL_WARN` 红、进度条 `COL_BAR` 蓝。

## 四、依赖关系

- 依赖：[boot_lcd](boot_lcd.md)（`Boot_Lcd_Fill`、`Boot_Lcd_Blit`）、[boot_font](boot_font.md)（`Boot_Font_DrawText`、`Boot_Font_Ready`）、[boot_h](boot_h.md) 的 `boot_item_state_e` 与 `g_boot_items`
- 被依赖：[boot_main](boot_main.md)（倒计时页）、[boot_ota](boot_ota.md)（升级页）、[boot_selftest](boot_selftest.md)（自检页绘制）、[boot_img](boot_img.md)（包头回显）

## 五、约束与陷阱

- **文案由 42 条常量构成，字库字符集由脚本扫描生成**（`boot_ui.c:48-83`）：**改动任何一条中文文案都必须重跑字库生成脚本并重新构建 bootloader**，否则新字在屏上是空白。这是最容易漏的一步，相关约束也记在 [boot_font](boot_font.md)。
- **`Boot_Ui_Screen` 会同时改状态行/错误行的位置**（`boot_ui.c:190-234`）：带进度条时它们落在升级页的 140/166 行，不带时落在自检页的 176 行。因此**调用 `Boot_Ui_Status` / `Boot_Ui_Error` 之前必须已经调用过 `Boot_Ui_Screen`**，否则会画到上一页的行上。
- **`Boot_Ui_Progress` 对相同百分比直接返回**（`boot_ui.c:276-280`）：连续多次调 50% 只会画一次。若外部状态变化了（例如错误信息被清掉）但百分比没变，进度条区域不会重绘，看起来像"卡住"——需要重绘时请先降级百分比或重画整屏。
- **`Boot_Ui_Hint` 用的是固定行 `ROW_HINT`**（`boot_ui.c:327-333`）：它**不随页面模式改变**；自检页的提示行 196 与底部 footer 行 216 是两处不同位置，升级页的提示行同样落在 196，不会与 footer 重叠。
- **整屏重绘代价高**：清 320×240 全靠软件循环，一次 `Boot_Ui_Screen` 需数十毫秒；升级过程中**只允许调 `Boot_Ui_Progress` 与 `Boot_Ui_Status`**，不要在循环里重画整屏，否则升级速度会被显示拖慢。
- **字库未就绪时会画一个红块**（`boot_ui.c:190` 内的判断）：这是刻意留下的"看得见"的故障指示，避免整屏只有背景色让人以为屏坏了。删掉它会让字库问题的诊断变难。
- **布局常量是硬编码的像素值**：换分辨率（例如 240×320 竖屏）需要整体重排，不能只改一个宏；`Boot_Font_DrawText` 也不做自动换行，超宽文本会直接溢出右边界。
- 所有绘制**没有并发保护**：只有主循环在画；[boot_it](boot_it.md) 的 `Boot_Panic` 会在异常上下文里写屏，若异常恰好发生在绘制中途，屏幕会是半新半旧——这是可接受的（panic 语义就是"停在现场"）。

## 六、待确认

- 42 条文案的实际内容与"中英混排"比例未在文档中逐条列出，需以 `boot_ui.c:48-83` 源码为准。
- `Boot_Ui_Item` 的 `index` 未做上界保护（假设调用方只传 0~5），若将来自检项增加需要同步复查行高累加是否超出底栏。
