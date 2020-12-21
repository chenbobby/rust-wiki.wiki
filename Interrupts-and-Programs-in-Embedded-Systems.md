## Interrupts: responding to events

A microcontroller typically executes a single program that contains an infinite loop. The interesting parts of the program are triggered by __interrupts__, which are an abstraction for any events that occur in or around the microcontroller.

The following are some examples of interrupts:

- internal timer overflow
- completion of an analog to digital signal conversion by a peripheral
- a button being pressed on a peripheral
- receipt of data on a communication link

The program in a microcontroller uses an _interrupt system_ to suspend it's infinite loop and begin an _interrupt service routine_ (ISR) or "interrupt handler". After executing the ISR, the program will return to it's infinite loop.

## Programs: the single job

Microcontrollers contain on-chip program memory that is small and read-only. Depending on the device, the program memory is permanent (set by the hardware factory) or flashable (all-or-nothing writes).

Programs for microcontrollers are compiled into compact machine code on a separate device, and then flashed onto the microcontroller.