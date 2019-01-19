A transistor symbol has three pins, or legs. The leg with an arrow is the emitter, which we use to drive current in the direction of the arrow to the opposite leg, depending on the voltage of the base, which is the leg in the middle. For our purposes, the base is an input, and the collector is an output, while the emitter can be thought of as a source of + or - power that can be connected or disconnected from the collector.

In digital electronics, we are interested in transistors for their switching capabilities, which is all that will be discussed here. We generally saturate the voltages, working at extremes, whereas analog electronics would have an interest in operation between the extremes - for amplification for example, we don't care so much about that and so only a logical description of operation will be given here.

Basically, the transistor switches the path between the emitter and collector in the direction of the arrow on or off, depending on the voltages at the base and emitter. If the signal at the tail of the arrow is red and the signal at the tip of the arrow is black, then the collector behaves as if it were connected directly to the emitter.

On the NPN transistor, which is used most often, the arrow is pointing from the emitter to the base. The emitter is normally tied  to ground, and it is switched on when the base is high so that the collector behaves as if it is shorted directly to ground. When the base is not high, the collector behaves as if it is not connected.

On a PNP transistor, polarities are all reversed, the arrow is pointing from the base to the emitter. The emitter is normally tied to the positive voltage supply, which is switched on when the base is low so that the collector behaves as if it is shorted directly to the voltage supply. When the base is not low, the collector behaves as if it is not connected.

Trivia: Transistors are made by putting positive and negatively doped materials together. Where the two types meet is called a junction. NPN uses positively doped base, and negatively doped emitter and collector. PNP is just the opposite.  What makes the emitter behave differently from the collector is that the emitter is more heavily doped than the collector.  

