# Standard std_logic Logic Values
std_logic defines 9 levels of logic, seven of which can be organized into a table according to their strength and value. These values are likely to be encountered often

| Color (value)    | Strong | Weak | No signal  |
| ---------------- |:------:|:----:|:----------:|
| Red (high)       | 1      | H    |            |
| Orange (unknown) | X      | W    | Z (purple) |
| Black (low)      | 0      | L    |            |

1 and 0 are the positive and negative voltages of power such as a battery or the red and black wires inside the cable of a USB device. For simple circuits, you could open up the cable of a dead USB mouse and use these two wires to power a circuit. The red wire is 5 volts higher than the black wire, which is arbitrarily chosen as the reference for zero volts and called  the ground. The red wire is the source.  

Red and black lines in simulation represent these voltage connections. Purple indicates a wire that is not connected to any signal. The value is "Z" meaning "not connected", also called "floating" or "high impedance"

![image](https://user-images.githubusercontent.com/26174810/52250890-198b1580-289e-11e9-81df-3e7ddce1f9a4.png)

To avoid damage to equipment, these two wires should not be connected directly. In simulation, the result is a strong unknown signal shown as a heavy orange colored line, but in reality, the circuit would stop functioning correctly either temporarily or permanently. 

![image](https://user-images.githubusercontent.com/26174810/52250356-8fda4880-289b-11e9-8fab-3976e3dfe930.png)

When a stronger and a weaker signal are connected together, the resulting signal is the stronger signal. Two signals of equal strength will result in an unknown value of the same strength, unless the two values are the same. (in that case, that same value is the resulting value) 
 
A pull-up resistor (for example, brown-black-red-gold code represents 1K value) can be used to weaken the signal from the voltage source from "1" to a weaker H (high) signal. 

![image](https://user-images.githubusercontent.com/26174810/52250419-ee072b80-289b-11e9-957f-1e19ca4172bb.png)

When connecting H to 0, the result is 0. This allows switching between high and low signals by opening and closing a switch to ground. TTL Logic uses a transistor controlled by another input to do the switching. 

L is like H except with reversed polarity. In other words, the pull-down resistor goes down to ground instead of up to the source voltage.

Two other signal values, cyan-colored "U" is for uninitialized values, and green colored "-" is for don't care values. 

![image](https://user-images.githubusercontent.com/26174810/52251196-aaaebc00-289f-11e9-841a-278c89f86ded.png)


"U" values are used to represent ROM locations that haven't been programmed, or volatile memory cells that have not yet been written since powerup.

"-" only appears when forced on input pins or if a majority gate is forced to have a tie after forcing an even number of inputs, but std_logic rules don't allow the signal to propagate to wires sith the '-' values. Instead, any connected wire value becomes 'X'.

## More than std_logic: Augmented std_logic values

In additional to std_logic values, I define my own weak set of signals for the purpose of designing Programmable Logic Array (PLA) circuits with weaker pulled down signals than the corresponding pull-up circuits (or vice-versa) organized as follows:

| Color (value)    | Strong | Weak | Weaker* | No signal  |
| ---------------- |:------:|:----:|:-------:|:----------:|
| Red (high)       | 1      | H    | Y       |            |
| Orange (unknown) | X      | W    | M       | Z (purple) |
| Black (low)      | 0      | L    | N       |            |

*Weaker signals are non-standard (**Y**es, **M**aybe, **N**o)

![image](https://user-images.githubusercontent.com/26174810/52251096-412ead80-289f-11e9-96de-32d45c8e4ffe.png)

***
std_logic is defined by the IEEE 1164 standard, which was standardized by the IEEE
(Institute of Electrical and Electronics Engineers) for the support of VHDL
(VHSIC (Very High Speed Integrated Circuit) Hardware Description Language).
