Or truth table 

| A  | B  | A or B |
| -- | -- |:--:|
| **0**  | **0**  | 0 |
| **0**  | **1**  | 1 |
| **1**  | **0**  | 1 |
| **1**  | **1**  | 1 |

If any of the inputs are **1**, the output is **1** (otherwise **0**).

An _or gate_ can be constructed from a _[[nor]] gate_ and a _[[not]] gate_.
![image](https://user-images.githubusercontent.com/26174810/52892935-6fcc4400-313b-11e9-8500-1d7dd7b965e0.png)

An _or_ gate is simpler than an _[[xor]]_ gate. 
* An _or_ gate,
    * Outputs 0 only if all inputs are 0 
    * Outputs 1 if any input is 1
    * Outputs 1 if it has only two inputs that are both 1
* for an _xor_ gate
    * Outputs 0 only if an even number of inputs are 1
    * Outputs 1 only if an odd number of inputs are 1
    * Outputs 0 if it has only two inputs that are both 1
