![image](https://user-images.githubusercontent.com/26174810/53131009-c3f67000-350f-11e9-861e-77198f46c33e.png)

The simplest level-triggered flip-flop is constructed with two [[nor]] gates wired as shown. 

![image](https://user-images.githubusercontent.com/26174810/53131596-4c294500-3511-11e9-8a0a-10e3c0f46db5.png)

or rearranged like this.

![image](https://user-images.githubusercontent.com/26174810/53131026-d1abf580-350f-11e9-812e-60cf8e23d4d8.png)

When R and S both off, the output Q remains the same value as when one of the input values was last on. When S is on, the output Q becomes set (on). When R is on, the output Q becomes reset (off). R and S are not normally both on simultaneously. 

| R | S | Q<sup>next</sup> |
| :--: | :--: | :--: | 
| **0** | **0** | Q<sup>prev</sup> |
| **0** | **1** | 1 |
| **1** | **0** | 0 |

The difference between an RS flip flop and a SR flip flop is that when both R and S are on simultaneously, the output Q of the RS flip-flop is reset, while the output Q of the SR flip-flop is set. Since it is unusual for R and S to both be on simultaneously, either RS or SR flip-flops can normally be  substituted for one another.  

A level triggered RS flip-flop can be constructed using nand gates. This can be done by essentially performing DeMorgan's theorem to convert each gate.

![image](https://user-images.githubusercontent.com/26174810/53131058-e6888900-350f-11e9-9f26-500b2daea25c.png)

More advanced flip-flops can be made from level-triggered RS or SR flip-flops. The most notable variations are D flip-flops (used for capturing the value of a bit), and edge-triggered flip-flops (used for capturing data at the transition of a clock/control signal).  

See [[level triggered D flip flops]] and [[[edge triggered D flip flops]]