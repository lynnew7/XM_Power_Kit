# images（images/images.c / images.h）

> 组件文档 | 代码行数：113 | 最后核对：`bd51f29`

## 一、总作用

图片资源的**描述表**：每个 `ImageInfo` 只记录宽、高和外部 Flash 上的文件路径，真正的 RGB565 像素数据不编译进固件。
[lcd_draw_api](lcd_draw_api.md) 的 `lcd_draw_image` 只传指针，[graphics](graphics.md) 的 `GFX_DrawImage` 在刷屏线程里 `f_open` + 校验文件大小 + 分块 DMA。
它本身**没有任何函数、没有任何像素数据**。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `ImageInfo` | 结构体类型 | `images.h:10-14` | `width`/`height`(uint16) + `path[48]` |
| `IMAGE_PATH_MAX` = 48 | 宏 | `images.h:7` | 路径缓冲长度 |
| `ImageInfo` 常量 22 个 | 全局常量 | `images.h:19-49` | 见第三节目录 |

## 三、目录（图片清单）

| 图片 | 定义位置 | 尺寸 | 文件 | 用途 |
|---|---|---|---|---|
| `img_IN_16x20` | `images.c:3` | 16x20 | `0:/images/IN_16x20.bin` | "输入"指示图标 |
| `img_FIRE_16x20` | `images.c:5` | 16x20 | `0:/images/FIRE_16x20.bin` | 温度/过热图标 |
| `img_FAN_16x16` | `images.c:7` | 16x16 | `0:/images/FAN_16x16.bin` | 风扇图标 |
| `img_energy_16x20` | `images.c:9` | 16x20 | `0:/images/energy_16x20.bin` | 能量图标 |
| `img_time_18x18` | `images.c:11` | 18x18 | `0:/images/time_18x18.bin` | 时间图标 |
| `img_wave1_212x57` ~ `img_wave14_212x57` | `images.c:13-39` | 212x57 | `0:/images/waveN_212x57.bin` | 14 种波形预览图（AWG 选择页） |
| `img_DMM_DC_30x30` | `images.c:41` | 30x30 | `0:/images/DMM_DC_30x30.bin` | 万用表直流符号 |
| `img_dy_56x56` | `images.c:44` | 56x56 | `0:/images/dy.bin` | 主界面图标：电源 |
| `img_sbq_56x56` | `images.c:45` | 56x56 | `0:/images/sbq.bin` | 示波器 |
| `img_bxfsq_56x56` | `images.c:46` | 56x56 | `0:/images/bxfsq.bin` | 信号源 |
| `img_wyb_56x56` | `images.c:47` | 56x56 | `0:/images/wyb.bin` | 万用表 |
| `img_cgq_56x56` | `images.c:48` | 56x56 | `0:/images/cgq.bin` | 传感器 |
| `img_jiaozhun_56x56` | `images.c:49` | 56x56 | `0:/images/jiaozhun.bin` | 校准 |
| `img_sz_56x56` | `images.c:50` | 56x56 | `0:/images/sz.bin` | 设置 |
| `img_xinxi_56x56` | `images.c:51` | 56x56 | `0:/images/xinxi.bin` | 关于/信息 |
| `img_pd_56x56` | `images.c:52` | 56x56 | `0:/images/pd.bin` | USB PD 协议检测 |

## 四、依赖关系

- 依赖：无（只含 `stdint.h`）；文件读取在 [graphics](graphics.md) 的 `GFX_DrawImage`（`graphics.c:649`）
- 被依赖：[lcd_draw_api](lcd_draw_api.md)（`DRAW_IMAGE` 命令携带 `ImageInfo*`）、GUI 主界面与各 APP

## 五、约束与陷阱

- **文件内容是"裸 RGB565"，大小必须严格等于 `width*height*2`**：`GFX_DrawImage` 用 `f_size(&image_fil) != total_bytes` 做校验（`graphics.c:660`），不匹配直接放弃绘制、**不报错**。换图时尺寸写错 = 图片永远画不出来。
- **不编译进固件**：像素数据在外部 Flash 的 FATFS（`0:/images/`），所以 ① 换图标不用重烧固件；② FLASH/FATFS 故障时所有图标消失（`InitTask.c:74`）；③ 图片文件被上位机改动后必须调 `GFX_RequestCacheInvalidate`（`graphics.c:914`）——图片虽然每次开关文件，但字库缓存与文件槽仍会失效。
- **宽 × 2 ≤ 3200 字节**：单行字节数不能超过 `pixel_flush_buf` 的 3200 字节（`graphics.c:670-674`），即宽度 ≤1600 像素；现最大 212 宽，安全。
- **每个 `path` 必须是编译期常量**：`ImageInfo` 以指针形式经命令队列传给刷屏线程，栈上临时对象会悬垂。
- **`GFX_DrawImage` 用的是 `static FIL image_fil`**（`graphics.c:658`），不占 `GFX_FILE_CACHE_NUM` 的 10 个常驻槽，但每次绘制都要 `f_open/f_close`，主界面一屏 8 个图标 = 8 次开关；切页时才有这个开销，是刻意的取舍。
- **路径前缀是 `0:/images/`**，资源源目录 `图片与字体/images/`；文件名与变量名不完全一致（例如 `img_dy_56x56` → `dy.bin`，不带尺寸后缀）。

## 六、待确认

- `images.h:13` 注释举例 `0:/images/bootlogo_320x240.bin`，但本工程已无此图（启动画面在 bootloader）。
- `images.c:54-59` 有若干空行，疑似删除了图片定义，无功能影响。
