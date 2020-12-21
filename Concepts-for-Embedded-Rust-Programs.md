`#![no_std]` tells the compiler that the program will not use the `std` crate, which assumes an underlying OS. Instead, the program will use the `core` crate, which is a subset of the `std` crate.

---

`#![no_main]` tells the compiler that the program will not use the standard `main` entry point, which takes CLI arguments. A different entry point will need to be defined for the target microcontroller.

---

`cortex-m-rt` is a Rust crate the contains startup code (e.g. an entry point attribute) and a runtime for Cortex-M microcontrollers. Rust programs that use the entry point from `cortex-m-rt` require Cargo configuration that specifies the program's memory layout for the Cortex-M target device. If this Cargo configuration is not present, then the linking process may fail.