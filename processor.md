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

Sample code:

```
;;; SAMPLE PROGRAM 
;;;
;;; This is a sample program for the not-so-general-purpose
;;; processor (runs on version V3.0)
;;;
;;; Continuously output a repeating series of characters 
;;; like /\/\/\/\/\/...
;;; In the event that a key is pressed, it will be
;;; read by the ISR and displayed to the output device.
  
ORIGIN 0
IVECT:                         ; interrupt vector
[00] 40       SVC_KBD
MAIN:                          ; main program entry point
[01]  31      EI               ; enable interrupts
[02]  41 2f   LDIMM R1, '/'    ; first character to output
[04]  42 5c   LDIMM R2, '\'    ; second character to output
[06]  40 08   LDIMM R0, LOOP   ; top of loop 
LOOP:
[08]  01      OUT R1           ; output first character
[09]  02      OUT R2           ; output second character
[0A]  20      JMP [R0]         ; loop back to output first 
                               ;         character again
ORIGIN 40
SVC_KBD:
[40]  13      IN R3            ; character is ready, 
                               ;         read it from the keyboard
[41]  03      OUT R3           ; output the character
[42]  31      EI               ; re-enable interrupts (active after 
                               ;         next instruction)
[43]  27      JMP R7           ; return from interrupt       
```

## V4.0 
* Add an ALU with instructions to do each of the supported operations.
  * Use the MSB of the instruction to identify as ALU instruction 
  * You can implement it as a single byte or double-byte instruction
  * Design trade-offs to consider
    * Longer instruction specifying more source/destination registers
    * Shorter instruction with some implied registers
  * if you choose to implement a two-byte instruction, save the second byte into an extended instruction register. 
  * Read a register, latch it to a latch before the ALU's A input
  * Read another register, latch it to a latch before the ALU's B input
  * Enable the output of the ALU back to the data bus with a 3-state buffer 
  * Latch the result to the destination register
  * Remember to control the register-file's register-select lines throughout the process
    * to switch between registers being read as the steps of the instruction progress
    * to pick which register to use for writing 
* Add a flip flop external to the ALU to keep track of the carry flag for use after the instruction completes
* and feed it back into the ALU as appropriate
(this ALU being entirely combinatorial has no internal carry flag storage)
  * for example,
    * the ADD instruction should feed zero into the ALU carry in bit
    * THE ADC instruction should feed the carry from the carry flip flop into the ALU carry in bit

One possible implementation is this:

![image](https://user-images.githubusercontent.com/26174810/68509602-6331d380-0215-11ea-9cb2-ec640727e3b4.png)

Here R0 serves as the accumulator. So the ADD R2 instruction, for example, will add R2 to R0.

This example also implements a move instruction that moves from the accumulator to another register. 

The supported opcodes in this example are:

`0000 0rrr`  **OUT** *reg*  (Outputs the value of the register to the display)

`0001 0rrr`  **IN** *reg*  (Inputs the value of the register from the keyboard)

`0010 0rrr`  **JMPR** *reg*  (Jumps to the address contained in register)

`0011 0000`  **DI**  (Disable Interrupt after next instruction)

`0011 0001`  **EI**  (Enable Interrupt after next instruction)

`0100 0rrr dddd dddd`  **LDIMM** *reg*, *data*  (Loads immediate data byte into register)

`0111 0rrr`  **MOV** *reg*  (Moves the accumulator to the specified general purpose register)

`1111 1rrr`  **XFER** *reg*  (Transfers the specified general purpose register to the accumulator) 

`1000 0000`  **CLR**  (Update the accumulator with R<sub>0</sub> &larr; 0)

`1000 1rrr`  **AND** *reg*  (Update the accumulator with R<sub>0</sub> &larr; R<sub>0</sub> AND R<sub>*r*</sub>)

`1001 0rrr`  **XOR** *reg*  (Update the accumulator with R<sub>0</sub> &larr; R<sub>0</sub> XOR R<sub>*r*</sub>)

`1001 1rrr`  **OR** *reg*  (Update the accumulator with R<sub>0</sub> &larr; R<sub>0</sub> OR R<sub>*r*</sub>)

`1010 0rrr`  **ADD** *reg*  (Update the accumulator with R<sub>0</sub> &larr; R<sub>0</sub> + R<sub>*r*</sub>)

`1010 1rrr`  **ADC** *reg*  (Update the accumulator with R<sub>0</sub> &larr; R<sub>0</sub> + R<sub>*r*</sub> + Carry)

`1011 0rrr`  **SUB** *reg*  (Update the accumulator with R<sub>0</sub> &larr; R<sub>0</sub> - R<sub>*r*</sub>)

`1011 1rrr`  **SBB** *reg*  (Update the accumulator with R<sub>0</sub> &larr; R<sub>0</sub> - R<sub>*r*</sub> - Carry)

`1100 0000`  **SHL** (Shift the accumulator bits left, doubling its value)

`1100 1000`  **RLC** (Rotate the accumulator bits right through the carry bit)

`1101 0000`  **SHR** (Shift the accumulator bits right, halving its value)

`1101 1000`  **NOT** (Invert the accumulator bits)

`1110 0000`  **INC** (Increment the accumulator)

`1110 1000`  **NEG** (Negate the accumulator)

`1111 0000`  **DEC** (Decrement the accumulator)


## V5.0
* Create conditional jump instructions to jump if carry flag is set or if ALU result is zero. 
* Split address space to RAM and ROM, and implement LOAD/STORE instructions
  * Use the msb of the address to select between ROM and RAM
    * if 0: use ROM
    * if 1: use RAM
    * The ROM needs to have one fewer input pins for address.
    * If reading and that msb bit is set, read from RAM instead
* Plan carefully how to allocate opcodes for these operations from the few unassigned opcodes that remain

![image](https://user-images.githubusercontent.com/26174810/68714882-dc4a6700-0544-11ea-9c85-b743064e2624.png)

Possible load and store instructions:

`0101 0rrr`  **STO** *reg* (Store the value of R0 to the address designated by the specified register)

`0101 1rrr`  **LOAD** *reg*  (Load the value of R0 from the address)

(Another possibility is to implement a 16-bit version of the instruction, where the address is in the specified as an immediate operand, and the data is the specified register's contents.)

To implement the load instruction, 
* decode 101 as LDST
* decode LDST AND FN0 as LOAD
* on the DECODE phase, read the specified register R
  * Activate the READ line of the register file (to the data bus)
* On the EX0 phase
  * latch that value (from the data bus) to a latch
  * enable that latched value onto the address bus
  * select the accumulator register R0 in the register file for writing
  * read from the memory (to the data bus)
* On the EX1 phase, write to register file.
  * Activate the write line of the register file
  * that writes data from the data bus to the selected register R0

To implement the store instruction, 
* 101 should already be decoded as as LDST
* decode LDST AND NOT FN0 as STO
* on the DECODE phase, read the specified register R
  * Activate the READ line of the register file (to the data bus)
* On the EX0 phase
  * latch that value (from the data bus) to a latch
  * enable that latched value onto the address bus
  * select the accumulator register R0 in the register file for reading
  * read from the register file (to the data bus)
* On the EX1 phase, write to register file.
  * Activate the write line of the memory 
  * that writes data from the data bus to the selected address in memory


 Possible jump instructions: 

`0110 0rrr`  **JZ** *reg*  (Jump to the address if the ALU result is zero)

`0110 1rrr`  **JC** *reg*  (Jump to the address if the carry flag is set)

To implement conditional jump instructions, see how the unconditional jump was implemented, and also jump if it is a conditional jump and the condition is met. 
