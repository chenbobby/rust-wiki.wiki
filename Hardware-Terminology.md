__ARM Holdings__ is a company that designs chips and sells licenses for these designs to manufacturers.

---

__Cortex-M__ is a family of ARM designs. The _Cortex-M0_ is chip design for low cost and low power usage, while the _Cortex-M7_ is a chip design with more features and performance, but has higher costs.

---

__ARM instruction sets__ are a set of assembly instructions that can be executed by chips with ARM designs. Instruction sets are supersets and subsets of each other.

---

__ST Microelectronics__ is a company that manufactures microcontrollers.

---

__Serial Wire Debug__ (SWD) is a protocol for connecting to and debugging ARM microcontrollers, such as those in the Cortex-M design family. Another debugging is JTAG, which can be used for non-ARM chips.

---

__ST-LINK__ is a part of the STM32F3xx board that is used for debugging. It acts a proxy between USB connections to the main STM32F3xx microcontroller.

---

__OpenOCD__ (Open On-Chip Debugger) is software that is used to debug microcontrollers that expose a debugging protocol like SWD or JTAG. Along with debugging, OpenOCD can flash programs onto a chip's program memory. When starting up OpenOCD, you may need to specify the expected target chip (e.g. STM32F3xx) and the USB proxy (e.g. ST-LINK).

OpenOCD provides a GDB server. You can use the OpenOCD GDB server to debug microcontroller programs by opening another terminal, starting the GDB shell, and connecting to the server.

---

__Instrumentation Trace Macrocell__ (ITM) is a communication protocol (on top of SWD) that can used to send messages from the microcontroller to the debugging host. This communication is _one-way_.

ITM uses frames, similar to Ethernet frames. Each frame has a header and variable length payload. OpenOCD can receive frames and write them to files without parsing. `itmdump` is a tool for parsing the contents of raw ITM data.

---

A __register__ is a specific memory location on a microcontroller that is used to interface with peripherals.

One type of peripheral is _General Purpose I/O_ (GPIO). A register may map to a set of GPIO _pins_. GPIO pins are usually grouped into _ports_, which 16 pins in each port.

A __register block__ is a contiguous block of registers. Each peripheral usually has an associated register block.
