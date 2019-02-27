Push-pull (CMOS), TTL, and open-collector are common technologies. 

In theory, TTL and open collector technologies could be built with the polarities reversed, so that PNP transistors are used instead of the more common NPN transistors. In practice, NPN is standard for TTL and open collector technologies, so reversed polarity is rarely used. 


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