Majority gate truth table 

| A  | B  | C  | Maj( A,B,C ) |
| -- | -- | -- | ------------ |
| 0  | 0  | 0  | 0 |
| 0  | 0  | 1  | 0 |
| 0  | 1  | 0  | 0 |
| 0  | 1  | 1  | 1 |
| 1  | 0  | 0  | 0 |
| 1  | 0  | 1  | 1 |
| 1  | 1  | 0  | 1 |
| 1  | 1  | 1  | 1 |

A _majority gate_ can be constructed from _[[and]] gates_ and _[[or]] gates_.  To simulate a majority gate, increase the number of inputs of a [[not]] gate or a [[buffer]].

![image](https://user-images.githubusercontent.com/26174810/52892968-c6d21900-313b-11e9-904f-b2957ced5ab1.png)

Majority gates in combination with xor gates are useful for constructing an [[adder]].