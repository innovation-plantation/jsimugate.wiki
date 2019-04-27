Double click the ROM to change the program.
![image](https://user-images.githubusercontent.com/26174810/51708962-4bac9580-1fc9-11e9-9f61-0ace61448f99.png)

The program is in hexadecimal format.
Addresses are in square brackets. 
Data that follows will be placed at the address and in the addresses that follow.

For example,

`[f0] aBad deed cafe babe feed face dead beef`

places the 16 bytes 0xab,0xad,0xde,0xed,0xca,0xfe,0xba,0xbe,0xfe,0xed,0xfa,0xce,0xde,0xad,0xbe,0xef at address 0xF0 through 0xFF.

One implementation of ROM called Programmable Logic Array (PLA) uses an array of diodes as illustrated in the circuit below.

![image](https://user-images.githubusercontent.com/26174810/56844745-10806380-6851-11e9-857b-c0046a1baf57.png) 

The circuit below is equivalent, using three fewer diodes, but the same number of terms. In some cases, the number of terms can also be reduced, but not for this function.

![image](https://user-images.githubusercontent.com/26174810/56844861-2b53d780-6853-11e9-9a45-80e427d0db86.png)
