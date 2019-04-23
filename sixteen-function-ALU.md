# Sixteen-function Arithmetic and Logic Unit (ALU) 

There are 16 functions in the ALU as follows:

        FUNCTION_NAME( function_definition ) /// select bits

        CLR((a, b) -> 0), //////////// 0 0 0 0
        AND((a, b) -> a & b), //////// 0 0 0 1
        XOR((a, b) -> a ^ b), //////// 0 0 1 0
        OR((a, b) -> a | b), ///////// 0 0 1 1

        ADD((a, b) -> a + b), ///////// 0 1 0 0
        ADC((a, b) -> a + b + 1), ///// 0 1 0 1
        SUB((a, b) -> a - b), ///////// 0 1 1 0
        SBB((a, b) -> a - b - 1), ///// 0 1 1 1

        SHL((a, b) -> b << 1), //////// 0 0 0 0
        RLC((a, b) -> (b << 1) | 1), // 0 0 0 1
        SHR((a, b) -> b >> 1), //////// 0 0 1 0
        NOT((a, b) -> ~b), //////////// 0 0 1 1

        INC((a, b) -> b + 1), ///////// 0 1 0 0
        NEG((a, b) -> -b), //////////// 0 1 0 1
        DEC((a, b) -> b - 1), ///////// 0 1 1 0
        XFER((a, b) -> b), //////////// 1 1 1 1

(These functions are for jSimuGate version 0.80 and higher)
***

The ALU function selection input bit pattern selects one of the following functions. 

As of version 0.90, The carry bit is set to bit 8 (the bit above the msb of the output) of the result for all operations except XFER. 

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

![image](https://user-images.githubusercontent.com/26174810/56007484-95c22080-5c74-11e9-9aa4-216775e8114d.png)
ADC

***

![image](https://user-images.githubusercontent.com/26174810/53126634-ab348d00-3504-11e9-9b64-9d283f0dda10.png)
SUB

***

![image](https://user-images.githubusercontent.com/26174810/56007539-d1f58100-5c74-11e9-99fa-6aea1b41c7ca.png)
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