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

# MOSFET
| Property | Value |
| --- | --- |
| Drain to source on resistance | 0.047 ohm max |
| Gate to threshold voltage | 2 V max |

# Issues
ULN2003 and ZVN2110A have an internal resistance that drops the output voltage to ~2.5 V.
The spray does not work at 2.5 V.

