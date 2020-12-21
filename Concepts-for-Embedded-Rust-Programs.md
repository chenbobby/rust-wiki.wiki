`#![no_std]` tells the compiler that the program will not use the `std` crate, which assumes an underlying OS. Instead, the program will use the `core` crate, which is a subset of the `std` crate.

---

`#![no_main]` tells the compiler that the program will not use the standard `main` entry point, which takes CLI arguments. A different entry point will need to be defined for the target microcontroller.

---

`cortex-m-rt` is a Rust crate the contains startup code (e.g. an entry point attribute) and a runtime for Cortex-M microcontrollers. Rust programs that use the entry point from `cortex-m-rt` require Cargo configuration that specifies the program's memory layout for the Cortex-M target device. If this Cargo configuration is not present, then the linking process may fail.

---

Writing to registers is how microcontroller programs interface with peripherals. Some people may say that _this is the embodiment of side effects_.

Consider an example where a program writes to a register twice, once with the value `1` and then with the value `2`. The Rust compiler may optimize your code in `release` mode, and only produce assembly instructions to write the value `2`. This is not the intended behavior because we are relying on side effects.

To overcome these optimizations while still using optimizations from the Rust compiler, you should use "volatile" operations. These can be found in the crate `core::ptr`.

---

Writing to specific memory locations is error-prone, so there are Rust crates that expose the register blocks of peripherals in a safe API. For the F3 board, this is provided through the crate `f3::stm32f30x_hal`. HAL means _hardware abstraction layer_.