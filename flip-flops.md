The simplest level-triggered flip-flop is constructed with two [[nor]] gates wired as shown. When R and S both off, the output Q remains the same value as when one of the input values was last on. When S is on, the output Q becomes set (on). When R is on, the output Q becomes reset (off). R and S are not normally both on simultaneously. 

| R | S | Q<sup>next</sup> |
| :--: | :--: | :--: | 
| **0** | **0** | Q<sup>prev</sup> |
| **0** | **1** | 1 |
| **1** | **0** | 0 |

