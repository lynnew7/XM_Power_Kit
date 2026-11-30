# XM_POWER KIT 数控电源（DPS）原理图与固件审查

- 审查日期：2026-11-30
- 审查对象：`数控电源.schdoc`（V7.5.05）及 DPS 相关固件
- 审查方式：原理图 ASCII 网表解析 + 源码静态审查
- 审查边界：**未编译、未上电、未实测**。环境没有 `arm-none-eabi-gcc`，也没有 `build/Release`。文中“会/可能导致”的判断均来自代码路径与电路参数计算，量产前必须按第五节的测试用例复核。

---

## 0. 结论速览

这套 DPS 的主功率级（LM5176 四开关 Buck-Boost）、采样链和 DAC 调基准的思路是成立的，固件也已经做了不少保护与校准细节。但当前版本仍有几类**会在真实硬件上造成高压、倒灌或保护失效**的问题，建议优先处理下列问题再谈优化：

1. **关机 80 ms 后就直接断开输出开关，端子残压可达约 27 V**；下次开输出时，这个残压会被直接并到已经稳压的 VOUT 上，形成不可控倒灌/浪涌。
2. **上电前写 DAC 不检查 I2C 返回值**；I2C 失败时 MCP4725 可能保持上一次的 36 V 码，输出会在错误电压上电。
3. **输出开启时改目标值会重置全部保护计时并直接返回“无故障”**；连续转编码器可以让 OCP/SCP 永远达不到判定时间。
4. **下调目标电压后的“回落态”把 OVP 限值抬到接近原电压**；轻载/空载时输出电容只能靠 99 kΩ 分压慢放，可能几十秒内 UI 显示 5 V、端子仍是 20~30 V。
5. **DPS 校准入口/退出没有完整清理 ADC、DMA、TIM8、PIDTask 和故障锁存**；早退再进可能重复初始化，校准输出段又完全关闭了 OVP/OCP/SCP。
6. **500 Ω 泄放电阻是两只 1 kΩ 0603 并联**，36 V 时总耗散 2.6 W（每只 1.3 W），且正常关机后一直保持 ON。
7. **`Suspend_DpsCoreTask` 没有清 `IsPowerOn`，且先 DeInit ADC 再挂 PIDTask**；PIDTask 可能在 ADC 反初始化后继续写 DAC。
8. **`Resume_DpsCoreTask` 没有清 `PowerMode` 和四个 ADC 静态滤波值**；重进 DPS 可能显示 CC、显示上次的高电压/功率，首拍 PID 也会用到旧读数。

---

## 1. 原理图审查

### 1.1 主功率链路

| 环节 | 器件/参数 | 结论 |
|---|---|---|
| 输入汇合 | USB_IN / DC_IN 经 U18/U19（AGM6014A）+ U21/U22（MX5050T）理想二极管 | 输入 ORing 方案合理；需确认两路同时插入时的均流/反灌 |
| 输入采样 | INA226 U20 + R52 5 mΩ，VIN+/VIN- 经 R54/R53 10 Ω、C65 100 nF | 5 mΩ 在 10 A 下 0.5 W，需确认封装功率与 Kelvin 走线 |
| 主控制器 | LM5176PWPR U14，四开关 Buck-Boost | 5~32 V 输入、1~36 V/10 A 输出，拓扑与功率级匹配 |
| 功率管 | U10/U11 上管、U12/U13 下管，AGM6014A（60 V/80 A，6.5 mΩ@4.5 V） | 60 V 耐压对 36 V 输出有约 1.6× 余量，母线尖峰需实测 |
| 电感 | L1 6.8 µH | 需按实际开关频率与 10 A 饱和电流复核 |
| 下管电流采样 | R37/R38 10 mΩ 并联，R36/R39 100 Ω + C38 47 pF 到 CS/CSG | 采样网络合理；CS 滤波拐点约 17 MHz，主要靠 Layout |
| 输出电容 | 47 µF×2 + 1 µF×2 + 10 µF×5 + 100 µF×4，合计约 **546 µF** | 储能较大，关机泄放时间必须按这个值算 |
| 输出电流采样 | R55 5 mΩ（2512/2 W）+ TP181 U23（增益 50，0.25 V/A） | 10 A→2.5 V，ADC 3.3 V 量程够；R55 10 A 下 0.5 W，2 W 封装有 4× 余量 |
| 输出电压采样 | R56 91 kΩ / R59 8.2 kΩ，LMV321 U25 跟随，R60 1 kΩ + C69 10 µF，R61 10 Ω + C70 2.2 nF | 分压比 36 V→2.976 V，ADC 余量偏小但可用；1 kΩ+10 µF 形成约 **15.9 Hz** 低通 |
| DAC 调基准 | MCP4725 U17，R48 120 kΩ、R46 3.3 kΩ、R47 10 kΩ 到 FB | 与固件负相关系数一致，见 1.2 |
| 输出开关 | U16 MX5050T + U15 AGM6014A（N 沟道） | U15 体二极管方向为 S→D，正常可阻断端子向 VOUT 反灌；仍建议实测 |
| 泄放 | Q4 XR2318 + R62/R63 1 kΩ 并联（500 Ω），由 PD3 控制 | **功率严重不足**，见 H1 |
| 控制映射 | PD2→P_EN、PC11→SWITCH_DC（低有效）、PD3→SW_RELEASE、PC10→SWITCH_GND_DC | PC10 不在 DPS 页，实际在万用表页做地回路切换 |

### 1.2 DAC/输出电压关系

按 LM5176 的 FB 节点（Vref=0.8 V）计算：

```
Vout = Vref * (1 + R48/R46) + (Vref - Vdac) * R48/R47
     = 0.8 * (1 + 120/3.3) + (0.8 - Vdac) * 12
     ≈ 39.49 - 12 * Vdac
```

- DAC=0 → 约 **39.5 V**
- DAC=4095 → 约 **-0.2 V**
- 36 V 对应 DAC≈397；1 V 对应 DAC≈3970

固件标定 `Vout = (DAC - 4072.2) / (-102.09)` 与这个传递关系一致。也就是说：

- 固件把目标限到 36 V 是必要的；
- 但 **DAC 只要回到 0（I2C 失败、复位、外部干扰），硬件就会试图输出约 39.5 V**，而 OVP 上限是 `36 + max(0.4, 2.88) = 38.88 V`，只能靠 30 ms 后的 OVP 兜底。这进一步说明“上电前必须确认 DAC 写成功”。

### 1.3 硬件问题

#### H1（高）泄放电阻功率与位置都不对

- R62/R63 为两只 1 kΩ **0603** 并联，等效 500 Ω。
- 36 V 时：`P = 36² / 500 = 2.59 W`，每只 1.30 W；0603 额定通常 0.1 W，即使按脉冲能力也远远不够。
- 泄放点在 `VOUT`（R55 之前），不是输出端子 `RED_PEN`。U15 关断后，端子/负载电容上的电荷**没有泄放路径**。
- `Dps_TurnOutputOff` 只等 80 ms 就断开 DC/GND，按 546 µF、500 Ω 计算：
  - τ = 500 × 546 µF ≈ 0.273 s
  - 80 ms 后电压 = 36 × e^(-0.08/0.273) ≈ **26.9 V**
  - 要到 5 V 以下需要 `0.273 × ln(36/5) ≈ 0.54 s`
- 也就是说，正常关机后端子上可能仍有约 27 V；下次开输出时 U15 一闭合，这个残压直接并到 VOUT，产生很大的倒灌/浪涌电流。

**建议**：

1. 泄放电阻改用 2512/2 W 或更大功率，或改成脉冲式泄放并加温度/时间限制。
2. 在 U15 之后（端子侧）增加泄放路径，或关机时保持 U15 导通直到 `Voltage < 5 V`。
3. 固件不要固定 80 ms；用电压判据 + 超时（例如 1 s）再断开 DC/GND。
4. 上电前先检测端子残压，超过阈值禁止闭合，并提示用户。

#### H2（高）反馈低通 15.9 Hz 与 1 ms 控制周期不匹配

- 电压：R60 1 kΩ + C69 10 µF → `f = 1/(2π×1k×10µ) ≈ 15.9 Hz`
- 电流：R57 1 kΩ + C66 10 µF → 同样约 15.9 Hz
- ADC 1 ms 一帧，PID 1 ms 一次；CC 环由 MCU 闭环，反馈相位滞后把 CC 带宽压到几 Hz。
- CV 环由 LM5176 内部模拟环快速稳压，MCU 只是每 2 ms ±1 DAC 慢修基准，所以 CV 看起来还行；但 CC 负载阶跃/短路时，MCU 的 CC 响应会明显偏慢，主要依赖 OCP/SCP 和 LM5176 硬件限流。
- TP181 输出还带 10 µF 容性负载（经 1 kΩ 隔离），建议实测阶跃响应和稳定性。

**建议**：把“显示滤波”和“PID 采样滤波”分开。若 10 µF 是为了显示平滑，应放在 ADC 之后的数字滤波里；模拟侧降到 100 nF 级并重新补偿。至少应对 CC 环做阶跃测试，确认相位 margin。

#### H3（中）输出端子残压/背灌的验证缺口

- U15 是 N 沟道，S 接 VOUT_FINAL、D 接 RED_PEN，体二极管方向为 S→D，正常可阻断端子向 VOUT 反灌。
- 但 U15 关断后端子是浮空的；如果负载是电池/大电容，端子电压可以长期存在。
- 建议做“输出 36 V 带 1000 µF 负载 → 关机 → 10 s 后测端子电压”的实测；如果残压高，必须加端子侧泄放或强制放电。

#### H4（中）DpsGnd 与万用表地回路共用

- PC10 在 DPS 页没有网络，实际映射到 `SWITCH_GND_DC`，在 `万用表.schdoc` 上。
- `SwitchManager.c:122-167` 的 `DMM_Switch_Mode` 会把 PC10/PC11/PD3 先全部置关闭态，再按 DMM 模式重配。
- 正常 APP 切换会先 `Suspend_DpsCoreTask` 断电，风险可控；但这是隐式耦合，建议在 `DMM_Switch_Mode` 入口断言 `IsPowerOn == false`，或在硬件上把 DPS 地回路与 DMM 地回路做互锁。

#### H5（低）输入/输出连接器的爬电与浪涌

- 36 V/10 A 输出、香蕉头复用，需确认端子间距、阻焊开窗、ESD/TVS。
- 输出开关 U15 的 60 V 耐压对 36 V 有余量，但 10 A 热插拔/感性负载关断的尖峰需要实测。

---

## 2. 固件问题清单

### 2.1 P0：建议量产前必须处理

#### P0-1 关机残压与再上电倒灌

- 位置：`UserCode/Task/APP/DpsCoreTask.c:681-689`（`Dps_TurnOutputOff`）、`:665-674`（`Dps_TurnOutputOn`）
- 现象：`DpsRelease_ON` 后只等 80 ms 就 `DpsDc_OFF`/`DpsGnd_OFF`，端子残压约 27 V；`DpsRelease` 之后也不再关断。
- 后果：端子带电、下次开输出倒灌、泄放电阻长时间耗散。
- 建议：
  - 用 `Voltage`（或更快的 `Voltage_PID`）做判据，`Voltage < 5 V` 或超时 1 s 再断 DC/GND；
  - 上电前检查端子残压，超阈值拒绝闭合；
  - `DpsRelease` 在电压降下后关断，或改成受控脉冲；
  - 泄放电阻换成功率足够的封装。

#### P0-2 上电前写 DAC 不检查返回值

- 位置：`DpsCoreTask.c:649-656` `Dps_ResetOutputAndWriteDac`（`void`，忽略 `MCP4725_WriteFast` 的 `HAL_StatusTypeDef`）；`:665-674` 紧接着 `DpsPower_ON()`。
- 校准路径同样：`UserCode/Algorithm/calibrate/DPS_Calibrate.c:523` 写 2800 后 `IsPowerOn=true`/`DpsPower_ON`；`:722` 写校准点后第一点开电源，也不检查。
- 后果：I2C3 总线故障/NACK 时 MCP4725 保持上次 DAC（可能是 36 V 码），输出在错误电压上电。
- 建议：`Dps_ResetOutputAndWriteDac` 返回 `bool`/`HAL_StatusTypeDef`；失败时保持 `DpsPower_OFF`、`DpsRelease_ON`，报错并拒绝开输出。校准开环写也必须在 `HAL_OK` 后才上电。

#### P0-3 连续调参可无限推迟保护

- 位置：`UserCode/Task/APP/DpsSafety.c:153-184`
- 逻辑：只要 `target_voltage` 变化 >0.05 V 或 `target_current` 变化 >0.02 A，就 `rearm(now)`（清三路计时，OVP/OCP 静默 300 ms、SCP 800 ms）并 `return DPS_FAULT_NONE`，该分支在 OVP/OCP/SCP 判定之前。
- 触发条件：数位编辑 `digit_page_handler` 没有禁止“输出开启时改目标”（`DpsCoreTask.c:733-825`）。用户连续转编码器时，每步 `SetTargetVoltage` 还带 20 ms 延时；累计几个步进就会反复 rearm。
- 后果：短路/过流期间边调边保护失效，OCP 永远累积不到 100 ms。
- 建议：目标变化只重置 OVP 的 settling/30 ms 窗口，**不要清 OCP/SCP 计时**；或对 rearm 加最小间隔（例如 500 ms 内只允许一次）；或输出开启时禁止改目标（不推荐，体验差）。

#### P0-4 下调目标后的 settling 可能几十秒不判 OVP

- 位置：`DpsSafety.c:188-208`
- 逻辑：`s_settling` 时 `limit = max(normal_limit, s_v_trough + max(0.5 V, 5%))`；退出条件是 `voltage <= target + normal_margin*0.5`。
- 轻载/空载时，输出电容只靠 R56 91 kΩ + R59 8.2 kΩ（≈99.2 kΩ）放电，546 µF 时 τ≈54 s；30 V→5 V 约需 97 s（`54 × ln(6)`）。
- 后果：UI 显示 5 V，端子仍 20~30 V，OVP 限值可能还是 31.5 V，几十秒内不判 OVP。
- 注意：`DpsSafety.h` 和 `docs/UserCode/Task/DpsSafety.md` 写“硬件没有泄放电阻”，但硬件实际有 PD3 控制的 500 Ω，只是正常调压不用。这是设计与实现的矛盾。
- 建议：下调目标时临时开 `DpsRelease`（注意 H1 的功率/时序），或给 settling 加 2 s 超时后强制 OVP/关输出；同时修正注释。

#### P0-5 校准入口/退出状态与资源不干净

- 入口：`UserCode/Algorithm/calibrate/DPS_Calibrate.c:127-143`
  - 没有 `IsPowerOn=false`；
  - 没有 `DpsSafety_Reset()`；
  - 没有 `DpsDc_OFF()`/`DpsGnd_OFF()`；
  - `DPS_ADC_Init()` + `HAL_ADC_Start_DMA()` 返回值未检查。
- 退出：`UserCode/Task/APP/CalibrateTask.c:203-206` 的 `Suspend_CalibrateTask` 只挂 Indev/CalibrateTask，**没有对应的 DPS 校准 Exit**。
- 后果：
  - 从带故障锁存的 DPS 进入，`DpsSafety_Update` 在 scan mode 下仍返回 `s_fault`，PIDTask 会立刻 `IsPowerOn=false; DpsPower_OFF(); dps_fault_request=1`，零扫描无法进行；
  - 用户在输出校准前长按回 Home，ADC/DMA/TIM8/PIDTask 继续跑；
  - 再次进入重复 `DPS_ADC_Init` + `HAL_ADC_Start_DMA`，`DPS_ADC_Init` 不先 `HAL_ADC_DeInit`，可能 HAL_BUSY/状态错乱；`HAL_ADC_Init` 失败会进 `Error_Handler()`。
- 建议：增加 `DPS_Calibrate_Exit()`，统一 `IsPowerOn=false; DpsSafety_Disarm(); DpsPower_OFF; DpsRelease_ON; DpsDc_OFF; DpsGnd_OFF; DPS_ADC_DeInit; osThreadSuspend(PIDTaskHandle)`；入口做幂等检查，并检查 `HAL_ADC_Start_DMA` 返回值。

#### P0-6 输出校准在保护关闭、端子断开下开环写 DAC

- 位置：`DPS_Calibrate.c:703-777`
- 流程：显示电流页已置 `IsPowerOn=false`（`:661`）、`DpsDc_OFF`/`DpsGnd_OFF`（`:664-665`）；输出校准直接 9 点写 DAC 3600..400，第一点开电源，每点等 5 s；整个过程中 `DpsSafety_Update` 不运行，OVP/OCP/SCP 全部失效。
- 后果：
  - 开环 DAC 可以到约 35.6 V，若 `DpsDc` 未真正断开/负载仍在，硬件只靠 LM5176 限流；
  - 端子断开意味着拟合用的是切换点之前的内部 `VOUT_FINAL` 分压，拟合本身有效，但用户无法在端子复测；
  - 失败时 `mode` 仍置 1（`:768`），第二次按下会保存“旧系数”并退出，UI 没有“失败禁止保存”的二次确认。
- 建议：校准前强制断开 DC/GND 并以硬件/软件确认；保留 OVP 作为最后兜底（可放宽阈值，但不要全关）；失败禁用保存；明确文档“校准的是内部 VOUT，不是端子”。

#### P0-7 Suspend 顺序与 `IsPowerOn`

- 位置：`DpsCoreTask.c:1501-1517`
- 现状：`DpsSafety_Disarm`（保留 `s_fault`，与 `:1502` 注释“故障锁存一起清掉”不符）→ `DpsPower_OFF` → `DpsRelease_ON` → 100 ms → `DpsDc_OFF` → `DpsGnd_OFF` → `DPS_ADC_DeInit()` → `osThreadSuspend(PIDTaskHandle)` → `Suspend_IndevDetectTask` → `osThreadSuspend(DpsCoreTaskHandle)`。
- 问题：
  - 没有 `IsPowerOn=false`；若残留 true，PIDTask 在 ADC 反初始化后仍可能跑并写 DAC；
  - 先 DeInit ADC 再挂 PIDTask，顺序反了。
- 建议：`IsPowerOn=false` → 挂 PIDTask → `DpsPower_OFF`/`DpsRelease_ON` → 等电压安全 → 断 DC/GND → `DPS_ADC_DeInit` → 挂 DpsCore/Indev。注释改成“保留故障锁存”。

#### P0-8 泄放电阻常开 + 0603 功率不足

- 位置：`DpsCoreTask.c:681-689`；硬件 R62/R63。
- `Dps_TurnOutputOff` 之后从不 `DpsRelease_OFF()`；全工程 `DpsRelease_OFF` 只在 `:671`（开输出）和 `DPS_Calibrate.c:361`、`:728` 出现。
- 36 V 时 500 Ω 耗散 2.6 W；正常关机 80 ms 是脉冲，但外部电压/电池接在端子上、或 `DpsDc` 仍闭合时会持续过载。
- 建议：见 H1；固件增加“电压降到安全值后关断泄放”，并对泄放时间/次数做限制。

### 2.2 P1：应尽快修

#### P1-1 Resume 不清 `PowerMode` 和 ADC 静态滤波

- 位置：`DpsCoreTask.c:1529-1586`；`PowerMode` 定义在 `:167`，`PowerMode_last` 在 `:168`；`PID_Init`（`PID.c:110-127`）也不清 `PowerMode`。
- 现象：
  - 上次退出在 CC，重进 DPS 后 `DrawDpsMainBasicElement` 画 “CC”，且 `PowerMode_last` 同步为 true，`DpsCoreTask.c:1184` 的刷新不再纠正，直到用户开输出触发 `PID_ResetOutput`；
  - ADC 回调里的 `static filtered_voltage/filtered_current/filtered_voltage_pid/filtered_current_pid` 保留上次输出；重进后 `Voltage` 很快被旧滤波值覆盖（显示 α=0.02，需数秒衰减），`Power` 也跟着错；
  - 若马上开输出，首拍 PID 会用旧高压 `Voltage_PID` 做软回退，输出可能先被压到 DAC 下限；有 300 ms 静默期，OVP 误跳概率较低，但显示和首拍状态仍然不对。
- 建议：Resume 中 `PowerMode=false; PowerMode_last=false;` 并复位四个 filter 静态量（提供 `DPS_ResetFilters()` 更干净）。

#### P1-2 `SetTargetCurrent` 完全不限幅

- 位置：`PID.c:91-96`
- 只更新 `cc_extend_mode`/`Target_Current_Prev`/`Target_Current`，没有 0.1..10 A 钳位。
- 后果：`Target_Current>10 A` 时 `cc_enter_threshold` 被钳到 10 A、`cc_exit_threshold` 却可能 >10 A（`fmaxf(target-0.05,0.1)`），CC 模式判定失真；`<0.1 A` 同样破坏回差。OCP 阈值也跟着越界。
- 触发：UI 数位编辑有 0.1..10 A 限幅，但 `apply_quick_set_by_index`（`DpsCoreTask.c:853-871`）直接用 `UserParam.DPS_Fs_Current_*`，参数异常/上位机写入越界时无兜底。
- 建议：在 `SetTargetCurrent` 内部统一 `fmaxf/fminf` 到 `MIN_OUTPUT_CURRENT..MAX_OUTPUT_CURRENT`，并校验 `UserParam` 快捷值。

#### P1-3 `CV_ADJUST_INTERVAL=0` 使限速失效

- 位置：`PID.h:14`，`PID.c:203-235`
- `cv_adjust_timer >= CV_ADJUST_INTERVAL` 恒真，CV 实际每 2 ms 走 1 个 DAC 码（约 4.9 V/s，1 码≈9.8 mV）。
- 注释里的“限速”没有生效；若有过冲/震荡，这个宏起不到作用。
- 建议：确认设计意图；若要更慢，改成非 0 值并重新测阶跃；同时修正 `CV_VOLTAGE_TOLERANCE` 注释（常量 0.01，注释写 ±0.02）。

#### P1-4 `Dps_TurnOutputOn` 先置 `IsPowerOn=true`

- 位置：`DpsCoreTask.c:665-674`
- 先 `IsPowerOn=true`，再 `DpsSafety_Reset`、`Dps_ResetOutputAndWriteDac`、`DpsPower_ON`。PIDTask 优先级更高，可在中间抢占，用旧 ADC 值跑一拍并写 DAC。
- 配合 P0-2（DAC 失败）和 P1-1（旧滤波值），风险放大。
- 建议顺序：`IsPowerOn=false` → 复位/写 DAC 并校验 → `IsPowerOn=true` → `DpsPower_ON`；开输出前清 filter。

#### P1-5 故障路径的 10 ms 空窗

- 位置：`DpsCoreTask.c:1599-1645`（`Start_PIDTask` 故障分支）、`:893-900`（主循环处理 `dps_fault_request`）。
- PIDTask 检出故障后只 `IsPowerOn=false; DpsPower_OFF(); dps_fault_request=1`；主任务最多 10 ms 后才 `Dps_TurnOutputOff`，期间泄放未开、DC/GND 仍闭合，端子仍可能带电。
- 建议：故障路径立即 `DpsRelease_ON`，并在 PIDTask 内直接断 DC/GND（或置一个高优先级关机请求，由主任务无延迟处理）。

#### P1-6 `HAL_ADC_Start_DMA` 返回值未检查

- 位置：`DpsCoreTask.c:1574`（Resume）、`DPS_Calibrate.c:134`（校准入口）。
- 若 DMA 启动失败，`Voltage`/`Current` 不再更新；PID 可能用 0 反馈继续调 DAC，OVP/OCP 也看不到真实值。
- 建议：检查返回值；失败时保持输出关闭并报错，不要进入“有输出无反馈”的状态。

#### P1-7 ADC 回调的作用域与竞态

- 位置：`DpsCoreTask.c:561-642`
- `if (IsPowerOn) energy += Power*energy_dt_hour` 和 `AdcTim_ON()` 都在 `if (hadc->Instance == ADC1)` 分支**外**；当前只注册 ADC1，暂无实害，但复用回调会误累加/误开定时器。
- `AdcTim_OFF/ON` 使实际采样窗口 = 1 ms + 回调时间，能量仍按 64×15.625 µs=1 ms 积分，略偏高。
- `DPS_Cal_CaptureStop`（`:531-553`）先 `cal_capture=0` 再读 `cal_n`，与 ADC ISR 有竞态，可能多/少算一帧。
- 建议：把能量累加、`AdcTim_ON` 放进 ADC1 分支；能量用实际 TIM8 周期或捕获的样本数计算；采样捕获用临界区/序号。

#### P1-8 SCP 依赖 CC 模式，低设定电流可能不触发

- 位置：`DpsSafety.c` SCP 判定。
- `cc_mode && voltage < 0.9 V`；低设定电流（例如 0.5 A 以下）下，短路电流可能始终达不到 `Target+0.05 A`，不会进入 CC，SCP 不触发。
- 后果：小电流进短路不会跳闸（电流本身不大，但连接器/线缆可能长时间过热）。
- 建议：SCP 增加“电压 <0.9 V 且输出电流 > 某最小阈值（如 0.05 A）”的独立判据，不只依赖 CC 模式。

#### P1-9 `TempMsg[6]` 在 ≥100.0 °C 时溢出

- 位置：`DpsCoreTask.c:470-475`、声明 `:171`。
- `fmt_fixed_digits(temp,3)` 在 100.0 时输出 `"100.0"`（5 字符），加 `'C'` = 6 字符，加 NUL = 7；`TempMsg[6]` 越界 1 字节，会踩相邻全局。
- 建议：改成 `TempMsg[8]`/`last_TempMsg[8]`，或温度格式化用 target_digits=2/限幅 99.9。

#### P1-10 显示与校准的小问题

- `DpsCoreTask.c:1018`：电流设定值用 `fmt_fixed_00_00(Target_Current, MAX_OUTPUT_VOLTAGE, ...)`，上限误用 36 V；正常 10 A 不显现，参数异常 >10 A 时显示不对。
- `DPS_Calibrate.c:523`：写 DAC 2800 后立刻 `IsPowerOn=true`；PIDTask 可能在 1 ms 内用目标 5 V 的 DAC 覆盖 2800。若意图是固定 2800，当前不成立；若意图是 5 V，应删掉这行并写清楚。
- `DPS_Calibrate.c:768`：输出校准失败仍 `mode=1`，第二次按下保存旧系数；应禁止保存并提示失败。
- `DpsCal_CheckLinearCoeff(float data[10])`（声明 `:91`，定义 `:174`）实际访问 18 个元素；调用者 `DpsCal_OutputCal_Data[18]` 足够，不是越界，但签名误导，建议改成 `const float *data`。
- `DpsCal_RunZeroSweep` 的返回值在 `:497` 被 `(void)` 掉；拟合失败时仍进入显示校准，建议提示并允许重试。

#### P1-11 零扫描的保护真空

- 位置：`DPS_Calibrate.c:339-416`
- 扫描期间 `DpsSafety_SetScanMode(true)` 关闭 OVP/OCP/SCP，却把 `SetTargetCurrent(10 A)`、电压升到 36 V；每点 800 ms，`Current>0.20 A` 才 break。
- 若输出短路/带载，软件保护全关，最多 360 W 由 LM5176 硬件限流兜底；校准页虽提示移除负载，但这是真实的“保护真空”。
- 建议：至少保留 OVP 作为硬件/软件最后兜底；缩短每点稳定时间；用原始电流（而非 α=0.02 显示值）判带载；把 10 A 限流降到安全值（如 1 A）做零扫描。

### 2.3 P2：注释/文档/健壮性

- `DpsCoreTask.c:1502` 注释“故障锁存一起清掉”与 `DpsSafety_Disarm` 实际“保留 `s_fault`”矛盾；代码行为是对的（`Resume` 会 `DpsSafety_Reset`），改注释。
- `DpsSafety.h`/`DpsSafety.md` 写“硬件没有泄放电阻”，与实际 500 Ω 不符；这会影响后续维护者对 settling 逻辑的判断。
- `DPS_UpdateEnergyPeriod`（`:511-522`）注释“≈857 µs”错误；HCLK 144 MHz、TIM8 144 MHz、PSC=0/ARR=2249 时是 1.000 ms（857 µs 对应 168 MHz）。运行值正确，改注释即可。
- `DpsGraph.c` 的 `block_buf[BLOCK_W*BLOCK_ROWS]`、`value_to_y` 钳位、`lcd_draw_data(..., w*BLOCK_ROWS)` 复核未见越界；`nice_step(inf)` 会死循环，但正常 ADC 值不会产生 inf，属理论风险。
- `Suspend_DpsCoreTask` 在输出校准末尾对已挂起的 DPS 任务再调一次：本工程 FreeRTOS 的 `vTaskSuspend` 没有 `uxSuspendCount`，重复挂起是幂等的（`tasks.c:1704-1740`），**不是嵌套挂起 bug**，不要误报。
- `DpsCal_CheckLinearCoeff` 的 `data[10]` 签名问题不是越界（调用者 18），只是可读性/维护性问题。

---

## 3. 重点问题详解

### 3.1 关机残压：80 ms 不够

按原理图输出电容合计约 546 µF、泄放 500 Ω：

```
τ = R*C = 500 * 546e-6 = 0.273 s
V(80ms) = 36 * exp(-0.08/0.273) = 26.9 V
V(500ms) = 36 * exp(-0.5/0.273) = 5.8 V
t(5V) = 0.273 * ln(36/5) = 0.54 s
```

`Dps_TurnOutputOff` 在 80 ms 就 `DpsDc_OFF`；U15 的源极接 VOUT_FINAL、漏极接 RED_PEN，体二极管方向为 VOUT_FINAL→RED_PEN，能阻断端子向 VOUT 的反灌，但端子电容仍被隔离在端子侧，残压可长期存在。下次 `Dps_TurnOutputOn` 先 `DpsRelease_OFF`，再 `DpsGnd_ON`/`DpsDc_ON`，等于把 27 V 端子直接并到目标 5 V 的 VOUT 上。这个场景在“36 V 关、5 V 开”时最明显，必须优先修。

### 3.2 DAC 失败的后果链

```
Dps_TurnOutputOn
  -> IsPowerOn = true
  -> Dps_ResetOutputAndWriteDac()   // 返回值被丢弃
       -> MCP4725_WriteFast(...)    // NACK 时失败
  -> DpsPower_ON()                  // 仍然上电
```

MCP4725 是易失性 DAC，写失败就保持上次值；如果上次是 36 V（DAC≈397），输出直接上 36 V；如果上次是 0（DAC=0），硬件目标约 39.5 V。建议把“写 DAC 成功”作为开输出的前置条件，而不是事后由 PIDTask 重试。

### 3.3 保护被目标变化“清零”

`DpsSafety_Update` 的顺序是：

1. `output_on == false` → Disarm
2. `scan_mode` → 清计时
3. `s_fault != NONE` → 返回锁存
4. **目标变化 → rearm + return NONE**
5. 静默期 → return NONE
6. OVP/OCP/SCP 判定

目标变化分支在第 4 步，直接 return，连 OCP/SCP 都不看。`rearm` 还会把 OVP/OCP 静默 300 ms、SCP 静默 800 ms。输出开启时数位编辑没有禁止改目标，连续转编码器就能一直停在第 4 步。

### 3.4 settling 的物理前提不成立

代码假设“输出电容没有泄放电阻，只能慢慢掉”，所以把 OVP 限值抬到 `trough + max(0.5 V, 5%)`。但硬件实际有 PD3 控制的 500 Ω，只是正常调压时不用；同时 99.2 kΩ 分压的放电时间常数约 54 s。结果是：

- 30 V→5 V，轻载，UI 5 V；
- OVP 限值 31.5 V；
- 端子 20~30 V 持续几十秒；
- 用户以为已经降到 5 V。

修复方向：下调目标时临时开泄放（受 H1 功率限制），或给 settling 加 2 s 超时；不要无限期抬 OVP。

### 3.5 校准生命周期

`DPS_Calibrate_Enter` 只负责“进入”，没有 `Exit`；`CalibrateTask` 的 `Suspend_CalibrateTask` 只挂自己。结果：

- 早退：ADC/DMA/TIM8/PIDTask 继续跑；
- 再进：`DPS_ADC_Init` 不先 DeInit，`HAL_ADC_Start_DMA` 返回值不看；
- 带故障进入：`s_fault` 未清，scan mode 也返回故障，PIDTask 立刻切电源；
- 输出校准：`IsPowerOn=false`，保护全关，DAC 开环。

建议把校准当成一个“有明确 Enter/Exit 的状态机”，Exit 负责停 ADC/DMA/TIM8、挂 PIDTask、断输出、恢复目标；入口先做 `DpsSafety_Reset()` 和 `IsPowerOn=false`。

### 3.6 Resume 的旧状态

`Resume_DpsCoreTask` 清了电压/电流/功率/能量/运行时间/`IsPowerOn`，但：

- `PowerMode` 仍是上次的 CC/CV；
- `PowerMode_last` 仍是上次值；
- 四个 `static filtered_*` 仍是上次输出。

`PID_Init` 也不清 `PowerMode`。所以重进 DPS 后 UI 可能显示 CC，电压显示几十伏，功率不为 0；若马上开输出，首拍 PID 会用旧 `Voltage_PID` 做软回退，可能先把输出压到 DAC 下限。修复很简单：Resume 里把 `PowerMode`、`PowerMode_last` 置 false，并提供 `DPS_ResetFilters()`。

---

## 4. 优化建议（按优先级）

### 4.1 安全架构

1. **DAC 写入闭环**：写后读回 MCP4725（它支持 read command）或至少检查 `HAL_I2C_Master_Transmit` 返回值；失败禁止上电。
2. **独立硬件 OVP**：在 VOUT 上加比较器/触发 SCR 或关断 P_EN，不依赖 MCU 的 30 ms 判定；MCU 的 OVP 作为第二层。
3. **端子放电**：U15 之后加泄放，或关机时保持 U15 导通到电压安全；上电前检测端子残压。
4. **泄放电阻功率**：500 Ω 至少 2 W 以上，或改脉冲式；不要用 0603 长期承受 36 V。
5. **输出反灌**：确认 U15 体二极管、负载电池/大电容场景；必要时加理想二极管/背靠背开关。

### 4.2 控制与保护

1. 目标变化只重置 OVP settling，不清 OCP/SCP 计时；输出开启时改目标要有限速。
2. settling 加 2 s 超时；超时后强制 OVP/关输出。
3. `SetTargetCurrent` 内部统一限幅；所有快捷参数入口做范围校验。
4. `CV_ADJUST_INTERVAL` 按实际需要设非 0；重新测 CV 阶跃。
5. `Dps_TurnOutputOn` 顺序改为“先写 DAC 并校验，再置 IsPowerOn，再上电”；开输出前清 filter。
6. 故障路径立即开泄放、断 DC/GND；不要等主任务 10 ms。

### 4.3 校准

1. 增加 `DPS_Calibrate_Exit()`；所有离开路径（回 Home、切 APP、超时）都走它。
2. 入口 `IsPowerOn=false`、`DpsSafety_Reset()`、`DpsDc_OFF`/`DpsGnd_OFF`；`HAL_ADC_Start_DMA` 检查返回值。
3. 输出校准保留 OVP 兜底（可放宽），失败禁止保存；明确“内部 VOUT 校准”与“端子复测”的差异。
4. 零扫描把限流降到 1 A 左右，缩短每点时间，用原始电流判带载。
5. 删除/说明 2800 码的用途；如果 PIDTask 会覆盖，就不要写这一行。

### 4.4 RTOS 与状态

1. `Suspend_DpsCoreTask` 先 `IsPowerOn=false`、挂 PIDTask，再 DeInit ADC。
2. `Resume_DpsCoreTask` 清 `PowerMode`/`PowerMode_last`/四个 filter；检查 `HAL_ADC_Start_DMA`。
3. 共享变量（`Voltage`、`Current`、`Power`、`PowerMode`）跨任务读写时用 `volatile` + 临界区/快照；当前 `PowerMode_last` 只在主任务用，问题不大，但 `PowerMode` 跨任务。
4. `DPS_Cal_CaptureStop` 用临界区保护 `cal_capture/cal_n`。

### 4.5 硬件

1. 反馈低通从 15.9 Hz 降到合适值；显示滤波放数字侧。
2. 泄放电阻换 2512/2 W 或更大；加端子侧泄放。
3. 输出端子加 TVS/ESD；确认 10 A 热插拔。
4. 确认 TP181 带 10 µF 的稳定性；必要时加串联 R 或缓冲。
5. `DpsGnd` 与 DMM 地回路加互锁/断言。

### 4.6 UI/文档

1. `TempMsg`/`last_TempMsg` 改 `[8]`。
2. 电流设定显示用 `MAX_OUTPUT_CURRENT`。
3. 修正 `DpsSafety.h`/`DpsSafety.md` 的“没有泄放电阻”、`857 µs`、`Disarm` 注释。
4. 校准失败时 UI 明确提示“未保存”，不要用旧系数静默通过。

---

## 5. 建议测试用例

| # | 场景 | 预期 |
|---|---|---|
| 1 | 36 V/1 A 关输出，立刻测端子电压；10 s 后再测 | 端子应 <5 V；否则 H1/P0-1 未修好 |
| 2 | 36 V 关、5 V 开，端子接 1000 µF | 无倒灌/过冲；U15/VOUT 电流在规格内 |
| 3 | 断开 I2C3 SDA/SCL，按开输出 | 不应上电；应报错，DAC 不保持旧值 |
| 4 | 输出 5 V/1 A，短路同时快速转编码器改电流 | OCP/SCP 应在标称时间内跳闸 |
| 5 | 30 V 空载降到 5 V | 端子应在合理时间（<2 s）降到 5 V，或 OVP 超时关机 |
| 6 | DPS 校准页在输出校准前长按回 Home，再进 DPS | ADC/DMA/TIM8 不冲突；无 HardFault/Error_Handler |
| 7 | 带故障锁存进入 DPS 校准 | 应能清零并开始零扫描，不应立刻跳闸 |
| 8 | 上次 CC 退出，重进 DPS | UI 显示 CV；电压/功率为 0 |
| 9 | 温度传感器加到 100.0 °C | 无缓冲越界/显示错乱 |
| 10 | DPS 输出开 → 切 DMM → 切回 DPS | 地回路/开关状态正确，无直通 |

---

## 6. 已排除/不要误报

- **`Suspend_DpsCoreTask` 在输出校准末尾重复调用**：本工程 `vTaskSuspend` 没有 `uxSuspendCount`，对已挂起任务重复挂起是幂等的，不是嵌套挂起 bug。
- **`DpsGraph` 缓冲越界**：`block_buf`、`value_to_y` 钳位、`lcd_draw_data` 长度复核未见越界；`nice_step(inf)` 只是理论死循环。
- **`DpsSafety_Disarm` 保留 `s_fault`**：这是 `DpsSafety.h` 明确的设计（用户确认后才清），代码行为正确；错的是 `DpsCoreTask.c:1502` 的注释。
- **`DPS_UpdateEnergyPeriod` 运行值**：1.000 ms 正确；错的是注释“857 µs”。
- **`DpsCal_CheckLinearCoeff` 的 `data[10]`**：调用者数组 18，实际不越界；只是签名误导。
- **`DPS_Cal_CaptureStop` 的 `cal_capture` 是 volatile**：仍然有读 `cal_n` 的竞态，但不是“没加 volatile”这种低级问题。

---

## 7. 待确认

1. `DpsRelease` 设计上是否允许关机后长期 ON？如果是，R62/R63 的功率必须按 36 V 连续工况选型。
2. 输出校准是否故意用内部 `VOUT_FINAL` 而不是端子？如果是，文档要明确“端子复测不适用”。
3. `DpsGnd` 与 DMM `SWITCH_GND_DC` 共用是否有硬件互锁？仅靠 APP 切换顺序是否足够？
4. `C69/C66=10 µF` 是 EMI/显示滤波还是控制环需要？设计目标带宽是多少？
5. `DpsSafety` 的 settling 逻辑是否在“硬件有泄放”这个事实下重新设计？当前注释与硬件矛盾。

---

## 附录：关键文件与行号

- `UserCode/Task/APP/DpsCoreTask.c`
  - `:167-168` `PowerMode`/`PowerMode_last`
  - `:470-475` 温度格式化
  - `:511-522` 能量周期
  - `:531-553` 校准捕获
  - `:561-642` ADC 回调
  - `:649-656` 复位并写 DAC
  - `:665-674` 开输出
  - `:681-689` 关输出
  - `:1018` 电流设定显示
  - `:1501-1517` Suspend
  - `:1529-1586` Resume
  - `:1599-1645` PIDTask
- `UserCode/Task/APP/DpsSafety.c`
  - `:97-102` Disarm
  - `:153-184` 目标变化 rearm
  - `:188-208` settling/OVP
- `UserCode/Algorithm/PID.c`
  - `:77-96` SetTargetVoltage/Current
  - `:110-127` PID_Init
  - `:129-263` PID_Calculate
- `UserCode/Algorithm/PID.h:14` `CV_ADJUST_INTERVAL`
- `UserCode/Algorithm/calibrate/DPS_Calibrate.c`
  - `:127-143` Enter
  - `:174-227` 线性拟合
  - `:339-416` 零扫描
  - `:482-546` 电流原点
  - `:703-777` 输出校准
- `UserCode/Task/APP/CalibrateTask.c:203-206` 校准挂起
- `UserCode/Manager/SwitchManager.c:122-167` DMM 模式切换
- `UserCode/Manager/SwitchManager.h:9-20` DPS 开关宏
- `UserCode/Drivers/mcp4725/mcp4725.c:31` `MCP4725_WriteFast`
- `Core/Src/main.c:162-183` 时钟树
- `docs/UserCode/Task/DpsSafety.md`、`docs/UserCode/Algorithm/DPS_Calibrate.md`、`docs/_constraints_dps.md`

---

**总结**：最优先修 P0-1（关机残压/再上电倒灌）、P0-2（DAC 写失败仍上电）、P0-3/P0-4（保护被绕过/被 settling 抬高）、P0-5/P0-6（校准生命周期与保护真空）。这些措施多数不需要改硬件就能显著降低风险；H1（泄放电阻功率/位置）需要硬件改版。其余 P1 主要是状态一致性、显示边界和校准健壮性，可在下一版一并处理。

---

## 8. 修复记录（2026-11-30）

已按第 7 节优先级落盘以下修复，源码改动 6 个文件；`git diff --check` 无空白错误。

| 问题 | 修复位置 | 做法 |
|---|---|---|
| P0-1 关机残压/再上电倒灌 | `UserCode/Task/APP/DpsCoreTask.c:705-791` | 关机时保持 DC/GND 接通，等 `Voltage_PID<=5V`（10ms 步进，最长 1500ms）再断开；超时置 `dps_output_unsafe`，下次开输出先做一次上电前放电，仍不安全则拒绝合闸 |
| P0-2 DAC 写失败仍上电 | `DpsCoreTask.c:674-684`、`:738-758`；`DPS_Calibrate.c:552-571`、`:810-833` | `Dps_ResetOutputAndWriteDac` 返回 bool，`Dps_TurnOutputOn` 返回 bool；DAC 失败保持主电源关闭；校准每个 DAC 点检查 `MCP4725_WriteFast` 返回值，失败立即中止 |
| P0-3 连续调参绕过保护 | `UserCode/Task/APP/DpsSafety.c:165-208` | 只有首次进入才 `rearm`；后续目标变化只更新快照/settling，不再清 OVP/OCP/SCP 计时，本拍继续判定 |
| P0-4 settling 抬高 OVP | `DpsSafety.c:214-229`；`DpsSafety.h` | 新增 `DPS_OVP_SETTLE_TIMEOUT_MS 2000U`，回落态超过 2s 强制退出，正常 OVP 30ms 内动作 |
| P0-5/P0-6 校准生命周期/保护真空 | `DPS_Calibrate.c:131-180`、`:505-575`、`:747-833`；`CalibrateTask.c:203-210` | 新增 `DPS_Calibrate_Exit()`，校准早退统一关输出、停 PID、释放 ADC/DMA；Enter 清故障/断 DC/GND/检查 DMA；输出校准用 `DpsCal_OpenLoop` 让 PID 让出 DAC，但保留 OVP/OCP 兜底；失败立即断电、`mode=0` 禁止保存旧系数；合闸前检查残压 |
| P0-7/P1-1 Suspend/Resume 状态 | `DpsCoreTask.c:1619-1706` | Suspend 统一走 `Dps_TurnOutputOff()`→挂 PID→DeInit ADC；Resume 清 `PowerMode/PowerMode_last` 和四个 IIR 状态；ADC Init/DeInit 幂等，检查 `HAL_ADC_Start_DMA` |

补充修正：`DpsCal_Origin_Current_Main_handler` 手动固定 DAC 2800 时改为开环，并把目标放到 36V/10A，避免 PID 立刻改写 2800 或按 5V 目标误跳 OVP；转到电流显示校准前恢复闭环，让 PID 把输出调到 1.5V。

**验证**：无 `arm-none-eabi-gcc`/`build/Release`，未能做目标板编译与实测。已用主机 GCC 对 `DpsSafety.c`、`DpsCoreTask.c`、`DPS_Calibrate.c`、`CalibrateTask.c` 做 `-fsyntax-only`，均通过（`EXIT=0`）。仍需在目标板验证：关机泄放时序、上电前放电、DAC 失败提示、连续调参时 OCP/SCP 是否仍计时、校准开环/闭环切换。

**仍未解决（需要硬件/下一版）**：
- H1：R62/R63 为 1kΩ 0603 并联 500Ω，36V 时 2.6W（每只 1.3W），持续泄放会过载；固件已把泄放限制在 1.5s 并加残压保护，但硬件仍建议改 2512/2W 或脉冲驱动。
- 反馈 `1k+10µF`（约 15.9Hz）与 1ms PID 不匹配，CC 环路带宽被压低；属于硬件/控制参数问题，未改。
- `SetTargetCurrent` 仍不限幅；正常 UI 有 0.1..10A 限制，但快速设置/上位机参数异常时仍可能越界。
- `TempMsg[6]` 在 ≥100.0°C 时仍会越界 1 字节；属显示边界问题，未改。
