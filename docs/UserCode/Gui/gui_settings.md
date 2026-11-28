# gui_settings（gui_settings.c）

> 组件文档 | 代码行数：835 | 最后核对：`bd51f29`

## 一、总作用

系统设置页：一张可滚动的分组行列表（标题行 / 滑条 / 开关 / 下拉 / 按钮五种行类型），外加下拉选择面板、
确认框和提示条三层浮层。它负责把 `UserParam` 里"显示 / 蜂鸣器 / 信号源 / 风扇 / 恢复"五组设置项呈现出来，
改动**立即作用到硬件或运行参数**，并经 600ms 去抖后写回 `0:/uparam.bin`。
它是整个自研 GUI 中唯一实现了 `on_tick` 的页面。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `gui_screen_settings` | `const GuiScreen` | `gui.h:94`，定义 `gui_settings.c:829` | 页面单例：`on_enter`/`on_exit`/`on_key`/`on_tick`/`on_draw` 五个回调全实现 |
| `s_rows[]` | **static** `const` | `gui_settings.c:75` | 18 行定义表；焦点索引即数组下标 |
| `s_focus` / `s_edit` / `s_offset` | **static** | `gui_settings.c:104-106` | 焦点行 / 编辑态 / 列表滚动偏移 |
| `s_popup` / `s_popup_sel` | **static** | `gui_settings.c:107-108` | 下拉面板开关与选中项 |
| `s_confirm` / `s_confirm_sel` | **static** | `gui_settings.c:109-110` | 确认框类型（0 关 / 1 校准 / 2 全部）与按钮选择 |
| `s_dirty` / `s_save_due` | **static** | `gui_settings.c:117-118` | 脏标记 / 落盘到期节拍 |
| `s_toast_on` / `s_toast_until` / `s_toast_text` / `s_toast_color` | **static** | `gui_settings.c:119-122` | 提示条状态；文本只允许指向常量字符串 |

跨文件可见全局：**无**。

## 三、函数表

### 3.1 布局与取值

| 函数 | 位置 | 作用 |
|---|---|---|
| `static uint16_t set_row_top(uint8_t index)` | `gui_settings.c:134` | O(n) 累加前 index 行的 `行高+间距`，得到内容坐标下的行顶。标题行 26、一般行 44、间距 4 |
| `static uint16_t set_row_height(uint8_t index)` | `gui_settings.c:144` | 标题行返回 `SET_TITLE_H`=26，其它返回 `SET_ROW_H`=44 |
| `static uint16_t set_content_height(void)` | `gui_settings.c:148` | 全部行高 + 间距之和 |
| `static bool set_row_visible(uint8_t index)` | `gui_settings.c:158` | 行顶与行底是否与 `SET_BODY_Y0..SET_BODY_Y1`(36..239) 有交集 |
| `static int16_t set_get(uint8_t index)` | `gui_settings.c:166` | 从 `UserParam` 读该行当前值（休眠项把秒数反查成 0~5 档位，查不到回 0），最后统一钳到 `[min,max]` |
| `static void set_apply(uint8_t index, int16_t value)` | `gui_settings.c:203` | 钳位后写回 `UserParam` 并**立刻作用到硬件**，末尾 `set_mark_dirty()`；逐项行为见 3.3 |
| `static void set_value_text(uint8_t index, char *buf, uint16_t size)` | `gui_settings.c:279` | 生成行右侧的值文本：休眠档位名 / 亮度 `N%` / 音量 `N%`或"关闭" / 蜂鸣 `Nms`（`value*10`）/ 风扇 `N℃`；开关与按钮返回空串 |

### 3.2 绘制

| 函数 | 位置 | 作用 |
|---|---|---|
| `static void set_draw_row(uint8_t index)` | `gui_settings.c:312` | 画一行：不可见直接返回；顶部被裁的行只补画卡片残块；否则先刷 `y-2..y_end+2` 的底色（清焦点框残影）再画圆角卡片，再按行类型画右侧内容（滑条 / 开关 / 值文本 / "执行"或"确定"），最后给焦点行画 2px 主题蓝焦点框。编辑态卡片底色变成 RGB(30,43,77) |
| `static void set_draw_body(void)` | `gui_settings.c:415` | 把 `y=36..239` 整块填 `GUI_COL_BG`，再逐行 `set_draw_row` 重画可见行 |
| `static void set_draw_popup(void)` | `gui_settings.c:426` | 画休眠档位下拉面板（x 78..242、y 46 起、6 项 × 24px） |
| `static void set_draw_toast(void)` | `gui_settings.c:448` | `s_toast_on` 时在 y 194..222 画提示条（圆角卡片 + 主题蓝边框 + 文字） |
| `static void set_repaint(void)` | `gui_settings.c:459` | `set_draw_body()` + `set_draw_toast()`：不动标题栏的重绘 |
| `static void set_draw_confirm(void)` | `gui_settings.c:465` | 画确认框（x 30..289、y 66..174），标题/副标题随 `s_confirm` 变化，两个按钮"取消"/"确定"按 `s_confirm_sel` 高亮 |
| `static void set_draw_all(void)` | `gui_settings.c:583` | 整屏重绘：先画标题栏 "系 统 设 置" + 分隔线，再 `set_draw_body` + `set_draw_toast`。也是 `GuiScreen.on_draw` |

### 3.3 硬件/参数作用（`set_apply` 分支，`gui_settings.c:211-274`）

| 行 key | UserParam 字段 | 写入值 | 立即生效动作 | 落盘 |
|---|---|---|---|---|
| `SK_SLEEP` | `Screen_Sleeptime` | `s_sleep_seconds[value]`（0/60/300/600/1800/3600 s） | 清 `IsSleeping=false`、`Sensor_ResetIdleTimer()` 从现在重新计时；选"关闭"时立刻 `PWM_SetBrightness(Screen_Brightness)` 恢复亮度 | 是（600ms 去抖） |
| `SK_BRIGHT` | `Screen_Brightness` | value（10~100） | `PWM_SetBrightness(value)`，2ms 一步渐变到目标（SwitchManager） | 是 |
| `SK_FLIP` | `Screen_ShowFlip` | **取反**：ON → 0，OFF → 1 | `LCD_WR_CMD(0x21)` 开反色 / `0x20` 关反色（ST7789 INVERTON/INVERTOFF） | 是 |
| `SK_BEEP_VOL` | `Beezer_Volume` | value（0~100） | value>0：`__HAL_TIM_SET_COMPARE(htim9,CH1,(value-1)/2)` 并 `StartBeezer(0)` 试听；value=0：`HAL_TIM_PWM_Stop` 静音 | 是 |
| `SK_BEEP_TIME` | `Beezer_Time` | value（1~8，单位 10ms） | 只改参数，不发声 | 是 |
| `SK_DAC_SWAP` | `DDS_SwapDac` | value（0/1） | **仅当值变化时**调 `WaveGen_ApplyDacSwap()`：正在输出则按新通道重开 DMA | 是 |
| `SK_FAN_EN` | `Fan_Enable` | value（0/1） | 只改参数；SensorTask 下一次 `FAN_Regulation` 才读到 | 是 |
| `SK_FAN_TEMP` | `Fan_StartTemperature` | value（20~50） | 只改参数 | 是 |
| `SK_FAN_FULL` | `Fan_FullTemperature` | value（45~80） | 只改参数 | 是 |
| `SK_ROTATE` | `Screen_Rotate180` | value（0/1） | `LCD_SetOrientation(rotate, FlipHorizontal)` 改 MADCTL，随后 `Gui_Redraw()` 整屏重绘 | 是 |
| `SK_FLIP_HORIZONTAL` | `Screen_FlipHorizontal` | value（0/1） | `LCD_SetOrientation(Rotate180, flip)` + `Gui_Redraw()` | 是 |

### 3.4 保存 / 提示 / 恢复

| 函数 | 位置 | 作用 |
|---|---|---|
| `static void set_toast_show(const char *text, uint16_t color)` | `gui_settings.c:554` | 设提示文本/颜色，`s_toast_until = now + SET_TOAST_MS(1200)` |
| `static void set_mark_dirty(void)` | `gui_settings.c:561` | `s_dirty = true`，`s_save_due = now + SET_SAVE_DELAY_MS(600)`：每改一次就重新计时 |
| `static void set_save_pending(void)` | `gui_settings.c:566` | 调 `UserParam_SaveAllValues()`：成功清脏位并提示"已保存"；失败改为 3000ms 后重试并红字"保存失败"。两种情况都 `set_repaint` |
| `static void set_apply_hardware(void)` | `gui_settings.c:489` | 恢复默认后把硬件相关项重放一遍：亮度（越界兜底 100）→ `PWM_SetBrightness`；`Screen_ShowFlip` → 0x21/0x20；`LCD_SetOrientation`；音量（越界兜底 100）→ 改 CCR；`Sensor_ResetIdleTimer()`。**不发蜂鸣、不触发重绘** |
| `static void set_confirm_apply(void)` | `gui_settings.c:509` | 按 `s_confirm` 调 `UserParam_ResetCalibrationDefaults()` 或 `UserParam_ResetAllDefaults()`；失败红字"保存失败"，成功则 `set_apply_hardware`、**清脏位**（避免去抖再写一遍）并提示"已恢复默认"；最后 `set_draw_all` |

### 3.5 滚动与交互

| 函数 | 位置 | 作用 |
|---|---|---|
| `static uint16_t set_align_offset(uint16_t desired)` | `gui_settings.c:593` | 把偏移对齐到"不小于 desired 的最小行首"；该行首放不下一整屏时退回最大偏移 `content-view_h`，保证最后一行完整可见 |
| `static bool set_ensure_visible(uint8_t index)` | `gui_settings.c:618` | 焦点行距视口上下沿不足 4px 时调整 `s_offset`，返回偏移是否变化 |
| `static uint8_t set_next_focus(uint8_t from, int8_t dir)` | `gui_settings.c:635` | 环形前进/后退，**跳过所有 `ROW_TITLE`** |
| `static void set_focus_move(int8_t dir)` | `gui_settings.c:650` | 编辑态下无效；否则移动焦点：偏移变了或提示条在显示时整体 `set_repaint`，否则只画新旧两行 |
| `static void set_step(int8_t dir)` | `gui_settings.c:665` | 编辑态下 ±1：滑条/开关才能步进，钳到 min/max，值没变化直接返回；否则 `set_apply` 并重画本行（提示条在时整体重绘） |
| `static void set_enter(void)` | `gui_settings.c:689` | SET 键分派：滑条→进编辑态；开关→**直接翻转**；下拉→展开面板并定位到当前项；按钮→"返回"则 `Gui_Back`，否则打开确认框（默认选中"确定"） |
| `static void set_popup_key(GuiKey_t key)` | `gui_settings.c:718` | 面板内上下/左右环形移动 6 档；SET 提交 `set_apply` 后 `set_draw_all`；MODE 取消并 `set_draw_all` |
| `static void set_confirm_key(GuiKey_t key)` | `gui_settings.c:525` | 确认框内左右/上下切换按钮；SET 在"确定"上执行 `set_confirm_apply`、在"取消"上关闭并 `set_repaint`；MODE 视为取消 |
| `static void set_on_key(GuiKey_t key)` | `gui_settings.c:743` | 模��优先级：确认框 > 下拉面板 > 编辑态 > 导航态。编辑态下 LEFT/UP 减、RIGHT/DOWN 加、SET/MODE 退出编辑；导航态下上下移动焦点、SET 进 `set_enter`、MODE 返回首页 |
| `static void set_on_enter(void)` | `gui_settings.c:795` | 复位焦点到第 1 行、清编辑/面板/确认/脏位/提示条，`set_ensure_visible` 后整屏重绘 |
| `static void set_on_exit(void)` | `gui_settings.c:807` | 关闭所有浮层；**若有脏位立刻 `UserParam_SaveAllValues()` 写盘**（不看返回值） |
| `static void set_on_tick(uint32_t now_ms)` | `gui_settings.c:819` | 每轮检查两件事：脏位到期 → `set_save_pending`；提示条到期 → 隐藏并 `set_repaint`。用有符号差值比较时间，节拍回绕安全 |

### 3.6 行表（`gui_settings.c:75-95`）

| 下标 | 类型 | 文字 | UserParam 字段 | 范围 |
|---|---|---|---|---|
| 0 | TITLE | 显示设置 | — | — |
| 1 | CHOICE | 自动休眠 | `Screen_Sleeptime` | 档位 0~5 |
| 2 | SLIDER | 屏幕亮度 | `Screen_Brightness` | 10~100 |
| 3 | SWITCH | 颜色翻转 | `Screen_ShowFlip` | 0/1（**ON = 反色**） |
| 4 | SWITCH | 屏幕旋转 | `Screen_Rotate180` | 0/1（180°） |
| 5 | SWITCH | 左右翻转 | `Screen_FlipHorizontal` | 0/1 |
| 6 | TITLE | 蜂鸣器设置 | — | — |
| 7 | SLIDER | 蜂鸣音量 | `Beezer_Volume` | 0~100 |
| 8 | SLIDER | 蜂鸣时长 | `Beezer_Time` | 1~8（×10ms） |
| 9 | TITLE | 信号源设置 | — | — |
| 10 | SWITCH | DAC 输出交换 | `DDS_SwapDac` | 0/1 |
| 11 | TITLE | 风扇设置 | — | — |
| 12 | SWITCH | 风扇使能 | `Fan_Enable` | 0/1 |
| 13 | SLIDER | 启转温度 | `Fan_StartTemperature` | 20~50 |
| 14 | SLIDER | 满速温度 | `Fan_FullTemperature` | 45~80 |
| 15 | TITLE | 恢复设置 | — | — |
| 16 | BUTTON | 恢复默认校准 | 调 `UserParam_ResetCalibrationDefaults()` | — |
| 17 | BUTTON | 恢复全部参数 | 调 `UserParam_ResetAllDefaults()` | — |
| 18 | BUTTON | 返回 | `Gui_Back()` | — |

（表中共 19 行，`SET_ROW_NUM` 由 `sizeof` 推导 = 19，`gui_settings.c:97`。）

## 四、依赖关系

- 依赖：[gui_core](gui_core.md)（绘制助手、`Gui_Back`、`Gui_Redraw`）、
  `UserDefineManage`（`UserParam`、`UserParam_SaveAllValues`、`UserParam_ResetCalibrationDefaults`、`UserParam_ResetAllDefaults`）、
  `SwitchManager`（`PWM_SetBrightness`）、`ST7789`（`LCD_WR_CMD`、`LCD_SetOrientation`）、
  `tim.h`（`htim9`）、`wave_generator`（`WaveGen_ApplyDacSwap`）、`SensorTask`（`Sensor_ResetIdleTimer`、`IsSleeping`）、
  [IndevDetectTask](../Task/IndevDetectTask.md)（`StartBeezer`）
- 被依赖：[gui_home](gui_home.md)（图标 6 进入本页）、[GuiTask](../Task/GuiTask.md)（`on_tick` 由 `Gui_Tick` 驱动）

## 五、约束与陷阱

- **`Screen_ShowFlip` 的 0/1 语义与开关显示相反**（`gui_settings.c:181,225`）：`Screen_ShowFlip == 0` 才是"反色开启"，
  这是 ST7789 面板的默认状态（`InitTask.c:229-233` 同样处理）。读这个字段时不要按"1 = 翻转"理解。
  开关 ON → 写 0 → 发 `0x21` INVERTON；OFF → 写 1 → 发 `0x20` INVERTOFF。
- **音量 0 不能走 PWM 占空比公式**：`(value-1)/2` 在 0 时按 `uint16_t` 溢出成 32767，TIM9 常高、三极管常通发热
  （`gui_settings.c:234-239` 已单独处理）。
- **旋转 / 左右翻转只改 MADCTL（0x36），灰度 GRAM 内容不会跟着转**，必须先 `Gui_Redraw()` 整屏重绘
  （`gui_settings.c:264,270`）。任何新增的方向类设置都必须重绘。
- **保存是 600ms 去抖 + 3000ms 失败重试**（`gui_settings.c:113-114`）：转编码器时每次步进都会重置
  `s_save_due`，松手 600ms 后才落盘一次，避免反复擦写 `0:/uparam.bin`。
- **离开页面会立即落盘且不看返回值**（`gui_settings.c:812-815`）：若此时写盘失败，脏位被清掉、失败也不会提示。
- **恢复默认成功后必须清脏位**（`gui_settings.c:519` `s_dirty = false`）：`UserParam_ResetXxxDefaults` 内部已经
  整体落盘，若不清脏位，去抖到点会再写一次同样的数据。
- **`UserParam_ResetCalibrationDefaults` 只恢复 0..`DMM_Res_R2K`**（`UserDefineManage.c:178,591`），
  屏幕/蜂鸣器/风扇/旋转等设置保持不动；`UserParam_ResetAllDefaults` 才恢复全部（`UserDefineManage.c:595-598`）。
- **确认框默认停在"确定"上**（`gui_settings.c:709`），转一格就能取消；这是刻意的防误触设计，不要改成默认"取消"。
- **`on_tick` 不是严格 10ms**：由 GuiTask 循环驱动（队列 10ms 超时 + 处理时间），所以去抖是"至少 600ms"，
  提示条是"至少 1200ms"。
- `SET_ROW_W` 依赖 `SET_ROW_X1 - SET_ROW_X0 + 1` 的宏运算（`gui_settings.c:34`），`SET_ROW_X1=311` 超过
  `SET_BODY_Y1` 对应的屏宽 320 内是安全的，但焦点框画到 `SET_ROW_X1+2=313`，改屏宽时要同步。
- 被底部裁掉的行会**不画卡片底色也不画文字**（`gui_settings.c:353`），只靠 `set_draw_body` 的整块填色；
  滚动时依赖 `set_align_offset` 对齐行首，否则会出现半行。
- 选项值全部来自 RAM 中的 `UserParam`，`set_get` 每次都会重新钳位，因此手工改参数文件写入越界值时界面仍显示合法值，
  但硬件不会自动纠正（只有 `set_apply` 才会作用到硬件）。

## 六、待确认

- `SK_SLEEP` 选"关闭"时调用 `PWM_SetBrightness(Screen_Brightness)`（`gui_settings.c:216-218`），但休眠中
  亮度是被 `SleepingProcess` 强制成 10% 的（`SensorTask.c:146`），此处只清 `IsSleeping` 不恢复亮度是否足够，需要实测。
- `SK_FAN_TEMP` 与 `SK_FAN_FULL` 是彼此独立的滑条（20~50 / 45~80），**不保证满速温度 > 启转温度**；
  `SensorTask.c:101-103` 里 `Fan_GetDutyCycle` 会兜底 `full = start + FAN_FULL_GAP_C`，但界面上没有提示。
- `set_draw_popup` 的面板高度固定按 6 项算（`panel_h = pad*2 + item_h*6`），若休眠档位表 `s_sleep_seconds`
  增加档位，面板不会自动变高，且 `set_popup_key` 里的 `% 6U` 也要同步改。
- `s_toast_text` 注释要求"只指向常量字符串"，代码里确实只传字面量；新增调用方若传局部缓冲区会产生野指针。
