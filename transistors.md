Transistors come in two flavors: NPN (arrow pointing outward) and PNP (arrow pointing inward). The pin with the arrow is called the emitter, the pin in the middle is the base, and the other pin, which we use as the output pin is the collector. 

![image](https://user-images.githubusercontent.com/26174810/51784118-56aa1780-20e8-11e9-988f-b6fac91d90b2.png)

In simulation, the arrow is colored according to the signals on the base and emitter pins. If the arrowhead is black and the tail of the arrow is red, then the collector acts as if it is connected directly to the emitter as shown above.  

![image](https://user-images.githubusercontent.com/26174810/51784019-f6ff3c80-20e6-11e9-9877-e2b3f6307d3e.png)

Otherwise, the collector acts as if it is disconnected, as indicated by the purple color within the circle, representing
"Z" (not-connected) signal on the collector leg.
![image](https://user-images.githubusercontent.com/26174810/51784201-53fbf200-20e9-11e9-9900-fe36ebfa191f.png)

The transistors in this simulation all have resistors connected to the base. In a real circuit, a 10K value resistor could be used there to protect the base from strong signals.

2N3904 is a NPN switching transistor that could be used. 2N3906 is the corresponding PNP switching transistor. 