The simplest level-triggered flip-flop is constructed with two [[nor]] gates wired as shown. 


When R and S both off, the output Q remains the same value as when one of the input values was last on. When S is on, the output Q becomes set (on). When R is on, the output Q becomes reset (off). R and S are not normally both on simultaneously. 

| R | S | Q<sup>next</sup> |
| :--: | :--: | :--: | 
| **0** | **0** | Q<sup>prev</sup> |
| **0** | **1** | 1 |
| **1** | **0** | 0 |

The difference between an RS flip flop and a SR flip flop is that when both R and S are on simultaneously, the output Q of the RS flip-flop is reset, while the output Q of the SR flip-flop is set. Since it is unusual for R and S to both be on simultaneously, either RS or SR flip-flops can normally be used as a substituted for one another.  