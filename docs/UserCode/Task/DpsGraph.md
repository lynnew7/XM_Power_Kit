# DpsGraph（DpsGraph.c / DpsGraph.h）

> 组件文档 | 代码行数：560 | 最后核对：`bd51f29`

## 一、总作用

它是数控电源的「10 秒趋势图」显示页：接收 DPS 主循环按约 38ms 推送的电压/电流/功率采样点，维护 266 点的环形缓冲，再把三张小图（V/A/W）各自自动量程后整帧重绘到 LCD。
它只负责"画"，不读 ADC、不算功率、不做保护；采样时点、页面切换、刷新节拍全部由 [DpsCoreTask](DpsCoreTask.md) 驱动。
渲染采用「8 列一条分块 + 每块一次 `lcd_draw_data()`」的方式，一帧 34 次 DMA 命令。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `DPS_GRAPH_SAMPLE_NUM` | 宏 `266` | `DpsGraph.h:23` | 环形缓冲点数，**必须等于绘图区列数**，有编译期 `#error` 校验（`DpsGraph.c:44`） |
| `DPS_GRAPH_SAMPLE_PERIOD_MS` | 宏 `38` | `DpsGraph.h:25` | 采样周期（ms），266×38 ≈ 10.1s；实际由 DpsCoreTask 用系统节拍判定 |
| `DpsGraph_Reset` | 函数 | `DpsGraph.h:30` | 清空采样缓冲、量程、刻度缓存（进入 APP 时调用） |
| `DpsGraph_Sample` | 函数 | `DpsGraph.h:38` | 压入一点（电压/电流/功率），环形推进 head |
| `DpsGraph_DrawChrome` | 函数 | `DpsGraph.h:43` | 清绘图区底色并让刻度缓存失效（切页时调用） |
| `DpsGraph_DrawFrame` | 函数 | `DpsGraph.h:51` | 重绘一整帧：更新三路量程 → 重画刻度文字 → 分块渲染曲线 → 压最新值标签 |

本组件**没有**跨文件全局变量，全部状态都在 `static` 里（见第五节内存预算）。

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static const DpsSample_t *sample_at(uint16_t index)` | `DpsGraph.c:124` | 环形索引换算：`index=0` 为最旧样本。用两次减法代替取模（266 不是 2 的幂） |
| `static float sample_value(const DpsSample_t *s, uint8_t ci)` | `DpsGraph.c:131` | 按通道号 0/1/2 取电压/电流/功率字段 |
| `static float nice_step(float raw)` | `DpsGraph.c:142` | 把跨度取整到 1/2/5×10^n。用乘 10/乘 0.1 循环实现，**不引 `log10f`/`powf`**，省 libm 依赖 |
| `static void axis_make_labels(uint8_t ci)` | `DpsGraph.c:162` | 生成上下限刻度文字：上限 <1 时换 mV/mA/mW，按量级选 0/1/2 位小数，写进 `axis[ci].lbl_hi/lbl_lo`（各 8 字节） |
| `static void axis_update(uint8_t ci, float ref, uint8_t use_ref)` | `DpsGraph.c:185` | 扫一遍全部有效样本求 min/max（`use_ref` 时并入目标值），跨度不足 `min_span` 时以中点撑开，上下各留 6%，下限钳 0，再按 1/2/5 步长取整；**带迟滞**：只有越界或新量程窄于当前 60% 才换挡。换挡时更新 `axis[]` 并重算刻度文字 |
| `static int16_t column_index(uint16_t col)` | `DpsGraph.c:269` | 屏幕列 → 采样索引，一列一点、最新点在最右列；返回负表示该列无数据 |
| `static int16_t value_to_y(uint8_t ci, float v)` | `DpsGraph.c:278` | 数值 → 小图内行坐标，钳在小图上下边界 |
| `static uint16_t text_width(const FontInfo *font, const char *s)` | `DpsGraph.c:287` | 估算字符串像素宽（小数点按 `font_width*6/10+1`），与 `graphics.c` 的字宽步进保持一致 |
| `static void draw_label(uint16_t y, const char *text, uint16_t color)` | `DpsGraph.c:299` | 在左栏（x 0..50）右对齐画一个刻度值，先刷底色再画字 |
| `static void labels_refresh(void)` | `DpsGraph.c:307` | 与 `shown_lbl_hi/lo` 影子串比较，只有文字变化才重画左栏刻度 |
| `static void draw_value_tag(uint8_t ci)` | `DpsGraph.c:328` | 在右端画最新值标签（5x7 小字 + 单位）。纵向取标签覆盖段内曲线最高点再上移，越界则改画到曲线下方；用 `fmt_fixed_digits` 定点格式化 |
| `static void render_curves(float tgt_v, float tgt_c, uint8_t power_on)` | `DpsGraph.c:382` | 整帧渲染：按 8 列切片，逐块在 `block_buf` 里依次铺底色 → 三个小图底槽/边框 → 逐列面积填充+折线 → 目标值虚线（`power_on` 且仅 V/A 两图）→ 竖直网格，然后每块一次 `lcd_draw_data()` 交给刷屏线程 |
| `void DpsGraph_Reset(void)` | `DpsGraph.c:97` | `memset` 采样缓冲、`sample_head/sample_count` 归零、三路量程 `valid=0`、`labels_drawn=0` |
| `void DpsGraph_Sample(float voltage, float current, float power)` | `DpsGraph.c:113` | 写 `samples[sample_head]`，head 环形 +1，count 封顶 266。只碰采样缓冲，不触发绘制 |
| `void DpsGraph_DrawChrome(void)` | `DpsGraph.c:487` | 用底色填满 x 0..319 / y 110..239 并置 `labels_drawn=0`，下一帧强制重画刻度 |
| `void DpsGraph_DrawFrame(float target_voltage, float target_current, uint8_t power_on)` | `DpsGraph.c:492` | 公开入口：`axis_update` ×3（V 并目标电压、A 并目标电流、W 不带参考）→ `labels_refresh` → `render_curves` → `draw_value_tag` ×3 |

## 四、依赖关系

- 依赖：`lcd_draw_api`（`lcd_draw_data`/`lcd_draw_rect`/`lcd_draw_string`，阻塞到本块 DMA 完成）、`graphics`（`font` 字模 `NotoMono10x14`/`Mono5x7`）、`format`（`fmt_fixed_unit`/`fmt_fixed_digits`）
- 被依赖：[DpsCoreTask](DpsCoreTask.md)：`DpsGraph_Reset`（`Resume_DpsCoreTask`）、`DpsGraph_Sample`（主循环 38ms 节拍）、`DpsGraph_DrawChrome`（`DrawDpsGraphPage`）、`DpsGraph_DrawFrame`（`dsp_graph_page_refresh_handler`）

### 数据流（10 秒曲线）

```
CB_DPS_ADC_ConvCpltCallback        ADC 回调，每次 64 对采样
  → Voltage / Current / Power      全局实时值（IIR 后）
  → [DpsCoreTask 主循环] osKernelGetTickCount() 距今 ≥38ms
  → DpsGraph_Sample()              写入环形缓冲，graph_frame_pending = 1
  → dsp_graph_page_refresh_handler() 仅当当前页是曲线页/从曲线页进入的数位页
  → DpsGraph_DrawFrame()           量程 → 刻度 → 整帧渲染
```

采样只在**所有页面**的主循环里进行（不只是曲线页），所以切出再切回，曲线仍在滚动，只是不绘制。

## 五、约束与陷阱

- **`DPS_GRAPH_SAMPLE_NUM` 必须等于绘图区列数 `PLOT_X1 - PLOT_X0 + 1`（266）**，`DpsGraph.c:44` 有 `#error` 拦截。一列一点是"滚动时只整像素平移、历史曲线形状固定"的前提；若改成非 1:1 就必须在列与点之间插值，`column_index` 的小数相位会让历史曲线每帧"蠕动"（`DpsGraph.c:266-268` 注释）。
- **量程换挡只能按整 1/2/5 步长、且必须带迟滞**：无条件每帧重算会因 6% 余量与下限钳 0 的相互作用让刻度一直跳（`DpsGraph.c:230-231`、`DpsGraph.c:250-253` 两处注释）。收紧判据是"新量程 < 当前 60% 且完全落在旧量程内"，不能用"上下各缩 35%"，否则 15V→1V 后永远卡在 0~15V。
- **单条块缓冲 2080 字节，一帧 34 次 DMA**：`BLOCK_W=8`、`BLOCK_ROWS=130`，`static uint16_t block_buf[8*130]`（`DpsGraph.c:94`）。改为更大块会成倍增加 RAM，改小则 DMA 命令数上升。`lcd_draw_data()` 会阻塞到本块 DMA 完成，**缓冲才能安全复用**；若不阻塞，下一块会在上一块传输途中改写像素。
- **`draw_value_tag` 必须在 `render_curves` 之后调用**（`DpsGraph.c:326`、`DpsGraph.c:500-501`）：它依赖整帧像素已经落屏，否则标签会被后续块缓冲覆盖。
- **`lcd_draw_data` 里每块宽度必须是 8 的倍数（最后一行为余数）**（`DpsGraph.c:387-388`），末块宽度小于 `BLOCK_W`。
- 内存预算（STM32F407**VE**，SRAM 128KB 无 CCM）：采样缓冲 `266 × 12B = 3192B`、块缓冲 `2080B`、三路 `Axis_t` 与两套 8 字节影子串约 120B，合计约 5.4KB 静态 RAM。`DpsSample_t` 用 3 个 float 而非 int16 定点，已是为精度/量程自适应付出的代价，不要在里面加字段。
- **不引 `log10f`/`powf`**（`DpsGraph.c:140`）：`nice_step` 用乘 10 循环实现，避免 libm 体积；同理标签一律走 `format.h` 的定点格式化，全工程禁 `printf("%f")`。
- `sample_at` 用两次条件减法而非 `% 266`，改动缓冲长度时不要把这段简化成取模（除法比两次减法贵，且不利于中断期间的一致性）。
- 本模块**不含任何 OVP/OCP 逻辑**，曲线页上的"目标值虚线"只是视觉参考（`COL_TARGET`），不要把它误当保护阈值表示。

## 六、待确认

- `DpsGraph.h:25` 注释"266 × 38ms ≈ 10 秒"，实际 266×38 = 10108ms；DpsCoreTask 用"距上次采样 ≥38ms"的节拍判定，主循环本身 10ms 量化，实际窗口会略长。
- `DpsGraph_DrawChrome` 把整块绘图区刷成 `COL_BG`，而左栏刻度文字由 `labels_refresh` 重画；若 `DrawFrame` 在 `DrawChrome` 之前被调用（当前 `DrawDpsGraphPage` 的顺序是对的），刻度会短暂缺失——调用顺序在 DpsCoreTask 一侧，见其文档。
- `axis_make_labels` 的 `lbl_hi/lbl_lo` 各 8 字节，`fmt_fixed_unit` 超长会被截断，但 36.0V/10.0A 量级不会触发；仅在人为把量程上限推到 1000+ 单位时可能出现截断。
