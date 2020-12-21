There is multiple "flavors" of `gdb`. In some cases, you may need to use the binary `gdb-multiarch` or `arm-none-eabi-gdb` for debugging programs for an ARM chip architecture.

---

`gdb $BINARY` will read in a program `$BINARY` and start the GDB shell.

---

`(gdb) target remote MEDIUM` is a GDB command that will connect to a remote device via a network connection or serial line.

For example:

- `(gdb) target remote 3333` will connect to a GDB server over TCP port `3333`.
- `(gdb) target remote /dev/ttya` will connect to a device that's mounted on the file path `/dev/ttya`.

---

`(gdb) load` is a GDB command that will flash the current GDB program to the remote device. `load` should be run after executing `target remote ...`.

After `(gdb) load`, the program will be stopped at its entry point.

---

`(gdb) layout src` is a GDB command that opens the GDB Text User Interface (TUI) and shows the source code's text.

`(gdb) tui disable` will close the GDB TUI.

---

`(gdb) layout asm` is a GDB command that opens the GDB TUI and shows the assembly code's text.

---


`(gdb) monitor COMMAND` is a GDB command that sends arbitrary commands to the remote "monitor". Such commands are target-specific.

For example, `(gdb) monitor reset halt` will send the commands `reset halt` to the remote device, which will restart the program and stop right before the entry point.