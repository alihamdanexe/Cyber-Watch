# PCB Watch: Wiring and Layout


## 1. Plan 
The Cyber-watch prototype that is a key-chain attached product or a wrist worn gadget. Made from a micro-controller to control a display but that expands its pin set using a shift register and uses the extra pins for buzzer and buttons to control the setting on the display. It will be made by fabricating a PCB and soldering parts manually by hand (SMD and THT) 

## 2.  Connections

### 2.1 Beetle RP2350

| Beetle pin | Net   | Goes to                                |
| ---------- | ----- | -------------------------------------- |
| 0          | SER   | 595 pin 14                             |
| 1          | RCLK  | 595 pin 12                             |
| 4          | SRCLK | 595 pin 11                             |
| 5          | BTN1  | SW1, other side to GND                 |
| 8          | BTN2  | SW2, other side to GND                 |
| 9          | BTN3  | SW3, other side to GND                 |
| 27         | BUZ   | Buzzer circuit (section 2.6)           |
| 16         | DIG1  | R1 (1k) to T1 base                     |
| 18         | DIG2  | R2 (1k) to T2 base                     |
| 19         | DIG3  | R3 (1k) to T3 base                     |
| 26         | DIG4  | R4 (1k) to T4 base                     |
| 3V3        | +3V3  | 595 VCC, SRCLR, capacitors, R13 Buzzer |
| BAT        | VBAT  | Power switch output                    |
| GND        | GND   | Common ground                          |
| VCC        | none  | USB 5 V, leave unconnected             |

Pins 0, 1, 4 are not a hardware SPI set on this board, so use `shiftOut()`, bit-banging or PIO.

### 2.2 74HC595 (DIP-16 / SOIC-16 numbering)

| IC pin | Name  | Connects to             |
| ------ | ----- | ----------------------- |
| 1      | QB    | R6 (330R) to segment B  |
| 2      | QC    | R7 (330R) to segment F  |
| 3      | QD    | R8 (330R) to segment D  |
| 4      | QE    | R9 (330R) to segment E  |
| 5      | QF    | R10 (330R) to segment A |
| 6      | QG    | R11 (330R) to segment C |
| 7      | QH    | R12 (330R) to DP        |
| 8      | GND   | GND                     |
| 9      | QH'   | Not connected           |
| 10     | SRCLR | +3V3                    |
| 11     | SRCLK | Beetle 4                |
| 12     | RCLK  | Beetle 1                |
| 13     | OE    | GND                     |
| 14     | SER   | Beetle 0                |
| 15     | QA    | R5 (330R) to segment G  |
| 16     | VCC   | +3V3                    |
OE is tied to GND, so the outputs are always enabled. The digit pulldowns keep the display dark until firmware turns a digit on.
### 2.3 3461AS display (12 pins)

Top view, decimal points at the bottom: pins 1-6 run left to right along the bottom, pins 7-12 right to left along the top.

| Display pin | Function   | Connects to  |
| ----------- | ---------- | ------------ |
| 1           | E          | R9           |
| 2           | D          | R8           |
| 3           | DP         | R12          |
| 4           | C          | R11          |
| 5           | G          | R5           |
| 6           | D4 cathode | T4 collector |
| 7           | B          | R6           |
| 8           | D3 cathode | T3 collector |
| 9           | D2 cathode | T2 collector |
| 10          | F          | R7           |
| 11          | A          | R10          |
| 12          | D1 cathode | T1 collector |
 
### 2.4 Digit drivers TO-92 Confirmed

| Digit | Beetle pin | Base resistor | Transistor | Base pulldown | Collector  | Emitter |
| ----- | ---------- | ------------- | ---------- | ------------- | ---------- | ------- |
| D1    | 16         | R1 1k         | T1         | R14 10k       | Display 12 | GND     |
| D2    | 18         | R2 1k         | T2         | R15 10k       | Display 9  | GND     |
| D3    | 19         | R3 1k         | T3         | R16 10k       | Display 8  | GND     |
| D4    | 26         | R4 1k         | T4         | R17 10k       | Display 6  | GND     |

Base pulldowns go from base to GND. They are recommended and keep digits off during boot and reset.

### 2.5 Buttons

6x6 mm 4-pin switches have two internally joined pin pairs. **Use two diagonally opposite pins** (one to the GPIO, one to GND). This works whatever the orientation. Use `INPUT_PULLUP`; pressed reads LOW. Debounce in firmware.

### 2.6 Buzzer

| Buzzer behaviour      | Current with 100R                           | Against your 20 mA, 30 mA peak figures |
| --------------------- | ------------------------------------------- | -------------------------------------- |
| Active, holding 1.5 V | (3.3 - 0.1 - 1.5) / 100 = about 17 mA       | Within 20 mA                           |
| Passive, 16 ohm coil  | (3.3 - 0.1) / (100 + 16) = about 28 mA peak | Just under 30 mA                       |

- Do not go below 100R: with a 16 ohm coil, about 91R already reaches 30 mA.
- R13 dissipates at most about 80 mW.
- A passive 16 ohm coil only gets about 0.45 V with this resistor, so expect it to be quieter than its maximum.
- Once fitted, measure the voltage across an active buzzer while it sounds. It should be near 1.5 V; if it is well above that, increase R13.

First identify the type:

- **Active** (beeps on DC): 1.5 V 
- **Passive magnetic** (coil, about 16 ohm): needs a square wave from `tone()`.
- To tell them apart: a multimeter reading of a steady few tens of ohms suggests passive. To confirm in the finished circuit, set `BUZZER_IS_ACTIVE = true` in the sketch and call `beep(100)`: a clear tone means active, only a click means passive. Then set the constant to match.

Do **not** drive it directly from pin 27. 17-28 mA is above what an RP2350 pin should supply (12 mA is the highest drive setting). Use a fifth transistor:

| From                             | To                                            |
| -------------------------------- | --------------------------------------------- |
| Beetle 27                        | R18 (1k) to T5 base                           |
| T5 base                          | R19 (10k) to GND                              |
| +3V3                             | R13 (100R) to buzzer +                        |
| Buzzer -                         | T5 collector                                  |
| T5 emitter                       | GND                                           |
| DB1 diode (1N4148 or 1N5819 yes) | Across buzzer, cathode (stripe) to the + side |

Current with 100R: about 17 mA for a true 1.5 V active load; up to about 28 mA peak for a 16 ohm passive coil. The 100R dissipates at most about 80 mW peak, within 1/8 W.

### 2.7 Power

```
Battery(+) -> Power switch -> Beetle BAT
Battery(-) ----------------> Beetle GND
```

Switch only the + line, never ground. With the switch OFF and USB plugged in, the charge LED may flash as if no battery is fitted.

 Are the two Beetle GND pads separate (one for 3.3 V, one for the battery)?
 **No. They are the same ground.** The board has one common GND for USB, the 3.3 V regulator, the charger and the battery. Joining the two pads through your ground net is correct, and a ground pour connected to both is ideal.
 
- There is no separate battery negative pin: BAT is the + input, and battery (-) goes to the common ground.
- To confirm on your own board, unplug USB and the battery, then check continuity between the two GND pads. It should read close to 0 ohm.
- Because the power switch sits between the battery and BAT, **the battery only charges when the switch is ON.**
## 3. Capacitors

| Ref | Value | Location | Need |
|---|---|---|---|
| C1 | 100nF | 595 pin 16 to GND (pin 8), within 2-3 mm of pin 16 | Required |
| C2 | 100nF | Beetle 3V3 pin to GND, at the pad | Recommended |
| C3 | 10uF ceramic | 3V3 to GND near the 595 and buzzer | Recommended |
| C4 | 100nF | BAT to GND at the Beetle pad | Recommended |
| C5 | 10-47uF | BAT to GND beside C4 | Optional |

- Route 3V3 **through the capacitor pad, then into the IC pin**.
- Give each capacitor ground its own via into the ground plane, right at the pad.
- Do not put capacitors on segment or digit lines.
- Buttons need none.

## 4. Trace widths

Copper as given: back 0.035 mm (35 um, 1 oz),  front 0.035 mm.

| Net class                        | Peak current (estimate)          | Recommended             | Minimum |
| -------------------------------- | -------------------------------- | ----------------------- | ------- |
| VBAT, switch, battery            | up to about 0.5 A while charging | **1.0 mm**              | 0.6 mm  |
| GND                              | sum of everything                | **Ground plane (pour)** | 1.0 mm  |
| +3V3                             | about 60 mA                      | **0.5 mm**              | 0.4 mm  |
| Digit collectors D1-D4, emitters | about 30-45 mA                   | **0.5 mm**              | 0.4 mm  |
| Buzzer path                      | about 30 mA                      | **0.4 mm**              | 0.3 mm  |
| Segments A-G, DP                 | about 4 mA                       | **0.3 mm**              | 0.25 mm |
| Logic, buttons, bases            | under 3 mA                       | **0.25 mm**             | 0.2 mm  |

Thermally, 35 um copper needs only about 0.12 mm for 0.5 A at a 10 C rise (IPC-2221, external layer). These widths are chosen for easy fabrication, low voltage drop and strength.

Other rules: clearance 0.25 mm or more (0.3 mm if hand etching), vias 0.3-0.4 mm drill with 0.7-0.8 mm pad, two vias on VBAT if it changes layer.

> [!info] Is "clearance" the distance between routed wires?
> **Yes, and more than that.** It is the minimum empty gap between **any two pieces of copper on different nets**: trace to trace, trace to pad, pad to pad, vias and the ground pour.
>
> - It is measured edge to edge, not centre to centre. Two 0.3 mm traces with 0.25 mm clearance have centres at least 0.55 mm apart.
> - Copper on the same net may touch.
> - Set it in your PCB tool's design rules and run the design rule check (DRC).
> - For hand soldering, 0.3 mm around the ground pour makes accidental bridges less likely.
> - Distance from copper to the board edge is a separate rule; take it from your PCB maker.
## 5. LED current and brightness

Estimate assumes red LED Vf about 1.85 V, about 50 ohm 595 output resistance, 0.05 V transistor drop. Real values will vary.

- 330R: about **3.7 mA per segment** peak, about 0.9 mA average at 1/4 duty. About 30 mA per digit with all 8 lit.
- 220R: about 5.2 mA per segment, about 41 mA per digit. Brighter, still within the 595's 70 mA total limit.

Start with 330R.

## 6. Battery life (rough estimate)

- Display on, about 55 mA total (assumed): about 9 hours continuous.
- Beetle sleep: the Chinese wiki lists 27 uA. Your board, RTC and firmware may draw much more; measure it.
- At 27 uA sleep plus 50 five-second views per day: about 4.5 mAh per day, about 3.5 months in theory . Expect less with self-discharge and the protection circuit.
- Reaching low sleep current needs proper sleep code. At around 20 mA idle awake, the cell lasts only about a day.

## 7. Firmware reminders

Multiplex sequence, per digit:

1. All digit pins LOW
2. Shift out the new segment byte
3. Pulse RCLK
4. Set one digit pin HIGH
5. Hold about 2 ms

- Never enable two digits at once.
- With `MSBFIRST`, the first bit sent ends up on QH: bit 7 = DP, Bits 0 to 7 = G, B, F, D, E, A, C, DP
- A segment is ON when its bit is 1.
- Wake from sleep on a button press, show the time, sleep again.
- Battery voltage is read on GPIO29 (on board).

## 8. Bill of materials

| Qty | Part                                  | Refs         |
| --- | ------------------------------------- | ------------ |
| 1   | Beetle RP2350 (DFR1188)               | U1           |
| 1   | 74HC595 (SOIC-16 saves space)         | U2           |
| 1   | 3461AS 0.36" 4-digit CC red           | DS1          |
| 1   | LiPo 3.7 V 600 mAh, protected         | BT1          |
| 5   | 2N2222 family NPN (4 digits + buzzer) | T1-T5        |
| 8   | 330R 1206 (segments)                  | R5-R12       |
| 5   | 1k 0805 or 1206                       | R1-R4, R18   |
| 5   | 10k pulldown                          | R14-R17, R19 |
| 1   | 100R 1206 (buzzer)                    | R13          |
| 3   | 100nF ceramic 1206                    | C1, C2, C4   |
| 1   | 10uF ceramic                          | C3           |
| 1   | 10uF ceramic                          | C5           |
| 3   | Tactile switch 6x6x7 mm               | SW1-SW3      |
| 1   | Power switch, low profile slide       | SW4          |
| 1   | Buzzer                                | BZ1          |
| 1   | 1N5819 (if buzzer)                    | DB1          |



## Sources

- [DFRobot Beetle RP2350 wiki](https://wiki.dfrobot.com/dfr1188/)
- [DFRobot Beetle RP2350 getting started](https://wiki.dfrobot.com/dfr1188/docs/21601)
- [Arduino-Pico installation and upload guide](https://arduino-pico.readthedocs.io/en/latest/install.html)
- [Beetle RP2350 dimension drawing](https://dfimg.dfrobot.com/wiki/21113/DFR1188_beetle-rp2350_dimension_V1.0.pdf)
- [Beetle RP2350 schematic](https://dfimg.dfrobot.com/wiki/21113/DFR1188_beetle-rp2350_schematics_V1.0.pdf)
- [Beetle RP2350 wiki, Chinese (sleep current)](https://wiki.dfrobot.com.cn/SKU_DFR1188_Beetle_RP2350)
- [x461AS pin mapping example](https://www.datasheetcafe.com/kyx-5461as-datasheet-7-segment-arduino/)
- [2N2222 variants (DigiKey forum)](https://forum.digikey.com/t/meet-the-2n2222-and-2n2907-general-purpose-transistors/46938)
- [PN2222A datasheet](https://www.d.umn.edu/~sburns/EE2212/2N2222.pdf)
- [P2N2222A datasheet](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/s2012/tcj26_ecs227/tcj26_ecs227/P2N2222A.pdf)
- [RP2350 low-power oscillator accuracy (forum report)](https://forums.pimoroni.com/t/rp2350-low-power-modes/27235)

### Dimension Check

Overall Board:
- 46.990mm Length
- 45.00mm Width

Regarding the MicroController
- 17.78mm center to center of opposite rows on beetle

Regarding the Display
- 10.16mm center to center of opposite rows on display
