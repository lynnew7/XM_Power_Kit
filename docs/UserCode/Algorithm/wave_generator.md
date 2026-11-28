# 波形发生算法库（wave_generator.c / wave_generator.h）

> 组件文档 | 源码路径：UserCode/Algorithm/ | 代码行数：653 / 183 | 最后核对：`bd51f29`

## 一、总作用

DAC 波形输出的全部底层实现：为 14 种波形计算一个周期的采样表 → 写共享缓冲区 `dac1_buffer` → 由 **TIM7 TRGO** 触发 **DAC + DMA1 循环搬运**输出；同时负责静态直流偏置（走另一条 DAC 通道）与噪声的实时刷新。**核心是"最优波形长度"挑选**：在 `[16, min(512, 1e6/freq)]` 内穷举采样点数 N，配合定时器分频 K，使实际频率最接近目标值；并通过"沿用旧 N"的迟滞 + "只改 ARR 不重启"的方式避免改频率时的相位跳变和咔哒声。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `MAX_SAMPLE` = 512 | 宏 | `wave_generator.h:17` | 缓冲最大点数，RAM 512×2 = **1 KB** |
| `WAVEGEN_N_MIN` = 16 / `WAVEGEN_N_MAX` | 宏 | `wave_generator.h:18-19` | 单周期最少 16 点（再少严重失真）/最多 512 点 |
| `DAC_MAX` = 4095 / `VREF` = 3.3f | 宏 | `wave_generator.h:20-21` | 12 bit DAC 满码 / 参考电压 |
| `MAX_AMPLITUDE` = 4.95f / `MIN_AMPLITUDE` = 0 | 宏 | `wave_generator.h:22-23` | 幅值上限（后端运放轨到轨限制）/下限 |
| `MAX_BIAS` = 4.95f / `MIN_BIAS` = −4.95f | 宏 | `wave_generator.h:24-25` | 偏置范围；实际由 DAC 码值端钳位，见约束 |
| `TRIG_MAX_FREQ` = 1000000 | 宏 | `wave_generator.h:26` | DAC 最大触发频率 1 MHz |
| `TIM_TRGO_HANDLE` = htim7 / `TIM_FREQ` = 72000000.0f | 宏 | `wave_generator.h:27-28` | 触发定时器句柄与时钟（PSC=0，分频全交给 ARR） |
| `WaveGen_Sin/Square/Sawtooth/HalfWaveRect/FullWaveRect/UpStep/DownStep/ExpRise/ExpDecay/DC/MultiTone/Sinc/Lorenz/Noise` | 函数 | `wave_generator.h:40..176` | 统一签名 `(float freq, float amplitude, float bias, float duty_cycle) → HAL_StatusTypeDef` |
| `WaveGen_Stop` | 函数 | `wave_generator.h:178` | 停定时器、停两条 DAC/DMA、清状态（`s_active_n=s_cur_n=0`） |
| `WaveGen_ApplyDacSwap` | 函数 | `wave_generator.h:181` | 立即应用"DAC 输出交换"（波形/偏置对调），输出中调用会重开一次 DMA |
| `dac1_buffer[512]` | 静态全局 | `wave_generator.c:13` | **所有波形共用**的 DMA 源缓冲（uint16 半字） |
| `s_active_n` / `s_cur_n` / `s_active_swap` / `s_bias_code` | 静态全局 | `wave_generator.c:16-24` | 正在播放的 N / 上次选用 N（迟滞） / 波形通道 / 偏置码 |
| `s_noise_on`, `s_noise_lo`, `s_noise_hi` | 静态全局 | `wave_generator.c:27-29` | 噪声刷新开关与幅度码上下限 |

## 三、函数表

### 3.1 公共机制（4 个内部函数承载全部波形）

| 函数 | 位置 | 作用 |
|---|---|---|
| `static HAL_StatusTypeDef WaveGen_CommonInit(float freq, uint16_t* N, float amplitude, float bias, float* amp_code)` | `wave_generator.c:57` | 入参校验（freq 1~50 kHz、amp 0~4.95、bias ±4.95）→**挑 N/K**→按需重启 DMA→写 TIM7 PSC/ARR→算 `amp_code` 与 `s_bias_code`→`wavegen_apply_bias()` |
| `static HAL_StatusTypeDef wavegen_commit(uint16_t N)` | `wave_generator.c:186` | 关噪声中断→若 `s_active_n==N && swap 未变` **直接返回**（缓冲已原地更新，DMA 继续循环）→否则 `HAL_DAC_Start_DMA(ch, buf, N)` + `HAL_TIM_Base_Start(htim7)`，失败则回滚 `HAL_DAC_Stop_DMA` |
| `static HAL_StatusTypeDef wavegen_apply_bias(void)` | `wave_generator.c:157` | 把 `s_bias_code` `HAL_DAC_SetValue` + `HAL_DAC_Start` 到**不输出波形的那条通道**（默认 DAC2，交换后 DAC1） |
| `static void wavegen_stop_dma(void)` | `wave_generator.c:172` | 停 TIM7、停当前承载波形的 DAC 通道 DMA、`s_active_n=0` |
| `static uint8_t dac_swap_on(void)` | `wave_generator.c:149` | 读 `UserParam.DDS_SwapDac != 0` |

#### N/K 挑选算法（`wave_generator.c:64-133`）

1. `n_max_f = 1e6 / freq`，`n_max = min(512, (uint16_t)n_max_f)`；**先按 float 比较再转 uint16_t**，否则低频时 `1e6/freq > 65535` 会截断成 0（10~20 Hz 曾直接报错）。`n_max < 16` 返回错误。
2. **迟滞**：若上次的 `s_cur_n` 仍在 `[16, n_max]` 内，用 `k = round(72e6/(N·freq))` 复核，误差 ≤ **0.1 %** 就直接沿用（不遍历、不重启 DMA）。实测相邻 1 Hz 步进换 N 的比例从 23 % 降到 3 %。
3. 否则 **N 从 16 穷举到 n_max**，对每个 N 取 `k = round(72e6/(N·f)) ∈ [1, 65536]`，计算 `err = |72e6/(k·N) − f| / f`；条件 `err <= best_err` 用**小于等于**，因此误差相同时保留**最后（最大）的 N**——点更多，波形更细、占空比分辨率更高。
4. 写 TIM7：**输出中且长度未变**→只写 `tim->ARR = k-1`，计数器不动（相位连续）；**未输出/长度变化**→先 `HAL_TIM_Base_Stop`，再 `PSC=0, ARR=k-1, CNT=0, EGR=UG`（立刻装入影子寄存器）并清 UG 产生的 SR 更新标志。
5. `amp_code = amplitude × 4095 / (DDS_Factor × 3.3)`；`s_bias_code = 2047.5 − bias×4095/(DDS_Factor×3.3) − DDS_Original` 钳到 [0,4095]（`DDS_Factor` 默认 3.0，`UserDefineManage.c:60`）。

### 3.2 波形生成

| 函数 | 位置 | 作用 |
|---|---|---|
| `WaveGen_Sin` | `wave_generator.c:212` | `2047.5 + amp_code·sin(2πi/N)` |
| `WaveGen_Square` | `wave_generator.c:227` | duty ∈[0,1] 否则 HAL_ERROR；前 `round(N·duty)` 点为高码、其余低码，高低电平各自钳位 |
| `WaveGen_Sawtooth` | `wave_generator.c:247` | duty 先钳到 0.01~0.99；折点 `breakpoint` 钳在 `[1, N-1]`，`rise_div = max(1, bp-1)`、`fall_div = max(1, N-bp-1)`——**防 0/0=NaN**；duty=0.5 即三角波 |
| `WaveGen_HalfWaveRect` | `wave_generator.c:282` | 负半周削为 0 |
| `WaveGen_FullWaveRect` | `wave_generator.c:299` | `sin(πi/N)` 取绝对值（一个周期内两个半波） |
| `WaveGen_UpStep` | `wave_generator.c:315` | 8 级阶梯上升，`step_size = N/8`，越界台阶钳到 7 |
| `WaveGen_DownStep` | `wave_generator.c:336` | 8 级阶梯下降 |
| `WaveGen_ExpRise` | `wave_generator.c:357` | `tau = N/8`，`(exp(t/τ)−1)/(exp(N/τ)−1)` 归一化到 [0,1]；**预计算 norm_factor 防 exp 溢出** |
| `WaveGen_ExpDecay` | `wave_generator.c:381` | 归一化曲线取 `1 − ` 得下降 |
| `WaveGen_DC` | `wave_generator.c:405` | 忽略 freq/amplitude/duty，固定按 1000 Hz 走 CommonInit（只为算偏置），缓冲全部填 2048（中点） |
| `WaveGen_MultiTone` | `wave_generator.c:424` | 1/2/3 次谐波，幅度比 1:0.5:0.3，`amp_code/1.8` 归一化防过载；谐波次数**必须是整数常量表**（曾误用 `DDS_Factor` 校准系数变出非谐波杂散） |
| `WaveGen_Sinc` | `wave_generator.c:456` | `x=(i−N/2)/(N/4)`，`sin(πx)/(πx)`，`|x|<1e-6` 时取 1 防除零 |
| `WaveGen_Lorenz` | `wave_generator.c:480` | `x=(i−N/2)/(N/8)`，`1/(1+x²)` 映射到 ±amp_code |
| `WaveGen_Noise` | `wave_generator.c:541` | **不看 freq**：固定 `CommonInit(1e6/512)` 即 N=512、触发 1 MHz；`s_noise_lo/hi` 按 amp_code 钳位；`lcg_seed = osKernelGetSysTimerCount()`；`noise_fill` 填满后 commit，再开 DMA 中断 |

### 3.3 噪声与中断

| 函数 | 位置 | 作用 |
|---|---|---|
| `static void noise_fill(uint16_t start, uint16_t count)` | `wave_generator.c:514` | LCG（`a=1664525, c=1013904223`，2^32 自然回绕）**纯整数**填 `s_noise_lo + (r·span)>>16`；在最低优先级 DMA 中断里跑，禁止浮点/取模 |
| `static void noise_dma_irq_enable(void)` | `wave_generator.c:530` | 按 `s_active_swap` 选 `DMA1_Stream5/6_IRQn`，**优先级 15** 后使能 |
| `static void noise_dma_irq_disable(void)` | `wave_generator.c:536` | 两条 DMA 流中断一起关 |
| `static void noise_half_cplt(void)` / `noise_cplt(void)` | `wave_generator.c:576/581` | 半传输重填前半段、传输完成重填后半段 |
| `HAL_DAC_ConvHalfCpltCallbackCh1/Ch2`, `HAL_DAC_ConvCpltCallbackCh1/Ch2` | `wave_generator.c:587/592/597/602` | 四个 DAC 回调共用同一段逻辑（交换后波形可能在 Ch2） |
| `DMA1_Stream5_IRQHandler` / `DMA1_Stream6_IRQHandler` | `wave_generator.c:612/617` | 转 `HAL_DMA_IRQHandler(&hdma_dac1/2)`；本文件自带中断入口，**不要**在 `stm32f4xx_it.c` 里再定义 |

### 3.4 控制

| 函数 | 位置 | 作用 |
|---|---|---|
| `WaveGen_Stop` | `wave_generator.c:622` | 噪声关→`s_active_n=0`、`s_cur_n=0`（清迟滞）→停 TIM7→两条通道 Stop_DMA + Stop |
| `WaveGen_ApplyDacSwap` | `wave_generator.c:639` | 未输出直接返回；否则记下 N/噪声状态→`wavegen_stop_dma`→重写偏置→按新通道 `commit(n)`→恢复噪声中断 |

## 四、依赖关系

- 依赖：`dac.h`/`dac.c`（`hdac`、`hdma_dac1/2`、两通道均配 `DAC_TRIGGER_T7_TRGO`，`Core/Src/dac.c:55/66`）；`tim.h`（`htim7`：PSC=0、ARR=65535、TRGO=UPDATE，`Core/Src/tim.c:211-225`）；`[UserDefineManage]`（`DDS_Factor`、`DDS_Original`、`DDS_SwapDac`）；HAL DAC/TIM/DMA。
- 被依赖：[AwgTask](../Task/AwgTask.md)（14 种波形）、`InitTask.c:239`（上电 `WaveGen_DC(1000,0,0,0)` 归零）、`AWG_Calibrate.c`、`DSO_Calibrate.c`、`gui_settings.c:248`（切 DAC 交换开关）。

## 五、约束与陷阱

- **N 的候选范围**：`[WAVEGEN_N_MIN=16, min(512, 1e6/freq)]`，且必须满足 `k = round(72e6/(N·f)) ∈ [1, 65536]`（`wave_generator.c:68-95`）。因此 **freq 上限不是硬编码的 50 kHz 而是由 16 点下限决定**：f > 62.5 kHz 时 `n_max < 16` 直接返回 HAL_ERROR。改 `WAVEGEN_N_MIN` 会同时改变最高频率与波形质量。
- **`TIM_FREQ` 必须等于 TIM7 实际输入时钟 72 MHz**（APB1 42 MHz × 2，`main.c` 时钟树 PLLP=84 MHz、APB1 DIV4）。改成 84 MHz 会让全频段输出频率系统偏高 16.7 %。
- **PSC 恒为 0**，分频全部由 ARR 承担——前提是所有 K ≤ 65536（由 N 下限 16、f ≥ 10 Hz 保证：`72e6/(16×10) = 450000`... 实际 k 上限校验会先跳过这些 N）。**任何时候都不要再引入 PSC 分频**，否则 `tim->ARR=(uint16_t)(k-1)` 的截断与相位连续逻辑都会失效。
- **迟滞门限 0.1 %**（`wave_generator.c:83`）是"改频率不出咔哒声"的关键：保持 N 不变时只改 ARR，DMA 不重启，相位连续。把它调小会让 N 频繁跳变、频繁重启 DMA。
- **误差相同时必须取更大的 N**（`err <= best_err`，`wave_generator.c:100`）：点越多占空比/锯齿分辨率越高。改成 `<` 会偏向小 N，方波边沿与锯齿折点误差变大。
- **`s_cur_n` 在 `WaveGen_Stop` 里被清零**（`wave_generator.c:626`）——停输出后重新开机会重新穷举，这是刻意行为，别为了"记住上次 N"而删掉。
- **缓冲只有一份** `dac1_buffer[512]`：所有波形共用，新波形在 DMA 运行时**原地改写**正在播放的缓冲，会有一小段新旧混合。靠 `wavegen_commit` "长度不变直接返回"来减少重启，但**不能在中断里改这个缓冲**（噪声除外，噪声在中断里按半缓冲刷新是设计内）。
- **`amp_code` 必须按 `DDS_Factor × VREF` 换算**（`wave_generator.c:136`），幅值上限 4.95 V 是后端放大 3 倍后运放轨到轨限制；`amp_code > 2047.5` 时会削顶（各波形函数 `<= DAC_MAX` 的自钳位只是兜底）。
- **偏置从 DAC 码值端钳位**：`s_bias_code` 被钳在 [0,4095]（`wave_generator.c:140`），因此 `|bias| > DDS_Factor×3.3/2 ≈ 4.95` 会被静默削平；`MIN/MAX_BIAS` 只是接口校验，真正限制在码值端。
- **`bias` 实际以电压形式加到输出**（反相相加）：`s_bias_code = 2047.5 − bias·4095/(F·VREF) − DDS_Original`，硬件后端是反相放大，改符号前先确认硬件。
- **`DDS_SwapDac` 打开后波形走 DAC2、偏置走 DAC1**（`wave_generator.c:158/198`）：两条通道都配了 `T7_TRGO`（`Core/Src/dac.c:55/66`），用 `SetValue` 输出静态值不受触发影响。切换时必须走 `WaveGen_ApplyDacSwap`，不能只改 `UserParam`。
- **噪声 DMA 中断优先级 15，且优先级分组被置为全子优先级**（`HAL_NVIC_SetPriority(irq, 15, 0)`），在 FreeRTOS 下低于 `configMAX_SYSCALL_INTERRUPT_PRIORITY`，可以安全调用 HAL。不要在 `noise_fill` 里加浮点或 `%`（`wave_generator.c:515-516` 注释：会让中断耗时翻倍）。
- **`DMA1_Stream5/6_IRQHandler` 定在本文件**（`wave_generator.c:612/617`）：CubeMX 重新生成或在 `stm32f4xx_it.c` 补同名函数会导致多重定义。
- **静态波形时 DMA 中断必须关**（`wavegen_commit` 开头 `noise_dma_irq_disable`，`wave_generator.c:189`）：50 kHz、N=20 时半传输/完成中断会以 200k 次/秒空转，白占约 20 % CPU。
- **`WaveGen_Stop` 后输出通道处于高阻/保持**：`InitTask` 用 `WaveGen_DC(1000,0,0,0)` 先把输出归 0 V；校准模块退出也必须 `WaveGen_Stop`（`AWG_Calibrate.c:174` 注释：否则退出后仍挂着 1 V）。
- **锯齿/方波的分母保护**：`rise_div/fall_div` 至少 1、`breakpoint` 钳在 `[1, N-1]`（`wave_generator.c:257-264`），去掉会产生 NaN → `(uint16_t)NaN` 未定义码值。
- **指数波 `tau = N/8`**（`wave_generator.c:363/387`）：`exp(N/τ)=exp(8)≈2981`，N 再改也需保持 `N/τ` 不大，否则 `norm_factor` 溢出 float。
- **`WaveGen_Noise` 忽略 freq 参数**（`wave_generator.c:549`）：噪声带宽恒为 1 MHz/N=512 的组合，界面的频率值对噪声无效但界面仍可编辑。

## 六、待确认

- **实际触发率不是恒 1 MHz**：N 由误差最小化决定，触发 = 72e6/K。例如 50 kHz 时最优组合可能取 N=24、K=60 → 1.2 MHz，**超过 `TRIG_MAX_FREQ` 名义上限**；代码只有 `k ∈ [1,65536]` 的校验，`TRIG_MAX_FREQ` 实际只用于限 `n_max`。STM32F4 DAC 在 1.2 MHz 下的建立时间是否够，需要实测（未在代码中体现）。
- `WaveGen_CommonInit` 的 `k` 校验写的是 `k <= 65536`（`wave_generator.c:81/95`），但 16 位 ARR 最大只能 `65535`，`k=65536` 时 `ARR=(uint16_t)65535` 实际分频 65536，恰好正确；而 `tim->ARR = (uint16_t)(best_k - 1)` 对 65536 得 65535，语义一致，属巧合正确。
- `WaveGen_Square` 的 `duty_cycle < 0 || > 1` 判断（`wave_generator.c:228`）没有先钳位，界面层下限 1 % 保证不会触发；直接调用库函数时 duty=0 会得到全低电平（合法）而不是错误。
- 噪声的 `s_noise_lo/hi` 只随 amp_code 更新，**不随 bias 的码值变化做额外补偿**，强烈偏置 + 大幅值时下限可能被钳到 0，噪声均值偏移。
- `WaveGen_DC` 固定用 1000 Hz 走一遍 CommonInit，会顺带改写 TIM7 ARR 与 `s_cur_n`；如果刚设的波形频率要恢复，需要重新调用对应波形函数。
