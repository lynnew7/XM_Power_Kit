# boot_param_default（Inc/boot_param_default.h）

> 目录型文档 | 代码行数：38 | 最后核对：`bd51f29`

## 一、总作用

它是 `0:/uparam.bin` 的**出厂默认内容**的二进制镜像：62 个参数 × 4 字节 = 248 字节，编译进 bootloader 的 `.rodata`。
新机第一次上电（或参数文件被删）时，[boot_storage](boot_storage.md) 的 `Boot_Storage_Provision()` 把它整块写成 `0:/uparam.bin`，用户不需要等主程序去建参数文件。
[boot_storage](boot_storage.md) 的 `Boot_Storage_Param16()` 也把它当"读不到时的兜底值"。
文件由 `Bootloader/tools/gen_param_default.py` 从 `UserCode/Manager/UserDefineManage.c` 自动生成，**不要手改**。

## 二、对外接口 / 目录

| 符号 | 值 | 行号 | 说明 |
|---|---|---|---|
| `BOOT_PARAM_COUNT` | `62U` | `16` | 参数个数，必须等于 `UserParamType_e` 中 `Param_Number` 的值 |
| `BOOT_PARAM_BYTES` | `248U` | `17` | `62 × 4`，必须等于 `PARAM_TOTAL_BYTES`（`UserDefineManage.h:95`） |
| `boot_param_default[]` | `static const uint8_t[248]` | `19-36` | 小端字节流；**2 字节类型只占该槽的低 2 字节，高 2 字节恒 0** |

### 存放规则（来自 `gen_param_default.py` 与 `UserParam_ResetToDefault_NoLock`）

```
槽 i 的字节偏移 = i * 4
  length == 2 (int16_t/uint16_t) → struct.pack("<h"/"<H", 值) 后补 0x00 0x00
  length == 4 (float)            → struct.pack("<f", 值)
```
共 15 个 2 字节槽（int16_t/uint16_t）+ 47 个 4 字节槽（float）。

### 与 `UserDefineManage` 的逐字段比对结果（用脚本从源码重算，非人工目测）

| 检查项 | 结果 |
|---|---|
| 槽数 vs 枚举 `Param_Number` | **62 = 62**，一致 |
| 槽顺序 vs `param_desc_table[]`（`UserDefineManage.c:105-175`） | **完全一致**（62/62 全等） |
| 槽顺序 vs `UserParamType_t` 结构体字段顺序（`UserDefineManage.h:98-175`） | **完全一致**（逐项同名，仅 `DPS_Current_original` 与结构体的 `DPS_Current_Original` 大小写不同） |
| 字段大小 | 2 字节 15 个，结构体里对应字段也全是 `int16_t/uint16_t`；4 字节 47 个，结构体里全是 `float`。**不存在"结构体 float、表里 2 字节"的不一致** |
| 2 字节槽高 2 字节 | 15 个槽的高 2 字节全为 `0x00`，**违反 0 处** |
| 数值 vs `UserParamDefault`（`UserDefineManage.c:16-89`） | **62/62 数值全等**（相对误差 `1e-6` 内），含 `DPS_Voltage_DAC_Coefficient=-102.09`、`DPS_Voltage_DAC_Constant=4072.2`、`Screen_Brightness=100`、`Fan_FullTemperature=60` |

**结论：与 `UserDefineManage` 完全对齐，不存在字段顺序或大小不一致。**

### bootloader 实际用到的下标

| 下标 | 参数 | 使用处 |
|---|---|---|
| 49 | `Screen_Brightness` | **镜像里有，但 bootloader 当前不读它** |
| 51 | `Screen_ShowFlip` | `boot_main.c:282`，0=开反色 |
| 57 | `Screen_Rotate180` | `boot_main.c:287` |
| 59 | `Screen_FlipHorizontal` | `boot_main.c:288` |

## 三、函数表

目录型文档，无函数定义。

## 四、依赖关系

- 依赖：`<stdint.h>`
- 被依赖：[boot_storage](boot_storage.md)（整块写文件、取读不到时的兜底值）
- 数据源：`UserCode/Manager/UserDefineManage.c`（`UserParamDefault`、`param_desc_table[]`）、`UserCode/Manager/UserDefineManage.h`（`UserParamType_e`）

## 五、约束与陷阱

- **`Param_Number` / `UserParamDefault` / `param_desc_table[]` 任一变化都必须重跑脚本**：`python Bootloader/tools/gen_param_default.py`（见 `boot_param_default.h:8`）。脚本**只读 `UserDefineManage.c`，不读头文件**——只改 `.h` 里的枚举顺序而没同步 `param_desc_table`，脚本不会报错。
- **枚举顺序 = 文件布局**：`UserParamType_e`（`UserDefineManage.h:9-92`）是所有下标（含 `BOOT_PARAM_SCREEN_FLIP=51`）的唯一来源。**在枚举中间插入新参数会让 51/57/59 全部错位**，bootloader 会把错的参数当"显示翻转"用，应用侧也会读错校准值。
- **2 字节类型高 2 字节必须是 0**：`Boot_Storage_Param16` 只读低 2 字节（`boot_storage.c:105`），应用侧 `UserParam_LoadAllValues_NoLock` 也只 `memcpy(..., 2)`（`UserDefineManage.c:265-267`）。把 2 字节槽写成 4 字节，应用就会把 float 的低 2 字节当整数读入。
- **`uparam.bin` 一旦存在就绝不覆盖**（`boot_storage.c:69-75`）：只在 `f_stat` 失败（文件不存在）时才创建，用于保护用户校准值。恢复默认值只能走上位机"恢复出厂"或删文件后重启。
- **`BOOT_PARAM_BYTES` 写死 248**：必须与 `PARAM_TOTAL_BYTES = Param_Number*4` 同步。参数增减后旧 `uparam.bin` 仍是 248 字节时，应用侧 `UserParam_LoadAllValues_NoLock` 会按"文件比现在短"少读并回写补齐（`UserDefineManage.c:243-248`）。

## 六、待确认

- `gen_param_default.py:8-10` 的文档字符串写"224 字节"，实际生成 248 字节。输出的宏用的是 `len(data)`，**结果正确，只是脚本注释过期**。
- 脚本用正则解析 C 源码（`gen_param_default.py:38-62`），不支持 `UserParamDefault` 里出现表达式（如 `3.3f/2`）或带后缀整型（`40U` 会 `int()` 失败）。当前全是字面量，尚无问题。
- `DPS_Fan_Start` 在枚举里注释写 (float)（`UserDefineManage.h:30`），但在 `param_desc_table` 里长度是 2、结构体里是 `uint16_t`（`UserDefineManage.h:117`）。**以表与结构体为准（2 字节）**，枚举注释过期，本镜像按 2 字节打包，与表一致。
