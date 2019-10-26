# Educational Microprocessor / Microcontroller Design

## v1.0
![image](https://user-images.githubusercontent.com/26174810/67061484-297d1980-f0fc-11e9-9a01-321971e4f4fc.png)

Only one instruction is supported: Output Immediate Byte (OUTI)

`0000 0000 iiii iiii`  **OUTI** *imm* (i = immediate byte data to be output)

Program execution starts at address 1. (Address 0 is reserved for future interrupt vector)

## V2.0
![image](https://user-images.githubusercontent.com/26174810/67529468-f84e9d00-f657-11e9-8e46-437065e0d2b0.png)

`0000 0000 iiii iiii`  **OUTI** *imm* (i = immediate byte data to be output)

Address 0 contains interrupt vector. Processor begins execution at address 1 upon reset. Interrupt return address is saved into register 7.

## V3.0

![image](https://user-images.githubusercontent.com/26174810/67612235-94ea6b00-f73c-11e9-9d1b-bc985f68b01c.png)

`0000 0rrr`  **OUT** *reg*  (Outputs the value of the register to the display)

`0001 0rrr`  **IN** *reg*  (Inputs the value of the register from the keyboard)

`0010 0rrr`  **JMPR** *reg*  (Jumps to the address contained in register)

`0011 0000`  **DI**  (Disable Interrupt after next instruction)

`0011 0001`  **EI**  (Enable Interrupt after next instruction)

`0100 0rrr dddd dddd`  **LDIMM** *reg*, *data*  (Loads immediate data byte into register)


* A keypress on the keyboard causes an interrupt request until read.

* Interrupts cause further interrupts to be disabled.

* Address 0 contains interrupt jump vector.

* The processor begins executing at address 1 after reset.