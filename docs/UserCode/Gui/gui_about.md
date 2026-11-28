# gui_about（gui_about.c）

> 组件文档 | 代码行数：64 | 最后核对：`bd51f29`

## 一、总作用

关于/版权页：显示 "XM Power Kit"、"开源地址 xuemeng.work"、"交流群号"、版权与许可证，以及一条操作提示。
它本身几乎不含状态，唯一的作用是作为进入设备信息页（[gui_diag](gui_diag.md)）的入口；按 SET/MODE/上键退回首页。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `gui_screen_about` | `const GuiScreen` | `gui.h:95`，定义 `gui_about.c:58` | 页面单例：`on_enter`/`on_key`/`on_draw`，`on_exit`、`on_tick` 显式 NULL |
| `Sys_Version` | `extern char[30]` | `UserTask.h:38`，二次声明 `gui_about.c:13` | 固件版本串（含 `SYS_VERSION_CODE` 形态），main.c 初始化 |

跨文件可见全局：**无**（本页只读上面两个符号）。

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static void about_draw(void)` | `gui_about.c:15` | 整屏重绘：清屏 → 标题（y=18）→ 分隔线 y=52 → 版本号胶囊（圆角卡片 y62..90 居中显示 `Sys_Version`，等宽字）→ 两行"标签 x=56 / 内容 x=152"的左右对齐信息 → 分隔线 y=160 → 两行版权（等宽、暗色）→ 底部提示 "↓ 设备信息    SET 返回" |
| `static void about_on_key(GuiKey_t key)` | `gui_about.c:38` | DOWN / RIGHT → `Gui_Navigate(&gui_screen_diag)`；ENTER / BACK / UP → `Gui_Back()`；LEFT 无响应 |
| `static void about_on_enter(void)` | `gui_about.c:54` | `about_draw()` |

## 四、依赖关系

- 依赖：[gui_core](gui_core.md)（绘制助手、`Gui_Navigate`/`Gui_Back`）、[gui_diag](gui_diag.md)（`gui_screen_diag`）、
  `UserTask.h`（`Sys_Version`）、`ui_fonts.h`（`ui_title`/`ui_text`/`ui_mono`）
- 被依赖：[gui_home](gui_home.md)（图标 7 进入本页）

## 五、约束与陷阱

- **本页是 3 层屏栈链的中间层**：首页 →（关于）→ 设备信息。屏栈深度上限 4（`gui_core.c:12`），
  再加一层嵌套就会触发"压不下栈但仍切页"的静默丢层（`gui_core.c:50-53`）。
- **`Sys_Version` 数组只有 30 字节**（`UserTask.h:38`），胶囊区宽 279px，用 `ui_mono`（9px 宽）最多显示约 31 字符；
  超长会直接画出胶囊边界。写入 `Sys_Version` 时不要用 `SYS_VERSION_CODE`（27 字符）以外的长串。
- 底部提示写"↓ 设备信息 SET 返回"，但**实际 SET 在这里是"返回"**，进入设备信息的是 ↓（或编码器右转）；
  提示文案与按键行为一致，但容易与其它页"SET = 进入"的直觉混淆。
- `about_on_key` 对 `GUI_KEY_UP` 和 `GUI_KEY_LEFT` 处理不对称：UP 返回、LEFT 什么都不做（`gui_about.c:44-50`）。
- 页面全部使用 `ui_mono`（9x14 等宽 ASCII）显示网址/QQ/版权，若字库缺字符会按 0.7 倍宽前进导致右侧错位。

## 六、待确认

- `extern char Sys_Version[30];` 在 `gui_about.c:13` 重复声明，`UserTask.h:38` 已有同样的声明，属冗余。
- 设备信息页返回时 `Gui_Back` 会回到本页并整屏重绘（`about_on_enter`），没有状态需要保留。
