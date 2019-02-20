![image](https://user-images.githubusercontent.com/26174810/53132053-93fc9c00-3512-11e9-9d84-88001e75f336.png)


Positive edge triggered D flip flop

| D | CLK | Q<sup>next</sup> |
| :--: | :--: | :--: |
| **0** | **↑** | 0 |
| **1** | **↑** | 1 |
| **-** | **not changing** | Q<sup>prev</sup> |


(A negative edge triggered D flip flop has the same truth-table except that 
↑ is replaced with ↓)

An edge-triggered flip-flop only updates its output on the designated rising or falling edge of the clock. If it updates as the clock goes from low to high, then it is called a positive edge triggered flip flop. If it updates as the clock goes from high to low, then it is called negative edge triggered. 

A positive edge trigger clock input is shown with a "^" mark on the part's block diagram. A negative edge trigger clock input is shown with the same mark, but with an inverted input pin (shown as a bubble).

An edge triggered D flip flop can be constructed from two [[level triggered D flip flops]] in a master-slave configuration.

![image](https://user-images.githubusercontent.com/26174810/53132075-a1198b00-3512-11e9-878d-6eabbca56af4.png)

The first (master) flip-flop allows data to pass as long as the clock is on. The second (slave) flip-flop allows that data to pass through it when the clock is off, at which point in time the master stops changing its input. 
 
In this manner, data on the output only changes at the time when the clock  rises from 0 to 1.