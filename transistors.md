Transistors come in two flavors: 
* NPN 
    * The arrow (emitter) points outward from the base
    * "Not Pointing iN"
    * (NPN actually means Negative, Positive, Negative) 
* PNP 
    * The arrow (emitter) points inward toward the base
    * "Proudly iN Pointing"
    * (PNP actually means Positive, Negative, Positive)

The pin with the arrow is called the emitter, the pin in the middle is the base, and the other pin, which we use as the output pin is the collector. 

![image](https://user-images.githubusercontent.com/26174810/51784118-56aa1780-20e8-11e9-988f-b6fac91d90b2.png)

In simulation, the arrow is colored according to the signals on the base and emitter pins. If the arrowhead is black and the tail of the arrow is red, then the collector acts as if it is connected directly to the emitter as shown above.  

![image](https://user-images.githubusercontent.com/26174810/51784019-f6ff3c80-20e6-11e9-9877-e2b3f6307d3e.png)

Otherwise, the collector acts as if it is disconnected, as indicated by the purple color within the circle, representing
"Z" (not-connected) signal on the collector leg.
![image](https://user-images.githubusercontent.com/26174810/51784201-53fbf200-20e9-11e9-9900-fe36ebfa191f.png)

Transistors can be used to construct [[nand]] gates, [[nor]] gates, and [[not]] gates, which can be used to construct other gates and ultimately all logic combinatorial logic circuits.

Transistor-Transistor Logic [[TTL]] makes use of multiple-emitter transistors. They behave roughly as if all of their bases and collectors were tied together, so that in a TTL NPN nand gate, the output is high if any of the emitter inputs is low. 

![image](https://github.com/user-attachments/assets/98c32da0-27ce-4d84-9e33-9b3a5cd76b9a)

The output is low if all of the inputs are high.

![image](https://github.com/user-attachments/assets/9071c996-7708-42c6-9d54-b8d264bc648a)

In TTL, the collector of the input stage transistor feeds into the base of the output stage transistor.

In RTL, the transistor has a resistor connected to the base input. In a real circuit, a 10K value resistor could be used there to protect the base from strong signals.  The color code for 10K resistor is brown-black-orange-gold. 2N3904 is a NPN switching transistor that could be used. 2N3906 is the corresponding PNP switching transistor. These transistors commonly come in packages that have a round side and a flat side. With the round side down and the pins pointing toward you, the leftmost pin is the emitter, the middle pin is the base, and the rightmost pin is the collector.