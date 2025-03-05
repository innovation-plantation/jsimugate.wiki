Push-pull (CMOS), TTL, and open-collector are common technologies. 

In theory, TTL and open collector technologies could be built with the polarities reversed, so that PNP transistors are used instead of the more common NPN transistors. In practice, NPN is standard for TTL and open collector technologies, so reversed polarity is rarely used. 


### TTL Level outputs 

Valid standard TTL Level outputs signals are either 0 (zero) or H (high). 0 is a strong signal and H is a weak signal.

#### Not Gate

A simple way to achieve these levels is using Resistor-Transistor-Logic (RTL). The output is pulled up by a resistor to make a H signal, 
and when a 0 signal is desired, it is shorted out to logic-ground (forced to 0). This is typically done with a transistor. When the input to the 
transistor is high, the strong 0 signal forces the weak H output to become 0. But when the input to the transistor is low, the transistor cuts
off the path from the 0 to the output, allowing it to be a weak H output.

![image](https://user-images.githubusercontent.com/26174810/95550577-d6ebdb80-09a4-11eb-9530-76130f3953eb.png)

#### Other logic gates

Nand and Nor gates can be produced by using additional transistors in series or parallel. It is possible to build any logic gate with nand gates.
Nor gates could a;sp be used to build any logic gate.

### Push-Pull Logic

An option to reverse the polarity of a group of transistors and pullup/pulldowns or voltage sources/grounds is available in the context menu by selecting and right-clicking a group of parts. When using PNP transistors together with NPN transistors, you can implement push-pull logic.

#### Not gate
Push-pull not gate:

![image](https://user-images.githubusercontent.com/26174810/53458672-27cedc00-39db-11e9-9c63-374bc2913718.png)

#### Multi-input gates:

When implementing a nand or nor gate, the path connecting the output to ground through transistors is similar to TTL, but in the place of the pullup resistor is another set of transistors to the power source through PNP transistors. The inputs to one level are in series, and the other in parallel.

##### Nor gate

Here is a nor gate implemented in push-pull logic:
![image](https://user-images.githubusercontent.com/26174810/53458801-8b590980-39db-11e9-8d29-e1f795bf75e8.png)

The nor gate above uses parallel NPN transistors on the left between the output and ground, so the output goes low if the base input of either NPN transistor or the other is high. Series PNP transistors on the right go between the output and the voltage source, so the output goes high if the base inputs of both PNP transistors are low.

##### Nand gate

Here is a nand gate in push-pull logic
![image](https://user-images.githubusercontent.com/26174810/53458937-0b7f6f00-39dc-11e9-9e07-9b4de041f4d1.png)

The nand gate above uses series NPN transistors on the left between the output and ground, so the output goes high if the base inputs of both NPN transistors are simultaneously high. Parallel PNP transistors on the right go between the output and the voltage source, so the output goes high if the base input of either PNP transistor or the other is low.

#### Designing a part using TTL

![image](https://github.com/user-attachments/assets/25348d43-115c-4f88-b0f2-bd6e4cca4043)

An XOR gate with two inputs is equivalent to (A AND NOT B) OR (B AND NOT A).

![image](https://github.com/user-attachments/assets/86488eed-04ab-46a7-9dc2-943d3e9facb6)

TTL is based on NAND and NOT gates, so DeMorgan is used for the conversion.

![image](https://github.com/user-attachments/assets/ef3ee7f4-9b2c-4bf3-9e95-12bd8073248f)

TTL logic builds each NAND or NOT gate with a pair of transistors.

![image](https://github.com/user-attachments/assets/6852e58f-3aab-42ef-a96e-f9877bffd7bd)

The finished circuit is a TTL technology implementation of the XOR gate.

Additional complexity such as "totem pole outputs" can be added to optimize circuits for speed and signal strength which are not applicable to simplified digital logic simulation.
