# GUI 硬约束汇总（Gui / GuiTask / PageSelectTask / IndevDetectTask）

> 交叉索引 | 最后核对：`bd51f29`

每条约束都来自实际代码行。改 GUI 相关代码前请逐条核对。

## 一、枚举顺序 / 数组下标耦合

- `AppListType` 的 `APP_CAL` 必须保持在最后：`UserTask.h:115`；越界校验就写在 `PageSelectTask.c:53`
  （`TargetApp <= APP_NONE || TargetApp > APP_CAL`）。新增 APP 只能插在 `APP_CAL` 之前。
- `s_tiles` 的长度写死为 `HOME_TILE_NUM = 8`（`gui_home.c:27`），表体在 `gui_home.c:42-51`，两处必须同时改，
  `s_tiles` 没有用 `sizeof` 推导。
- `s_rows[]` 的行序就是焦点索引（`gui_settings.c:75`），焦点循环依赖 `SET_ROW_NUM`（`gui_settings.c:97`）。
- 休眠档位表 `s_sleep_seconds[6]` / `s_sleep_labels[6]`（`gui_settings.c:100-101`）与下拉面板的 `%6U`（`gui_settings.c:722,727`）、
  面板高度 `item_h * 6`（`gui_settings.c:430`）三处数量必须一致。
- `GuiScreen` 只能追加成员，不能插序：四个页面的初始化器分别在 `gui_home.c:157`、`gui_settings.c:829`、
  `gui_about.c:58`、`gui_diag.c:165`。

## 二、屏栈与导航

- 屏栈深度上限 `GUI_STACK_DEPTH = 4`（`gui_core.c:12`）；栈满时 `Gui_Navigate` 不压栈但仍切页（`gui_core.c:50-53`），
  会丢失返回层级。
- 屏栈内存：`s_stack[4]` + `s_current` + `s_depth`，约 21 字节 .bss（`gui_core.c:14-16`），不像 LVGL 那样有页面对象堆。
- `Gui_Back` 跳过 NULL 帧，全空时回首页（`gui_core.c:56-65`）；首页不响应 BACK（`gui_home.c:144-146`）。
- `Gui_Init` 先置 `s_current = NULL` 再进首页，保证首页 `on_exit` 不被错误调用（`gui_core.c:39-44`）。

## 三、绘制模型

- **整屏重绘 + 局部刷新，双模型共存**，没有脏矩形/缓冲。
  - 整屏：`Gui_Clear` → 全页重画，入口 `home_on_enter`（`gui_home.c:150`）、`set_draw_all`（`gui_settings.c:583`）、
    `Gui_Redraw`（`gui_core.c:82`）、`Resume_GuiTask`（`gui_task.c:107`）、方向切换后（`gui_settings.c:264,270`）。
  - 局部：只重画受影响卡片/行，`home_move`（`gui_home.c:127-128`）、`set_focus_move`（`gui_settings.c:660-661`）、
    `set_step`（`gui_settings.c:685`）、`set_draw_row`（`gui_settings.c:312`）。
  - 局部刷新的正确性依赖"先刷底色再画内容"的擦除区足够大：首页外扩 3px/2px（`gui_home.c:69-70`），
    设置页行外扩 2px（`gui_settings.c:348-349`）。焦点框或圆角参数变大时必须同步扩大擦除区。
- 绘制全部**异步入队**到 [lcd_draw_api](UserCode/Drivers/lcd_draw_api.md)：命令块池只有 16 块（`lcd_draw_api.c:17`），
  取块最多等 100ms（`lcd_draw_api.c:78`），超时**静默丢弃图元**（助手全部 `(void)` 忽略返回值）。
- 文字命令的字符串被拷进 48 字节块（`lcd_draw_api.c:18,99-106`），单条字符串 ≥48 字符会被截断。
- `Gui_RoundFrame` 每多 1px 线宽多发 1 条命令（`gui_core.c:104-111`），焦点框 thickness=2。

## 四、时间与任务时序

- `Gui_Tick` 不是严格 10ms：由 GuiTask 循环驱动（队列超时 10 tick + 处理耗时，`gui_task.c:79,88`），
  有按键时循环更快。设置页的 600ms 去抖 / 1200ms 提示条因此是"至少"这么久（`gui_settings.c:113-115`）。
- 时间比较一律用有符号差值：`gui_task.c:27`、`gui_settings.c:820,823`，不要改成 `now > deadline`。
- 从 APP 返回 GUI 后有 **1000ms 按键屏蔽窗口**（`gui_task.c:22`、`gui_task.c:104`），防止长按松手的 CLICK 二次进入。
- `Resume_GuiTask` 必须先清空 `KeyEventQueueHandle` 再恢复任务（`gui_task.c:101-106`）。
- 任务优先级：GuiTask=`osPriorityNormal`（`freertos.c:95`），IndevDetectTask=`osPriorityNormal4`（`freertos.c:109`，更高），
  LcdFlushTask=`osPriorityHigh1`（`freertos.c:81`，最高），PageSelectTask=`osPriorityHigh`（`freertos.c:88`）。
- 任务栈：GuiTask 512×4B、PageSelectTask 512×4B、IndevDetectTask 128×4B（`freertos.c:94,87,108`）。
- 队列深度：`KeyEventQueue` 8（`freertos.c:321`）、`BeezerQueue` 8（`freertos.c:324`）、`AppSwitchQueue` **1**（`freertos.c:315`）、
  `LcdMsgQueue` 48（`freertos.c:318`）。`Put` 失败一律静默丢弃。

## 五、设置项与硬件

- `Screen_ShowFlip` 语义取反：`0` = 反色开启（`gui_settings.c:181,225`、`InitTask.c:229-233`）。
  改这个字段前先读这两处。
- 蜂鸣器音量为 0 时**禁止**走 `(volume-1)/2` 的 CCR 计算，否则会溢出成 32767 使三极管常通发热：
  `IndevDetectTask.c:45-48`、`InitTask.c:212-224`、`gui_settings.c:234-239` 三处都有防护。
- 屏幕方向（旋转 / 左右翻转）只改 MADCTL 0x36（`ST7789.c:24-27`），改完必须 `Gui_Redraw()`（`gui_settings.c:264,270`）。
- 亮度下限 10：`InitTask.c:204`、`gui_settings.c:493`、滑条范围 10~100（`gui_settings.c:78`）；休眠时强制 10%（`SensorTask.c:146`）。
- 亮度写入是"目标值 + 2ms 一步渐变"（`SwitchManager.c:30-50`），不是立即跳变。
- `DDS_SwapDac` 只在值真正变化时才调 `WaveGen_ApplyDacSwap()`（`gui_settings.c:246-249`），避免停止输出。
- 风扇启转/满速温度两条滑条互不约束（`gui_settings.c:89-90`），间距兜底在 `SensorTask.c:101-103`。

## 六、参数落盘

- 保存去抖 600ms、失败重试 3000ms、提示 1200ms（`gui_settings.c:113-115`）；每次改动都重置 `s_save_due`（`gui_settings.c:561-564`）。
- 离开设置页立即落盘且**忽略返回值**（`gui_settings.c:812-815`）。
- 恢复默认成功后必须清脏位（`gui_settings.c:519`），否则去抖会重复写盘。
- `UserParam_ResetCalibrationDefaults` 只恢复 `0..DMM_Res_R2K`（`UserDefineManage.c:178,591`），
  不影响屏幕 / 蜂鸣器 / 风扇 / 方向设置。
- 所有 `UserParam_SaveAllValues` 走参数互斥锁（`UserDefineManage.c:563-569`），不要在持有 IIC 锁时调用。

## 七、外设与总线

- 设备信息页探测 I2C 必须持锁：I2C1 用 `IIC1_MutexHandle`，I2C3 用 `IIC3_MutexHandle`，均 `osWaitForever`
  （`gui_diag.c:45-58`）。
- 设置页直接操作 `htim9` CH1（蜂鸣器 CCR，`gui_settings.c:235,238,504`）与 `LCD_WR_CMD`（`gui_settings.c:227,229,497`）。
- GUI 目录所有函数都只能在任务上下文调用（内部会阻塞取命令块），禁止放进 ISR。
