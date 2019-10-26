# Educational Microprocessor / Microcontroller Design

## v1.0
![image](https://user-images.githubusercontent.com/26174810/67061484-297d1980-f0fc-11e9-9a01-321971e4f4fc.png)

Only one instruction is supported: Output Immediate Byte (OUTI)

`0000 0000 iiii iiii`  **OUTI** *imm* (i = immediate byte data to be output)

Program execution starts at address 1. (Address 0 is reserved for future interrupt vector)

## V2.0
![image](https://user-images.githubusercontent.com/26174810/67529468-f84e9d00-f657-11e9-8e46-437065e0d2b0.png)

Address 0 contains interrupt vector.

## V3.0

![image](https://user-images.githubusercontent.com/26174810/67611812-b34e6780-f738-11e9-8364-d001431bd0ff.png)

`0000 0rrr`  **OUT** *reg*  (Outputs the value of the register)


