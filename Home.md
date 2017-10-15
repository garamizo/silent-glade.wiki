# Materials
- Glade Automatic Spray
- Photo-resistor
- [MOSFET RFP30N06LE](https://www.sparkfun.com/datasheets/Components/General/RFP30N06LE.pdf)
- PCB
- Potentiometer 10 kohm

# Photo-resistor
| Resistance | Ambient light |
| --- | --- |
| Daylight | 350 Ohm |
| Lit room | 1 kOhm |
| Dark room | 200 kOhm |

The resistance between the terminals decrease when device is exposed to more light.

# MOSFET
| Property | Value |
| --- | --- |
| Drain to source on resistance | 0.047 ohm max |
| Gate to threshold voltage | 2 V max |

MOSFETs have a drain, gate, and source pins. The resistance between the source and drain is controlled by the voltage on the gate pin. Therefore, MOSFETs can control voltage, as opposed to transistors, that can control current.

# Issues
[ULN2003](http://www.ti.com/lit/ds/symlink/ulq2004a.pdf) and [ZVN2110A](https://www.diodes.com/assets/Datasheets/ZVN2110A.pdf) have an internal resistance that drops the output voltage to ~2.5 V.
The spray does not work at 2.5 V.


