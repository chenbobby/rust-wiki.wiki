[GPIO registers, STM32F303 Reference Manual](https://www.st.com/resource/en/reference_manual/dm00043574-stm32f303xb-c-d-e-stm32f303x6-8-stm32f328x8-stm32f358xc-stm32f398xe-advanced-arm-based-mcus-stmicroelectronics.pdf#page=237)

| Name | Long Name | Description |
|-|-|-|
| MODER | Mode Register | Configures the I/O mode for pins in a given port. Possible modes are "Input mode", "General purpose output mode", "Alternate function mode", and "Analog mode" |
| OTYPER | Output Type Register | Configures the I/O output type for pins in a given port. Possible output types are "Output push-pull" and "Output open-drain". |
| OSPEEDR | Output Speed Register | Configures the I/O output speed. Possible modes are "Low speed", "Medium speed", and "High speed".
| PUPDR | Pull-up/Pull-down Register | Configures the I/O pull-up or pull-down. |
| IDR | Input Data Register | Read-only bits that contain the input value for a given I/O port. |
| ODR | Output Data Register | Read-write bits for output on a given I/O port. Writing to an I/O port with ODR is _not_ atomic and requires separate read-modify-write operations (which may be interrupted or have data races). |
| BSRR | Bit Set/Reset Register | Write-only bits for output on a given I/O port. These write operations are atomic (i.e. does not involve separate read-modify-write operations). When using BSRR, you can elide overhead for concurrency protections and disabling interrupts. |
| ... | ... | ...more registers regarding configuration locks and alternate functions. |