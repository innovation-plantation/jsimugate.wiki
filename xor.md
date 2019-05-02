Xor truth table 

| A  | B  | A xor B |
| -- | -- | :--: |
| **0**  | **0**  | 0 |
| **0**  | **1**  | 1 |
| **1**  | **0**  | 1 |
| **1**  | **1**  | 0 |

An _xor gate_ is also called an odd parity gate because if the number of inputs that are **1** is odd, the output is **1** (otherwise **0**).

An _xor gate_ can be constructed from other gates such as _[[and]] gates_, _[[or]] gates_, and _[[not]] gates_ (shown as bubbles at inputs).

![image](https://user-images.githubusercontent.com/26174810/52893204-08fc5a00-313e-11e9-8e7a-3c204685729a.png)

The function _A xor B_ is equal to _(A and not B) or (B and not A)_. 

Since an xor gate determines if an odd number of bits are 1, it is useful for constructing an [[adder]].