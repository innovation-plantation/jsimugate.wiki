# Sixteen-function Arithmetic and Logic Unit (ALU) 

There are 16 functions in the ALU as follows:

        FUNCTION( affects-carry flag? , function ) /// select bits

        CLR(true, (a, b) -> 0), ///////////// 0 0 0 0
        AND(false, (a, b) -> a & b), //////// 0 0 0 1
        XOR(false, (a, b) -> a ^ b), //////// 0 0 1 0
        OR(false, (a, b) -> a | b), ///////// 0 0 1 1

        ADD(true, (a, b) -> a + b), ///////// 0 1 0 0
        ADC(true, (a, b) -> a + b + 1), ///// 0 1 0 1
        SUB(true, (a, b) -> a - b), ///////// 0 1 1 0
        SBB(true, (a, b) -> a - b - 1), ///// 0 1 1 1

        SHL(true, (a, b) -> b << 1), //////// 0 0 0 0
        RLC(true, (a, b) -> (b << 1) | 1), // 0 0 0 1
        SHR(true, (a, b) -> b >> 1), //////// 0 0 1 0
        NOT(false, (a, b) -> ~b), /////////// 0 0 1 1

        INC(true, (a, b) -> b + 1), ///////// 0 1 0 0
        NEG(true, (a, b) -> -b), //////////// 0 1 0 1
        DEC(true, (a, b) -> b - 1), ///////// 0 1 1 0
        XFER(false, (a, b) -> b), /////////// 1 1 1 1

(These functions are for jSimuGate version 0.80 and higher)

***

The ALU function selection input bit pattern selects one of the following functions. 

In the case where fewer than 8 input bits and fewer than 8 output bits are shown, 
the pattern is repeated for 8 bits.

Note that this ALU does not have an internal carry bit, so if desired, a carry could be stored externally.

***

![image](https://user-images.githubusercontent.com/26174810/54952126-4c8a7680-4ee9-11e9-9d62-d00f710bcfdd.png)
CLR

***

![image](https://user-images.githubusercontent.com/26174810/54952191-704dbc80-4ee9-11e9-90dc-b816c26f8e72.png)
AND

***

![image](https://user-images.githubusercontent.com/26174810/54952229-8e1b2180-4ee9-11e9-96bb-870f23950e85.png)
XOR

***

![image](https://user-images.githubusercontent.com/26174810/54952255-a723d280-4ee9-11e9-9c7c-fd575ed9d876.png)
OR

***

![image](https://user-images.githubusercontent.com/26174810/53126594-90621880-3504-11e9-96b6-31a3d8485aca.png)
ADD

***

![image](https://user-images.githubusercontent.com/26174810/53126612-9c4dda80-3504-11e9-837e-36bb7aace989.png)
ADC

***

![image](https://user-images.githubusercontent.com/26174810/53126634-ab348d00-3504-11e9-9b64-9d283f0dda10.png)
SUB

***

![image](https://user-images.githubusercontent.com/26174810/53126654-b982a900-3504-11e9-9c15-25fc93d09b15.png)
SBB

***

![image](https://user-images.githubusercontent.com/26174810/54952318-ccb0dc00-4ee9-11e9-91bd-21586aed4e0a.png)
SHL

***

![image](https://user-images.githubusercontent.com/26174810/54952352-e2260600-4ee9-11e9-967f-7903e6582034.png)
RLC

***

![image](https://user-images.githubusercontent.com/26174810/54952391-f79b3000-4ee9-11e9-9226-985b8f6372b2.png)
SHR

***

![image](https://user-images.githubusercontent.com/26174810/54952424-0f72b400-4eea-11e9-9a78-95ea4416f0f8.png)
NOT

***

![image](https://user-images.githubusercontent.com/26174810/54470688-72c54f00-4750-11e9-9717-dcbf270c6033.png)
INC

***

![image](https://user-images.githubusercontent.com/26174810/54470705-a56f4780-4750-11e9-97c9-a771a9fc6831.png)
NEG

***

![image](https://user-images.githubusercontent.com/26174810/54470710-c041bc00-4750-11e9-9bea-0abdff504f9b.png)
DEC

***

![image](https://user-images.githubusercontent.com/26174810/54952469-2addbf00-4eea-11e9-8722-eb57f93873c2.png)
XFER