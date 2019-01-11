# Sixteen-function Arithmetic and Logic Unit (ALU)

There are 16 functions in the ALU as follows:

        FUNCTION( affects-carry flag? , function ) /// select bits

        CLR(true, (a, b) -> 0), ///////////// 0 0 0 0
        AND(false, (a, b) -> a & b), //////// 0 0 0 1
        XOR(false, (a, b) -> a ^ b), //////// 0 0 1 0
        OR(false, (a, b) -> a | b), ///////// 0 0 1 1,

        ADD(true, (a, b) -> a + b), ///////// 0 1 0 0
        ADC(true, (a, b) -> a + b + 1), ///// 0 1 0 1
        SUB(true, (a, b) -> a - b), ///////// 0 1 1 0
        SBB(true, (a, b) -> a - b - 1), ///// 0 1 1 1

        SHL(true, (a, b) -> a << 1), //////// 0 0 0 0
        RLC(true, (a, b) -> (a << 1) | 1), // 0 0 0 1
        SHR(true, (a, b) -> a >> 1), //////// 0 0 1 0
        NOT(false, (a, b) -> ~a), /////////// 0 0 1 1

        INC(true, (a, b) -> a + 1), ///////// 0 1 0 0
        NEG(true, (a, b) -> -a), //////////// 0 1 0 1
        DEC(true, (a, b) -> a - 1), ///////// 0 1 1 0
        XFER(false, (a, b) -> a), /////////// 1 1 1 1