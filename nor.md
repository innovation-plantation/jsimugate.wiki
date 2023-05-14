Nor truth table 

| A  | B  | A nor B |
| -- | -- | :--: |
| **0**  | **0**  | 1 |
| **0**  | **1**  | 0 |
| **1**  | **0**  | 0 |
| **1**  | **1**  | 0 |

If any of the inputs are **1**, the output is **0** (otherwise **1**).

Any other gate, and ultimately any combinatorial logic circuit can be constructed entirely using _nor gates_. 

A _nor gate_ can be constructed using resistor-transistor logic (simplification of transistor-transistor logic), push-pull logic, or diode-transistor logic.

![image](https://user-images.githubusercontent.com/26174810/53381480-f68bd880-3914-11e9-89a4-df1e7f3e1ea6.png)

Symbol:

![image](https://github.com/innovation-plantation/jsimugate/assets/26174810/62bad94e-afbb-42f1-8ab0-0114c98bbdeb)

RTL Logic (TTL Levels):

![image](https://github.com/innovation-plantation/jsimugate/assets/26174810/667127a4-ceb0-4373-ac02-a8c451f84a4b)

Push-Pull Logic:

![image](https://github.com/innovation-plantation/jsimugate/assets/26174810/45d37beb-5bbb-42bf-90b3-4016c9672499)

Diode-Transistor Logic:

![image](https://github.com/innovation-plantation/jsimugate/assets/26174810/3a469257-cb42-4a7d-b52e-42ce2a80a6af)




A single-input nor gate is the same as a [[not]] gate.

An [[or]] gate can be constructed by adding a not gate to the output of a nor gate.