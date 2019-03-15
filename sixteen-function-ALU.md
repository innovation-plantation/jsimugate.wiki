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

These functions are for jSimuGate version 0.80 and above
Prior versions used a for the source of all single register operations instead of b.

Rationale for change: Uniformity. 
In case of instructions like SUB B, INC B, the same pin group can be used for B
***

Simplified ALU Function diagrams

***

![image](https://user-images.githubusercontent.com/26174810/53126495-598c0280-3504-11e9-9c4b-c38b49d0cf8d.png)
CLR

***

![image](https://user-images.githubusercontent.com/26174810/53126533-73c5e080-3504-11e9-9b0b-da8e58f763fe.png)
AND

***

![image](https://user-images.githubusercontent.com/26174810/53126563-80e2cf80-3504-11e9-9352-24f9d86b7cfb.png)
XOR

***

![image](https://user-images.githubusercontent.com/26174810/53127913-9e656880-3507-11e9-92c7-5a0691f967bf.png)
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

![image](https://user-images.githubusercontent.com/26174810/53126675-c8695b80-3504-11e9-87c5-0e06d876bda8.png)
SHL

***

![image](https://user-images.githubusercontent.com/26174810/53126693-d28b5a00-3504-11e9-9010-38e8e75233c1.png)
RLC

***

![image](https://user-images.githubusercontent.com/26174810/53126712-de771c00-3504-11e9-884e-afb6b70e2b63.png)
SHR

***

![image](https://user-images.githubusercontent.com/26174810/53126737-e9ca4780-3504-11e9-99bc-f6d95ec786e6.png)
NOT

***

![image](https://user-images.githubusercontent.com/26174810/53126763-f64ea000-3504-11e9-8ef2-bacf77e6feb7.png)
INC

***

![image](https://user-images.githubusercontent.com/26174810/53126781-01093500-3505-11e9-881d-93e3350b0df1.png)
NEG

***

![image](https://user-images.githubusercontent.com/26174810/53126795-0bc3ca00-3505-11e9-9569-760071f3671c.png)
DEC

***


![image](https://user-images.githubusercontent.com/26174810/53126821-154d3200-3505-11e9-9061-20b8f81336b7.png)
XFER