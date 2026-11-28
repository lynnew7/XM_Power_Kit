# SwitchManager（SwitchManager.c / SwitchManager.h）

> 组件文档 | 代码行数：184 / 82 | 最后核对：`bd51f29`

## 一、总作用

它是整机的"开关与模拟量执行层"：几乎所有继电器、模拟开关、耦合/衰减/放大切换都收敛成这里的宏与函数，各 APP 只调用语义接口（`DpsDc_ON()`、`OSC_Magnify_Ctrl(Magnify_8)`、`DMM_Switch_Mode(Dmm_Mode_Resistance)`），不直接写 `GPIOx->ODR`。

同时它也是两路 PWM 的唯一出口：TIM1 CH2 = 屏幕背光（带 1 ms 渐变服务）、CH3 = 风扇。文件头注释直白说明"大部分都是使用宏定义，少数使用函数"。

## 二、对外接口

### 2.1 宏（`SwitchManager.h`）

| 宏 | 位置 | 引脚/外设 | 说明 |
|---|---|---|---|
| `SysLed_ON()` / `SysLed_OFF()` | `.h:7` / `.h:8` | PC0 | 系统指示灯；也用于栈溢出钩子 |
| `DpsGnd_ON()` / `DpsGnd_OFF()` | `.h:11` / `.h:12` | PC10 | 数控电源输出**地**接通/断开（ON = 高） |
| `DpsDc_ON()` / `DpsDc_OFF()` | `.h:14` / `.h:15` | PC11 | 数控电源输出**正极**（**ON = 低电平**，反相） |
| `DpsRelease_ON()` / `DpsRelease_OFF()` | `.h:17` / `.h:18` | PD3 | 泄放电阻（ON = 高） |
| `DpsPower_ON()` / `DpsPower_OFF()` | `.h:20` / `.h:21` | PD2 | 输出总开关 |
| `AdcTim_ON()` / `AdcTim_OFF()` | `.h:23` / `.h:24` | TIM8 | ADC 采样时基启停 |

### 2.2 函数

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `PWM_SetBrightness(uint8_t percent)` | 函数 | `SwitchManager.c:30` / `.h:29` | 只记目标亮度，实际由渐变服务输出 |
| `PWM_BrightnessService(void)` | 函数 | `SwitchManager.c:37` / `.h:30` | 1 ms 节拍调用，逐步逼近目标 |
| `PWM_SetFanDuty(uint8_t percent)` | 函数 | `SwitchManager.c:54` / `.h:31` | 立即写 TIM1 CH3 比较值 |
| `OSC_Couple_Ctrl(CoupleTypeDef)` | 函数 | `SwitchManager.c:60` / `.h:57` | 示波器耦合 |
| `OSC_Attenuation_Ctrl(AttenuationTypeDef)` | 函数 | `SwitchManager.c:68` / `.h:56` | 示波器 1/5 倍衰减 |
| `OSC_Magnify_Ctrl(MagnifyTypeDef)` | 函数 | `SwitchManager.c:76` / `.h:55` | 程控放大器 ×1~×128 |
| `DMM_Switch_Mode(DmmModeTypeDef)` | 函数 | `SwitchManager.c:122` / `.h:67` | 万用表档位整组切换 |
| `DMM_Res_Range_Ctrl(DMM_Res_RangeTypeDef)` | 函数 | `SwitchManager.c:175` / `.h:77` | 只切电阻基准（自动量程） |
| `CoupleTypeDef` / `AttenuationTypeDef` / `MagnifyTypeDef` / `DmmModeTypeDef` / `DMM_Res_RangeTypeDef` | 枚举 | `.h:34` / `:39` / `:44` / `:60` / `:71` | 各控制函数的参数类型 |

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static void PWM_SetDuty(uint32_t channel, uint8_t percent)` | `SwitchManager.c:12` | percent>100 截断；读 `__HAL_TIM_GET_AUTORELOAD(&htim1)` 后写 `(arr+1)*percent/100` 到 CCR |
| `PWM_SetBrightness(uint8_t percent)` | `SwitchManager.c:30` | 截断到 100，只更新 `s_bl_target` |
| `PWM_BrightnessService(void)` | `SwitchManager.c:37` | 当前==目标则清分频计数返回；否则每 `BL_FADE_STEP_MS = 2` 次调用走 1%，写 TIM1 CH2 |
| `PWM_SetFanDuty(uint8_t percent)` | `SwitchManager.c:54` | `PWM_SetDuty(TIM_CHANNEL_3, percent)` |
| `OSC_Couple_Ctrl(CoupleTypeDef)` | `SwitchManager.c:60` | DC → PC2 清零；AC → PC2 置位 |
| `OSC_Attenuation_Ctrl(AttenuationTypeDef)` | `SwitchManager.c:68` | ×1 → PC1 置位；×5 → PC1 清零 |
| `OSC_Magnify_Ctrl(MagnifyTypeDef)` | `SwitchManager.c:76` | 先把 PC13/14/15 三位清零，再按 3 bit 编码置位；`default` 回退 ×1 |
| `DMM_Switch_Mode(DmmModeTypeDef)` | `SwitchManager.c:122` | 9 个引脚先统一回到 OffState（`osDelay(20)`），再按档位置位目标引脚（`osDelay(20)`） |
| `DMM_Res_Range_Ctrl(DMM_Res_RangeTypeDef)` | `SwitchManager.c:175` | PE1、PE2 全关 → 按 range 拉低其一 → `osDelay(20)` |

### 3.1 示波器放大器三位编码（`OSC_Magnify_Ctrl`）

| 枚举 | PC15 PC14 PC13 | 倍率 |
|---|---|---|
| `Magnify_1` | 0 0 1 | ×1 |
| `Magnify_2` | 1 1 0 | ×2 |
| `Magnify_4` | 1 1 1 | ×4 |
| `Magnify_8` | 1 0 1 | ×8 |
| `Magnify_16` | 0 1 1 | ×16 |
| `Magnify_32` | 0 0 0 | ×32 |
| `Magnify_64` | 0 0 1（仅 PC15） | ×64 |
| `Magnify_128` | 0 1 0（仅 PC14） | ×128 |

> 编码不是二进制权值，是模拟开关芯片的直连真值表，**只能照抄不能推算**。

### 3.2 万用表引脚表（`DMM_Switch_Mode`，`SwitchManager.c:123`–`133`）

| 引脚 | 功能 | OffState |
|---|---|---|
| PA15 | 电流档开关 | 低 |
| PC7 | 模拟地 | 低 |
| PC10 | 数控电源地 | 低 |
| PC11 | 数控电源正 | **高**（反相） |
| PC12 | 电压档开关 | 低 |
| PD3 | 泄放电阻 | 低 |
| PE0 | 电阻档开关 | 低 |
| PE1 | 200Ω 基准 | **高**（反相：低有效） |
| PE2 | 2KΩ 基准 | **高**（反相：低有效） |

| 模式 | 置位引脚 |
|---|---|
| `Dmm_Mode_Voltage` | PD3（泄放）+ PC12（电压档） |
| `Dmm_Mode_Resistance` | PD3 + PE0 + PC7 + PE1↓（200Ω） |
| `Dmm_Mode_Current` | PA15 |
| `Dmm_Mode_Diode` | PD3 + PC7 + PE0 + PE2↓（2KΩ） |

## 四、依赖关系

- 依赖：`tim`（TIM1 的 ARR 与 CCR、`htim8`）、`gpio`（全部直接写 `GPIOx->ODR`，绕过 HAL 写函数以省时间）、`cmsis_os2`（`osDelay`）。
- 被依赖：[InitTask](../Task/InitTask.md)（`PWM_SetFanDuty`、`PWM_SetBrightness`、`DpsRelease_ON`）、[SensorTask](../Task/SensorTask.md)（`PWM_SetFanDuty`、`PWM_SetBrightness`）、`DpsCoreTask`（`DpsPower_*` 等）、`DsoCoreTask`（三个 `OSC_*`）、`DmmCoreTask`（`DMM_Switch_Mode`、`DMM_Res_Range_Ctrl`）、`Core/Src/main.c:210`（在 TIM6 回调里调 `PWM_BrightnessService`）。

## 五、约束与陷阱

- **占空比必须按实际 ARR 换算，禁止硬编码 4999**（`SwitchManager.h:27`–`28`）：`PWM_SetDuty` 用 `(arr+1)*percent/100`，percent=100 时 CCR = arr+1，输出真正的恒高。若有人把 TIM1 的 ARR 当成固定值，背光/风扇的百分比会整体偏移。
- **TIM1 CH2/CH3 必须已 `HAL_TIM_PWM_Start`** 才有输出（由 InitTask 打开）。只写 CCR 不启动 = 无输出，且没有任何报错。
- `PWM_SetBrightness` 是异步的：调用后只是设目标，**实际亮度在之后最多约 200 ms 内渐变到位**（100 步 × 2 ms，`SwitchManager.c:24`）。任何"调完立刻截图/读背光"的逻辑都要留时间。
- `PWM_BrightnessService` **必须在 1 ms 时基里调用**（当前是 `main.c:210` 的 TIM6 回调），它在**中断上下文**执行：只能改静态变量和写 CCR，**不能**调用 RTOS 阻塞 API。
- `DMM_Switch_Mode` 内部有**两段 `osDelay(20)`**（`SwitchManager.c:139`、`166`），**不能在中断里调用，也不能在持锁区间调用**，且整个切换约 40 ms + HAL 写 GPIO 时间。DSO/DMM 的采样任务在切换期间必须停采。
- `DMM_Switch_Mode` 的"先全部回 OffState 再开目标档"是**防直通**的关键：任何新增档位都必须在那个 9 元素表里登记 OffState，否则切换瞬间可能同时接通两路。
- `DMM_Res_Range_Ctrl` 先关两档再开目标档（`SwitchManager.c:172`–`177`），是为了避免 200Ω 与 2KΩ 基准并联；换档后 20 ms 内 ADC 读数无效。
- **`OSC_Magnify_Ctrl` 必须先清三位**（`SwitchManager.c:78`）：注释写明"避免状态残留"。给它加新倍率时，只能在清零之后再或上目标位。
- `DpsDc_ON()` 是**低电平有效**（`.h:14`），`DpsGnd_ON()` 是高有效（`.h:11`）。`DMM_Switch_Mode` 里"数控电源正"的 OffState 被设成 `GPIO_PIN_SET`——反相器硬件导致同一个电平在宏和模式表里语义不同。
- `DpsRelease_ON()` 在 InitTask 里被无条件调用一次（`InitTask.c:226`），保证上电时输出电容有泄放路径。
- 宏直接操作 `GPIOx->ODR` 的读-改-写不是原子的：同一个端口的两个宏若在不同任务里并发（例如 PD2 `DpsPower` 与 PD3 `DpsRelease`），存在丢更新的理论风险。目前这两条都由 DPS 任务独占，暂无问题。

## 六、待确认

- `SwitchManager.h:55`–`57` 的三个函数注释**全部错位**：`OSC_Magnify_Ctrl` 写"配置耦合方式"、`OSC_Attenuation_Ctrl` 写"配置衰减倍率"（正确）、`OSC_Couple_Ctrl` 写"配置放大倍率"。以函数名为准。
- `Magnify_64` 的编码 `PC15 置位`（`SwitchManager.c:100`–`101` 注释 "001"）与 `Magnify_1` 的注释（"100"，实际只置 PC13）对三位的书写顺序不一致，三位的位序到底是 PC15..PC13 还是 PC13..PC15 需要对照原理图确认。
- `DMM_Switch_Mode` 没有 `default` 分支；传入非法枚举时只做"全关"，不报警。
