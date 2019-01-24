# Standard std_logic Logic Values
std_logic defines 9 levels of logic, seven of which can be organized into a table according to their strength and value. These values are likely to be encountered often

| Color (value)    | Strong | Weak | No signal  |
| ---------------- |:------:|:----:|:----------:|
| Red (high)       | 1      | H    |            |
| Orange (unknown) | X      | W    | Z (purple) |
| Black (low)      | 0      | L    |            |

When a stronger and a weaker signal are connected together, the resulting signal is the stronger signal. Two signals of equal strength will result in an unknown value of the same strength, unless the two values are the same. (in that case, that same value is the resulting value)  

Two other signal values, cyan-colored "U" is for uninitialized values, and green colored "-" is for don't care values. Neither of them should appear in circuits unless forced on input pins.  

## Augmented std_logic values

In additional to std_logic values, I define my own weak set of signals for the purposes of designing PLA circuits with weaker pulled down signals than the corresponding pull-up circuits (or vice-versa) organized as follows:

| Color (value)    | Strong | Weak | Weaker* | No signal  |
| ---------------- |:------:|:----:|:-------:|:----------:|
| Red (high)       | 1      | H    | Y       |            |
| Orange (unknown) | X      | W    | M       | Z (purple) |
| Black (low)      | 0      | L    | N       |            |

*Weaker signals are non-standard

***
std_logic is defined by the IEEE 1164 standard, which was standardized by the IEEE
(Institute of Electrical and Electronics Engineers) for the support of VHDL
(VHSIC (Very High Speed Integrated Circuit) Hardware Description Language).
