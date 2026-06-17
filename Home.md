# jSimuGate <sub>Educational Logic Simulation Software</sub>
###  [ 📥 Download jSimuGate  📥  ](https://github.com/innovation-plantation/jsimugate/raw/master/jsimugate.jar)   for [[std_logic]] simulation and more.
(jSimuGate requires Java, so if it won't start, install Java from https://www.java.com/en/download/ and try again.)

Version 0.990 now supports Transistor-Transistor Logic (TTL):

![image](https://github.com/user-attachments/assets/4906d4a8-6e37-484f-88cc-400948a52fc4)


From transistors and diodes to ALUs and static RAM, create circuits by dragging components from the parts bin. To create or remove a wire, drag between the two pins that it connects. Add or remove additional wires in parallel using double (up to another pin) and triple clicks (for an entire bus). Scroll wheel modifies part size (or clock speed). jSimuGate can be used to quickly demo [[processor]] design.

## Logic gates

Logic gates include [[and]], [[or]], [[not]], [[nand]], [[nor]], [[xor]], [[xnor]], [[buffer]], and [[majority]] gates. In addition to logic gates, a  [[three-state buffer]] is provided. All can be adjusted to the desired number of inputs (press + or - while the part to be adjusted is selected). 
![image](https://user-images.githubusercontent.com/26174810/51021239-16ae3680-1525-11e9-8569-207623d7a316.png)

You can also click on any inversion bubble to remove it, or click in its place to add one. These bubbles act as not-gates, and can be placed on any input or output pin of most gates.

Increasing the number of inputs on an inputs on a three-state buffer results in a three-state buffer with more inputs and outputs. Note that the symbol has a triangular shape only for the single output device. Otherwise a rectangular shape is drawn.

![image](https://user-images.githubusercontent.com/26174810/95548323-7e1a4400-09a0-11eb-9be9-57059d47828c.png)

A majority gate with only one input is a simple buffer. Increase the number of inputs to obtain a majority gate.

![image](https://user-images.githubusercontent.com/26174810/95548475-dd785400-09a0-11eb-9e23-aeed39516499.png)

Right-click a logic gate to apply DeMorgan's Theorem on it. Not-A-And-Not-B instantly becomes A-Nor-B 

![image](https://user-images.githubusercontent.com/26174810/51069403-99d99600-15d2-11e9-9d6b-c782d61448b3.png)
## Discrete components

NPN and PNP [[transistors]], diodes, [[pull-up and pull-down resistors]], voltage source and ground are all available.
![image](https://user-images.githubusercontent.com/26174810/51964470-c3842100-240a-11e9-98d6-6ac4c07a045e.png)

For the purpose of implementing Programmable Logic Array (PLA) circuits like the one shown above, an additional 
extra weak set of yes/no/maybe values was added to the [[std_logic]] values otherwise used exclusively in the digital 
logic simulation.

The polarity of diodes, transistors, pullup/pulldown and voltage source/ground can all be reversed through the context menu 

![image](https://user-images.githubusercontent.com/26174810/51964877-f37ff400-240b-11e9-824a-464750296d57.png)

Parts are generally provided in push-pull (CMOS), TTL, open-collector and less common technologies. Right-click parts to change the [[technology]].

![image](https://user-images.githubusercontent.com/26174810/51021579-0d719980-1526-11e9-94ef-89e178e14ec3.png)

After adding a part with only one pin, such as a pull-up resistor, you can triple-click anywhere on the diagram to connect the remaining disconnected pins to duplicates of that part. You can also double-click on another pin to repeat the pattern only up to that pin. 

![image](https://user-images.githubusercontent.com/26174810/53129296-4a5c8300-350b-11e9-9aeb-0c1f6e30c946.png)

The same technique also works for creating groups of wires in parallel. After routing the first wire, double-click or triple-click to route additional wires in parallel. 

## Memory components

RAM, [[ROM]], [[flip-flops]], latched buffers for one or more bits are included, along with a register-file for eight-bit registers, each having eight bits. The [[level triggered D flip-flops]] and [[edge triggered D flip-flops]] can be adjusted to custom size data latches.
![image](https://user-images.githubusercontent.com/26174810/51022892-92aa7d80-1529-11e9-8ce9-8a1c24b1223c.png)
* X is output when output is enabled while an address selection or trigger signal is invalid.
* U is output when output is enabled for unknown / uninitialized values 
<br> in ROM or in edge triggered memory components. 
* Z is output when the output is disabled, otherwise the output is normally 1 or 0.
<br> The technology of a part can change the normal outout. For example,
    - Standard TTL technology outputs H,0 instead of 1,0 values.
    - Standard open collector technology outputs Z,0 instead of 1,0 values.
## Combinatorial logic components

A [[multiplexer]], a [[demultiplexer]], a [[decoder]], an [[adder]], and a [[sixteen-function ALU]] are provided. Except for the ALU and adder, they can all can be adjusted to custom size.
![image](https://user-images.githubusercontent.com/26174810/51023138-4449ae80-152a-11e9-8f42-5823109b0456.png)
## Clock and counter components

An edge triggered counter and an edge-triggered ring counter
are provided along with a clock with a frequency that can be customized to 
support the desired number of bits.  

![image](https://user-images.githubusercontent.com/26174810/51023598-5ed05780-152b-11e9-9306-5689bd4d4641.png)
## I/O components
 
The value of selected input connectors can be set to a value by typing the value, toggled (opposite value, same strength signal) by tapping the space-bar or randomly toggled in the same manner by tapping the question-mark key.

In addition, a seven segment display with a seven segment decoder, a keyboard and a character output device are provided.

![image](https://user-images.githubusercontent.com/26174810/51083201-0aa7ad80-16ba-11e9-93c0-6346b1430110.png)

Update: The experimental TCP/IP port has been removed. The experimental TCP/IP Port device provided live streaming sockets to the internet for Internet of Things connectivity. It had been added in support of unpublished IOT research.

![image](https://user-images.githubusercontent.com/26174810/57565278-8fe45b80-7356-11e9-90f7-352d44b59121.png)

Double-clicking the device allows the operator to enter either a port number (to listen for a connection as a server on that port), or to enter a domain name or address along with the port (with a colon between) to open a connection as a server. The Data Set Ready (DSR) pin indicates when data is ready to be received. Data is strobed into and out of the device using the TX and RX pins along with their respective data pins. 

This device is in experimental proof-of-concept stage. Features that should be added include back-off timing and more direct control and monitoring of sessions.  

## Text Labels and Net Reference Labels 

Text labels can be added to the drawing as if they were parts. Double-click the label to enter new text, just like programming the ROM components.

![image](https://github.com/innovation-plantation/jsimugate/assets/26174810/41c67125-cec9-40ae-a1e3-9da3ce4e5b7b)

Signals connected to net reference labels with the same name are invisibly connected together, allowing reduced clutter for distant connections. 
  

## Editing

Edits to a circuit design can be undone and redone, but volatile state is lost in the process the same as if the circuit is saved and read back in or copied via the clipboard. 

## Limitations

The simulator uses std_logic levels to simulate the circuit, and as such, the behavior for transistors and diodes is only approximate, suitable for PLA or simple gate design. 

As an example of unrealistic behavior, storing data in a loop of diodes can be done in simulation, since no voltage drop is realized across the idealized diodes used in simulation. Real world diodes would not have any such memory capability.

In another example, a transistor output at the collector with an unknown output that is limited to 2 values 0 or Z, but simulation outputs X.  That behavior could prevent the output from being pulled low externally, where in a real circuit it could be pulled low. This affects the simplest implementation of a flip flop using transistors for push-pull logic. 

## Contributions

When checking in code, make sure that your commits are done in stages for each distinct contribution, and if the formatting or even whitespace changes, commit that separately so that your meaningful changes can easily be isolated. 

Don't just open it in an IDE environment that reformats everything and make other changes at the same time. 

### Using Eclipse

When using eclipse for development, the splash screen is preserved using addsplash.jardesc file to produce the executable jar file. That file was generated initially by adding the splash screen image in the src folder, then editing the MANIFEST.MF file:

    Manifest-Version: 1.0
    Main-Class: jsimugate.JSimuGate
    Class-Path: .
    SplashScreen-Image: innovation-plantation.png

Then:
  - with the image innovation.png already in ~/git/jsimugate/src/innovation-plantation.png
  - chose to export to a jar 
    - Initially, I exported to a runnable jar to get the skeleton for the MANIFEST.MF file.
    - Then I edited the MANIFEST.MF file to add the SplashScreen-Image declaration referencing the .png image.
    - After that, I exported to a jar (not "runnable") to use the updated MANIFEST.MF file.
      - Runnable jar option was not chosen because it doesn't allow modifying the MF file to add a splash screen,  
      - The .jar file was exported to the folder ~/git/jsimugate/jsimugate.jar where it is picked up at github as the downloadable executable
        - Eclipse automatically converted the path relative to the project /jsimugate/jsimugate.jar
      - manually checked jsimugate.jar and addsplash.desc when exporting
      - selected the option to export all output folders for checked projects
      - chose to save the description to /jsimugate/addsplash.jardesc 
     - chose to use the manifest from the workspace file /jsimugate/classes/artifacts/MANIFEST.MF

That created a runnable jar with a splash screen.

### USING IntelliJ

Mostly automatic, but it is important to choose to use the existing MF file and not create a new one overwriting the existing one.
That is important because the MF tells the OS to use the splash screen while the jar loads. 

I previously used a .sh file to generate the MANIFEST.MF file, but that seems unnecessary and unportable. I'm checking into the easier way.

## Capabilities

The simulator is suitable for educational micro-controller/[[processor]] design. In this example prototype,
the unconditional jump, move immediate data to register, and output instructions are implemented, but the ALU
has not yet been placed in the circuit, so the associated instructions are not yet implemented. There is also
no Register-to-register instruction in the micro-controller.
 
![image](https://user-images.githubusercontent.com/26174810/68509602-6331d380-0215-11ea-9cb2-ec640727e3b4.png)


