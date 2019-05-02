# Educational Microprocessor / Microcontroller Design

## v0 
Step through ROM using a counter for the address, with hexadecimal displays on the buses.
![image](https://user-images.githubusercontent.com/26174810/57001570-19c14700-6b55-11e9-982a-a983fd1e4ee8.png)

## v1
Adding a clock and single-step capability

![image](https://user-images.githubusercontent.com/26174810/57001585-28a7f980-6b55-11e9-892d-69d6aa15fca5.png)

## v2
Multiple stages or phases added to each instruction will allow several steps per instruction.

![image](https://user-images.githubusercontent.com/26174810/57001589-3198cb00-6b55-11e9-9779-d0b10d81f8a4.png)

## v3
Jump instruction: opcode 1100 0011 followed by Little Endian target address. 
* c3 00 00 means jump to address zero. 

![image](https://user-images.githubusercontent.com/26174810/57001602-44ab9b00-6b55-11e9-8473-698a30b6b3e1.png)

## v4
Move immediate and out instructions. 
* 11110rrr followed by a byte of immediate data. f0 41 moves value 41 into register 0
* 10110rrr outputs the value of the register  

![image](https://user-images.githubusercontent.com/26174810/57001607-4f663000-6b55-11e9-96d7-f14c5b5493e8.png)

## v5
ALU instructions
* ffff1rrr performs function ffff with register rrr
* Only uses register rrr at this point
    * INC r7 increments register 7
    * SUB r7 subtracts register 7 from register 7
* TODO: implied register for binary operations

![image](https://user-images.githubusercontent.com/26174810/57001616-5a20c500-6b55-11e9-8518-f2490e48b4d2.png)

## v6
Register 0 is used as an implied operand register when performing binary ALU operations

![image](https://user-images.githubusercontent.com/26174810/57001623-6573f080-6b55-11e9-84ab-ece4948dfe6f.png)

## v7
[to be added]

## v8

## v9

## v10
