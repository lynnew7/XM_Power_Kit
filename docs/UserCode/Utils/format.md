# format（Utils/format.c / format.h）

> 组件文档（含目录职责） | 代码行数：355 / 77 | 最后核对：`bd51f29`

## 一、总作用

它是全工程的**浮点定点格式化库**，也是「禁止使用 `printf` 的 `%f`」这条硬约束的唯一替代品。

背景（`format.h:5`–`7`）：newlib-nano 的 `%f` 会把 `_printf_float`/`_dtoa_r` 整套浮点打印代码链进镜像（约 **4 KB FLASH** + 一整套 double 运算），而本工程的浮点显示只需要"几位整数 + 几位小数"。因此全部用整数运算实现，`CMakeLists.txt:119`–`121` 也同步去掉了 `-u _printf_float`。

本组件同时承担目录职责：它是全工程所有"数值 → 字符串"的唯一入口，新增显示格式化应先往这里加函数，而不是在页面代码里手写 `sprintf`。

## 二、对外接口（目录）

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `FMT_SIGN` | 宏 `0x01u` | `format.h:27` | 正数也输出 `+`（对应 `"%+.2f"`） |
| `FMT_ZERO_PAD` | 宏 `0x02u` | `format.h:28` | 不足 `min_width` 时用 `'0'` 左填充 |
| `append_padded_uint` | 函数 | `format.h:33` / `format.c:13` | 无符号整数补 0 追加到 `*p`（不写结束符、指针前移） |
| `fmt_u32_padded` | 函数 | `format.h:36` / `format.c:31` | 补 0 到 `width` 位写入 `buf`（带长度保护） |
| `fmt_fixed` | 函数 | `format.h:42` / `format.c:123` | 通用定点格式化，`%f` 的直接替代 |
| `fmt_fixed_unit` | 函数 | `format.h:46` / `format.c:136` | 定点 + 单位后缀（`"12.3KHz"`） |
| `fmt_fixed_ex` | 函数 | `format.h:52` / `format.c:162` | 定点 + 额外提取末位数字（万用表"末位放大显示"） |
| `fmt_fixed_digits` | 函数 | `format.h:59` / `format.c:201` | 按总有效位数 `target_digits` 自动分配小数位（DPS 显示） |
| `fmt_fixed_00_00` | 函数 | `format.h:62` / `format.c:273` | 固定 `XX.XX`，范围 0.01 ~ `max_value` |
| `fmt_energy_wh` | 函数 | `format.h:65` / `format.c:293` | `XXXX.XXX Wh`，内部用 `double` |
| `fmt_hms` | 函数 | `format.h:68` / `format.c:316` | 秒 → `"HHH:MM:SS"`，上限 999:59:59 |
| `fmt_percent_u8` | 函数 | `format.h:71` / `format.c:343` | 0~100 → `"XXX%"` |

## 三、函数表

| 函数 | 位置 | 作用 | 返回 |
|---|---|---|---|
| `void append_padded_uint(char **p, uint32_t val, uint8_t width)` | `format.c:13` | 个位取模写进 `char tmp[10]`，补 `'0'` 到 `width`，再反序写出；**不写结束符**，调用者负责 | — |
| `char *fmt_u32_padded(char *buf, size_t buf_size, uint32_t value, uint8_t width)` | `format.c:31` | `width` 截到 10，格式化后按 `buf_size` 截断拷贝 | `buf` |
| `static char *copy_out(char *buf, size_t buf_size, const char *tmp)` | `format.c:55` | 安全拷贝（超长截断补 `'\0'`） | `buf` |
| `static char *fixed_to_chars(char *out, float value, uint8_t decimals, uint8_t min_width, uint8_t flags, uint32_t *frac_out)` | `format.c:68` | 核心：`scaled = |v|*10^dec + 0.5`，拆整数/小数；处理符号、零填充、点数；可选回传 `frac_part` | 写入末位置 |
| `char *fmt_fixed(char *buf, size_t buf_size, float value, uint8_t decimals, uint8_t min_width, uint8_t flags)` | `format.c:123` | `fixed_to_chars` + 截断拷贝 | `buf` |
| `char *fmt_fixed_unit(..., const char *unit)` | `format.c:136` | 数字后追加单位串（受 `sizeof(tmp)-1` 限长） | `buf` |
| `char *fmt_fixed_ex(..., char *extra, uint8_t nextra)` | `format.c:162` | 用 `double` 精确重算 `decimals+1 … decimals+nextra` 位写入 `extra`（`nextra` 截到 3） | `buf` |
| `int fmt_fixed_digits(float value, uint8_t target_digits, char *buf)` | `format.c:201` | `target_digits` 截到 2~5；上限表 `{0,0,99.9,999,9999,99999}`；按量级定小数位，进位时减一位 | 写入长度 |
| `int fmt_fixed_00_00(float value, float max_value, char *buf)` | `format.c:273` | 下限 0.01、上限 `max_value`，输出 `II.FF` | 恒 5 |
| `int fmt_energy_wh(double value, char *buf)` | `format.c:293` | 取绝对值、上限 9999.999，输出 `IIII.FFFWh` | 恒 9 |
| `int fmt_hms(uint32_t seconds, char *buf)` | `format.c:316` | 拆分 h/m/s，h>999 时饱和 | 恒 8（`buf==NULL` 返回 -1） |
| `int fmt_percent_u8(uint8_t value, char *buf)` | `format.c:343` | 3 位补 0 + `'%'` | 恒 4（`buf==NULL` 返回 -1） |

## 四、依赖关系

- 依赖：`math.h`（`fabs`）、`string.h`（`strlen`/`memcpy`）、`stdint.h`/`stddef.h`。**不依赖任何 RTOS 或硬件**，纯函数、可重入（无静态可变状态，只有 `static const uint32_t s_pow10[7]`）。
- 被依赖：所有 GUI 页面与 APP 的数值显示（DPS/DSO/DMM/AWG/校准/串口协议）。

## 五、约束与陷阱

- **全工程禁止 `printf` 系函数的 `%f`**：一旦有 `%f`，链接器会拉入 `_printf_float`（`CMakeLists.txt:119`–`121` 的注释），4 KB Flash 预算立刻爆掉。新增显示代码一律用本组件。
- `decimals` 上限是 **6**（`format.c:71`–`73` 截断），因为 `s_pow10` 只有 0..6 共 7 项（`format.c:11`）。超过 6 不会报错，只会被静默截到 6。
- **输出缓冲区容量必须由调用者保证**：`fixed_to_chars` 写到调用者的 `char tmp[24]`（`format.c:126`、`166`）而**不做边界检查**。可打印的最大长度约为 1(符号)+10(整数)+1(点)+6(小数)=18，仍在 24 内；但 `fmt_fixed_unit` 用的 `tmp[40]` 里追加单位串那段**有**长度检查（`format.c:148`）。给 `fmt_fixed_ex` 的 `extra` 至少 `nextra+1` 字节。
- `fmt_fixed_digits` / `fmt_fixed_00_00` / `fmt_energy_wh` / `fmt_hms` / `fmt_percent_u8` **不接收 buf_size**（签名里没有长度参数，`format.h:59`–`71`），缓冲区必须按注释里的固定长度给足（`fmt_hms` 要 9 字节、`fmt_energy_wh` 要 10 字节、`fmt_fixed_00_00` 要 6 字节）。这是最容易踩越界的地方。
- `fmt_fixed_digits` 的返回长度可能因为"进位减一位"而比预期短 1（`format.c:245`–`248`），不要用它反推列宽做右对齐。
- `fmt_fixed_ex` 的 `extra` 只取小数部分之后的位，**不含进位修正**：与 `fmt_fixed` 主串在四舍五入边界上可能不一致（它用 `double` + `1e-9*mul` 容差单独推算，见 `format.c:185`–`196`）。万用表末位与主显示同时到 9 时要注意观感。
- `fmt_fixed` 系列的 `min_width` 语义与 `printf` 的 `%0N.Mf` 一致（含符号位，`format.c:98`–`106`），便于从旧的 `sprintf` 迁移；但**没有右对齐空格填充**，只有 `FMT_ZERO_PAD` 的 `'0'`。
- `fmt_u32_padded` 的 `width` 最大 10（`format.c:39`–`41`），更大的值会被截断。
- 全部函数是普通 C 函数，可以在中断上下文调用（无阻塞、无 RTOS API），但注意它们会消耗栈（`tmp[24]`/`tmp[40]`），在 `ISR` 里用要注意主栈余量。
- 浮点转整数用的是"加法 + 截断"的朴素四舍五入（`format.c:78`），**对负数先取绝对值再补 `'-'`**，与 `printf` 的"向零取整"在 x.5 边界上表现不同。
- `fmt_energy_wh` 与 `fmt_fixed_ex` 内部使用 `double`，在有 FPU 的 M4（`fpv4-sp-d16`）上会走软件双精度，比其他函数慢；只用于低频显示。

## 六、待确认

- `fmt_fixed_ex` 里 `(void) frac_part;`（`format.c:184`）说明 `frac_part` 是为兼容旧实现保留的占位，实际末位走 `double` 重算；若确认无其它用途可简化。
- `format.h:64` 注释说 `fmt_energy_wh` "内部使用 double 保证长时间累积精度"，但累积精度其实取决于调用者累计的 `double` 值，本函数只负责显示。
- `append_padded_uint` 的 `char tmp[10]` 最多容纳 10 位，`uint32_t` 最大值正好 10 位，边界安全但无余量。
