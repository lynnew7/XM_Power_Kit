# boot_font（boot_font.c）

> 组件文档 | 代码行数：246 | 最后核对：`bd51f29`

## 一、总作用

点阵字库加载与渲染。字库是本项目自定义的 `BFNT` 二进制格式（不是标准点阵字库），**优先从外部 Flash 的 `0:/font/bootloader/boot.bin` 读取，读不到就回落到编译进 flash 的内嵌字库**——双保险让 bootloader 即使 Flash 文件系统坏了也还能显示文字。
只支持 RGB565 单色点阵。因为卖家面板没有硬件透明色功能，每个字模都要**先按背景色展开成位图再贴上去**，所以本模块还负责生成 `s_pix` 这一步。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `Boot_Font_Init` | 函数 | `Inc/boot.h:219` | 尝试外部字库，失败则用内嵌；成功返回 true |
| `Boot_Font_Ready` | 函数 | `Inc/boot.h:220` | 字库是否可用 |
| `Boot_Font_TextWidth` | 函数 | `Inc/boot.h:221` | 计算文本宽度（像素）；字库未就绪返回 0 |
| `Boot_Font_DrawText` | 函数 | `Inc/boot.h:222` | 在指定位置用前景/背景色画一串 UTF-8 文本 |
| `BOOT_FILE_FONT` | 宏 | `Inc/boot.h` | `0:/font/bootloader/boot.bin` |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static uint16_t rd16(const uint8_t *p)` | `boot_font.c:40` | 小端读 16 位 |
| `static uint32_t rd32(const uint8_t *p)` | `boot_font.c:45` | 小端读 32 位 |
| `static bool font_use(const uint8_t *data, uint32_t len)` | `boot_font.c:51` | 校验包头：magic 为 `BFNT`、高度不超过 32、字模数大于 0、索引区不越过文件末尾；通过后把 `s_font` 指向该缓冲 |
| `static bool font_load_file(const char *path)` | `boot_font.c:77` | 读整个文件进静态缓冲 `s_buf`，再交给 `font_use` 校验 |
| `void Boot_Font_Init(void)` | `boot_font.c:93` | 先试 `FONT_PATH`（`0:/font/bootloader/boot.bin`），再试 `FONT_PATH_ALT`（`0:/font/boot.bin`），都不行则使用链接进来的 `_binary_boot_font_bin_start` 到 `_end` |
| `bool Boot_Font_Ready(void)` | `boot_font.c:109` | 返回 `s_font` 是否非空 |
| `static const uint8_t *find_glyph(uint16_t cp, uint32_t *off, uint32_t *adv)` | `boot_font.c:114` | 在索引区线性扫描码位，命中则返回数据指针并给出数据偏移与步进；未命中返回空 |
| `static uint32_t utf8_next(const uint8_t **pp)` | `boot_font.c:133` | 解 1~3 字节 UTF-8 码位并前移指针（不支持 4 字节） |
| `uint16_t Boot_Font_TextWidth(const char *text)` | `boot_font.c:165` | 逐字累加步进；字库未就绪返回 0 |
| `void Boot_Font_DrawText(uint16_t x, uint16_t y, const char *text, uint16_t fg, uint16_t bg)` | `boot_font.c:198` | 逐字：解码位 → 找字模 → 把点阵展开进 `s_pix`（1 用 `fg`、0 用 `bg`）→ `Boot_Lcd_Blit` → `cursor` 前进 `advance` |

字库文件布局（小端）：偏移 0 起 4 字节 magic `BFNT`、1 字节版本、1 字节字高、2 字节标志、4 字节字模数 `count`、4 字节索引区偏移（= 16），随后 `count` 条 8 字节索引（2 字节码位 + 1 字节宽 + 1 字节步进 + 4 字节数据偏移）。

## 四、依赖关系

- 依赖：FATFS（经 [boot_fs](boot_fs.md) 读文件）、[boot_lcd](boot_lcd.md) 的 `Boot_Lcd_Blit`、链接时嵌入的 `boot_font.bin` 目标文件
- 被依赖：[boot_ui](boot_ui.md)（所有文字）、[boot_main](boot_main.md)（初始化顺序）、[boot_storage](boot_storage.md)（保证字库文件存在且大小正确）

## 五、约束与陷阱

- **外部字库失败必须能回落到内嵌字库**（`boot_font.c:93-107`）：这是 bootloader 唯一的"自愈"能力——Flash 被格式化、文件系统损坏、字库文件被覆盖时，界面依然能显示汉字。改这段逻辑时不能删掉内嵌分支，也不能因为外部优先就跳过内嵌兜底。
- **静态缓冲 `s_buf` 只有 16KB**：字库文件超过 16KB 会读失败并静默回落内嵌。当前字库约 10KB，但**文案里新增生僻字会让生成脚本产出的 boot.bin 变大**，逼近上限时需要同步抬高 `FONT_BUF_MAX`（会吃掉 48KB 上限里本已紧张的 RAM）。
- **字库字符集由脚本扫描 .c 文件生成**：改动 [boot_ui](boot_ui.md) 里任何中文文案后，**必须重跑字库生成脚本并重新构建**，否则新字符显示为空白。这条最容易忘。
- **不支持 4 字节 UTF-8**（emoji 与部分扩展汉字）：`utf8_next` 只处理 1~3 字节，4 字节首字节会被当成非法字符丢弃。bootloader 界面里不要用这类字符。
- **每个字符单独一次 `Boot_Lcd_Blit`**：一行 20 个字就是 20 次窗口重设加逐点写，比整行合并贴图慢；好在 bootloader 界面刷新频率极低，代价可以接受。
- **字库未就绪时所有绘制静默返回**：界面显示为空白，看起来像"屏坏了"。排查顺序：先看 `Boot_Font_Ready()` 返回值，再看 `0:/font/bootloader/boot.bin` 是否被 [boot_storage](boot_storage.md) 写过（长度必须等于内嵌字库的 `BLOB_SIZE`）。
- **`s_pix` 是 32×32×2 = 2KB 静态 RAM**，与 16KB 的 `s_buf` 合计占去 bootloader 静态 RAM 的一大块，直接体现在实测的 `bss 39388` 上；调大缓冲前先看 [_OVERVIEW](_OVERVIEW.md) 的内存说明。

## 六、待确认

- `FONT_PATH_ALT`（`0:/font/boot.bin`）是早期版本的遗留路径；现役设备是否还有只认旧路径的、能否删除，需与 [boot_storage](boot_storage.md) 的目录创建逻辑一并确认。
- 内嵌字库实际字节数与 `FONT_BUF_MAX` 之间的余量没有实测记录，需看构建产物里 boot.bin 的真实大小。
- 字库 flags 字段目前未被使用，脚本里也没有说明它是否预留了抗锯齿等扩展语义。
