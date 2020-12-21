`#![no_std]` tells the compiler that the program will not use the `std` crate, which assumes an underlying OS. Instead, the program will use the `core` crate, which is a subset of the `std` crate.

`#![no_main]` tells the compiler that the program will not use the standard `main` entry point, which takes CLI arguments. A different entry point will need to be defined for the target microcontroller.