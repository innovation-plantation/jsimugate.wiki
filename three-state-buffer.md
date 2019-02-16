| D  | E  | out |
| -- | -- | :--: |
| **-**  | **0**  | Z |
| **0**  | **1**  | 0 |
| **1**  | **1**  | 1 |

A _three state buffer_ provides a means for virtually connecting and disconnecting an input from its output.

When the enable signal is **1**, a _three-state buffer_ outputs the same value as is input. Otherwise it outputs **Z**, or "floating" as if disconnected (also called high-impedance).

A _three state buffer_ can be constructed using _[[transistors]]_ and _[[not]] gates_.

![image](https://user-images.githubusercontent.com/26174810/52894485-2afdd880-314e-11e9-97a9-46d20b7eba76.png)
