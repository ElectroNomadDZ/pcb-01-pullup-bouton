# PCB 01 – Pull-up Push Button with Power LED

2-layer PCB (19 × 20.5 mm) designed in KiCad 9. Gerber files ready for any PCB manufacturer.
<img width="578" height="485" alt="image" src="https://github.com/user-attachments/assets/4980b6cb-26b3-462b-8ba7-8ea1bbc03b31" />

## Function
- When the button is pressed, the OUT signal goes from 5 V to 0 V (10 kΩ pull-up).
- The LED shows that the board is powered.

## Components
| Ref | Part | Value |
|-----|------|-------|
| R1 | Pull-up resistor (SMD) | 10 kΩ |
| R2 | LED resistor (SMD) | 1 kΩ |
| D1 | LED (SMD) | LED |
| SW1 | Push button (through-hole) | SW_Push |
| J1 | 3-pin header: +5V, OUT, GND | Conn_01x03 |

## Design work
- Schematic, ERC and SPICE simulation
- Component placement and routing on the top layer
- GND plane on the bottom layer, with a via for D1
- DRC: 0 errors, 0 unconnected items

## Files
- `pullup-bouton.kicad_pro`, `.kicad_sch`, `.kicad_pcb`: KiCad project
- `gerber.zip`: Gerber and drill files
