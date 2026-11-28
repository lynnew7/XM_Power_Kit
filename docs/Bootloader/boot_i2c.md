# boot_i2c（boot_i2c.c）

> 组件文档 | 代码行数：78 | 最后核对：`bd51f29`

## 一、总作用

bootloader 里唯一的传感器通路：用**先发地址、看有没有应答**的方式，确认板上的三个 I2C 器件在不在。"在不在"比"读数对不对"更合适——bootloader 不该改任何器件状态。
它只为 [boot_selftest](boot_selftest.md) 的第 5 项服务：应答 3/3 就认为总线与器件都在。除此之外 bootloader 不读电压、电流、温度。

## 二、对外接口

| 符号 | 类型 | 声明位置 | 说明 |
|---|---|---|---|
| `Boot_I2c_Init` | 函数 | `Inc/boot.h:310` | 配 I2C1（PB6/PB7）与 I2C3（PC9/PA8）为 400kHz 主机 |
| `Boot_I2c_Probe` | 函数 | `Inc/boot.h:311` | 依次探测三个器件，返回**应答个数**（0~3） |
| `I2C1_ADDR_INA226` 等三个宏 | 宏 | `boot_i2c.c:14-16` | 0x80 / 0x90 / 0xC0，均为**左移一位后的 8 位地址** |

器件与总线的对应：INA226（功率监测）在 I2C1、地址 0x80；TMP102（温度）在 I2C1、地址 0x90；MCP4725（DAC）在 I2C3、地址 0xC0。

## 三、函数表

| 函数 | 位置 | 作用 |
|---|---|---|
| `static void i2c_config(I2C_HandleTypeDef *dev, I2C_TypeDef *instance)` | `boot_i2c.c:19` | 填句柄：`ClockSpeed=400000`、`DutyCycle=I2C_DUTYCYCLE_2`、7 位地址、双地址禁用，然后 `HAL_I2C_Init` |
| `void Boot_I2c_Init(void)` | `boot_i2c.c:34` | 依次使能 GPIOB/GPIOA/GPIOC 与 I2C1/I2C3 时钟 → 把 PB6/PB7/PC9/PA8 配为 **AF4 + 开漏**（`Boot_Gpio_Setup` 只配推挽，所以这里**手动补写 `OTYPER`**）→ 配置两个 I2C 外设 |
| `uint32_t Boot_I2c_Probe(void)` | `boot_i2c.c:60` | 对三个地址调 `HAL_I2C_IsDeviceReady(&dev, addr, 2, 20)`，每成功一次计数加一，返回计数 |

## 四、依赖关系

- 依赖：`stm32f4xx_hal_i2c`、直接寄存器访问 GPIO、[boot_main](boot_main.md) 里 `Boot_Gpio_Setup` 的引脚配置写法
- 被依赖：[boot_selftest](boot_selftest.md) 第 5 项（先 `Boot_I2c_Init` 再 `Boot_I2c_Probe`）

## 五、约束与陷阱

- **这里的引脚必须配成开漏**（`boot_i2c.c:38-53`）：I2C 总线是开漏结构，若误用推挽，从机会在 SDA 拉低时与主机"对推"，表现为总线锁死甚至烧引脚。[boot_main](boot_main.md) 的 `Boot_Gpio_Setup` 只给推挽输出，所以本文件单独补写了 `OTYPER`，改共用工具函数时不要顺手删掉这段补丁。
- **探测结果是"计数"而不是"布尔"**：少一个器件仍然返回 2，自检页会显示 "2/3" 并标红。这个设计让现场能一眼看出"哪个坏"——少的是 DAC、温度还是功率计，由上位机/固件版本另外区分，bootloader 只报个数。
- **`HAL_I2C_IsDeviceReady` 会占用最长 2×20ms**：三个器件全失败时自检要多花约 120ms。bootloader 在维护模式下无所谓，但如果以后把自检挪到"每次上电都跑"，要重估这 8 秒倒计时的余量。
- **器件缺失不算致命**：器件探测失败只让自检项变红，`Boot_SelfTest_AllOk` 为假，但**不影响跳转应用**（决策在 [boot_main](boot_main.md)）。这点常被误解，注意区分"自检不过"与"不许升级"。
- **总线无上拉或上拉缺失时探测会静默全失败**：HAL 只当作"无应答"，不会报总线错误，因此"0/3"既可能是器件没焊，也可能是上拉电阻没装或 AF4 没配。排查顺序：先量 SDA/SCL 静态电平（应为高），再看复用配置，最后才怀疑器件。
- **不做总线恢复**：若从机把 SDA 拉死（掉电中途等），HAL 的 `IsDeviceReady` 只会超时返回。这里没有发 9 个时钟的解锁逻辑，重启上电即可恢复。

## 六、待确认

- MCP4725 在 I2C3 上、INA226/TMP102 在 I2C1 上的分配与实际 PCB 原理图是否一致（代码注释与 PCB 版本的对应关系未在仓库内提供依据）。
- `boot_i2c.c:38-53` 中 PA8 同时是 MCO1 的默认复用脚；若板上有 `MCO` 输出需求（例如给别人提供时钟），需要复查这两处是否冲突。
- 400kHz 是 HAL 按 PCLK1=42MHz 算出来的标准模式快速档；若将来把 `HSE` 改成别的频率，需确认 `HAL_I2C_Init` 得到的实际速率仍在器件规格内。
