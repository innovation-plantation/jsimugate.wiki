Not truth table

| A | not A |
| -- |:--:|
| **0** | 1 |
| **1** | 0 |

The output of a _not gate_ (also called an _inverter_) is the opposite value of its input.

A not gate can be built using a single transistor with resistor-transistor logic (simplification of transistor-transistor logic), or with two transistors using push-pull logic.

![image](https://user-images.githubusercontent.com/26174810/52894314-7ebaf280-314b-11e9-9e0e-de40cb125a93.png)

For TTL logic, [[nand]] or [[nor]] gates can be created by adding additional transistors in series or parallel. 

For push-pull logic, add NPN transistors in series to ground and PNP in parallel to voltage to create a [[nand]] gate.  (You can also create a [[nor]] gate, mutatus mutandus) 

For diode-transistor logic, you can convert the TTL not gate to a [[nand]] gate by adding diodes where current flows in the reverse direction of the signal only. (You can also create a [[nor]] gate, mutatus mutandus)

Often bubbles are added to parts to indicate inverted inputs or outputs, as if a _not_ gate were inserted at that point.