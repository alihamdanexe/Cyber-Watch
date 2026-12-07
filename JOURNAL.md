---
title: "CyberWatch"
github: "https://github.com/alihamdanexe/Digital-Wrist-Watch"
description: "Its a 4 digit 7 Segment display style Wrist Watch to flex your love for electronics. "
created_at: "2026-12-02"
total_time: "20h 24m"
---

# December 2, 2026: Schematic Work before PCB design
<!-- fabricate:entry 4386 -->

## Schematic Wiring
We Wired up the Beetle micro-controller to the 74HC595 IC to control the 4 digit 7 segment display and along side the buttons, this schematic will help working on the PCB and assembly of the first hand soldered prototype. The work was done in KiCAD Schematic editor on LINUX MINT and I would be happy to share the file on GitHub (or the final working schematic)

![](https://fabricate.hackclub-assets.com/f0813b8496b5c8b35facbd5f908faaaa977ebe8d138cd67fe86b02f4023df388/image-jpeg/Cyberwatch_page-0001.jpg)

**Total time spent: 1h 54m**

# December 2, 2026 (entry 2): PCB Components and Measurements
<!-- fabricate:entry 4391 -->

## Component Package Sizes and Layout Planned
I placed the Beetle micro-controller in a spot where it can access all of the other pins easily to make my routing job easier.

![](https://fabricate.hackclub-assets.com/f1f2833dd4fe7a7f6bac67c981cbb253325c0f6ab89ad1232df285e97abf643b/image-png/Day2RoutingConnections.png)

**Total time spent: 2h**

# December 2, 2026 (entry 3): Routed the PCB Successfully
<!-- fabricate:entry 4436 -->

## The PCB is Almost done as we connected the
1. BeetleMicroController
2. Battery and switch
3. 4 digit 7 segment display 0.36" common cathode RED
4. The 74HC595 Shift register IC
5. The 2N2222 Transistors
6. The 1K and 330R SMD 0805 package resistors

All remains is to be sure 100% and double check everything then I'd finalise the files and BOM list and we are ready to ship the project!

![](https://fabricate.hackclub-assets.com/44e36c921fc85ffdad960f27bccb263069e781b51b7471abe95fc17eaae789ac/image-png/PCBisDoneCB.png)

**Total time spent: 3h**

# December 3, 2026: Organised MD files of Connections, Components, Notes, specs
<!-- fabricate:entry 4568 -->

I made more depth research on the components so I have a better foundation working on the PCB after I found many flaws, so Basically both schematics and PCB needs to be redone as I just discovered new information about the components and their availability as well as properties. We added a buzzer, removed unneeded resistors and fixed trace width settings which will all be applied in the improved version of the schematic and pcb. the old schematic and pcb were not a waste of time as it counts as practice time in KiCAD.

The main titles of the research were:
1. Review results
2. Corrected connections
3. Capacitors
4. Trace widths
5. LED current and brightness
6. Battery life (rough estimate)
7. Firmware reminders
8. Bill of materials
9. Pre-order checklist and Sources

![](https://fabricate.hackclub-assets.com/97c46872ec55a9de975beb44a216494a30c2bb2dc6216671690a739251b03ff3/image-png/docccumentary%20Work.png)

**Total time spent: 3h**

# December 4, 2026: Final Schematic (Hopefully)
<!-- fabricate:entry 4638 -->

## so in today's session we 
1. added capacitors for better noise reduction.
2. added an extra transistor to protect an output pin.
3. added a buzzer with its required components.
4. removed unneeded resistors at the display pins.
5. Labeled pins and added codes to infer part values.
6. cleaned up excess wiring, ground and power connections.

and all it needs now is just final checks and we are ready to do PCB lets gooo

![](https://fabricate.hackclub-assets.com/a2b71e0d4f63187503c47bbd601436de680db7d05574f4bad1284a6c4bd87b24/image-png/screenshit7.png)

**Total time spent: 2h**

# December 4, 2026: Final Schematic (Hopefully)

# so in today's session we 
1. added capacitors for better noise reduction.
2. added an extra transistor to protect an output pin.
3. added a buzzer with its required components.
4. removed unneeded resistors at the display pins.
5. Labeled pins and added codes to infer part values.
6. cleaned up excess wiring, ground and power connections.

and all it needs now is just final checks and we are ready to do PCB lets gooo

![](https://fabricate.hackclub-assets.com/a2b71e0d4f63187503c47bbd601436de680db7d05574f4bad1284a6c4bd87b24/image-png/screenshit7.png)

**Total time spent: 2h**

# December 5, 2026: Redesigned the PCB, since schematics Changed
<!-- fabricate:entry 4744 -->

1. So basically the board dimensions were edited 
2. We also added the buzzer with its components
3. We improved transistor channel response
4. Assigned different track widths based on actual current draw capacity and voltage calculations
5. I was able to verify pin spacing for Beetle RP2350 
6. Reconfigured the layout and added capacitors for better noise reduction 
7. Added a small hole for a keychain in case you don't want to wear it as a watch
8. Added labels for each component and its value
9. Set all SMD components to 1206 package size

_Now all whats left is to recheck all of the wiring and footprints to insure no issues and matching specs then document and ship!_

![](https://fabricate.hackclub-assets.com/6ff6c4a8d51796c193cd88ebaa0d59fc434c2b8ddee8835f87ec311dd21f184e/image-png/209057.png)

**Total time spent: 3h**

# December 6, 2026: PCB and Schematic Check for Consistency with MD files
<!-- fabricate:entry 4903 -->

So basically in this session I was able to cover inspection for the board
1. The schematics now match the board pcb design.
2. All SMD components are 1206 package size
3. Space adjustment and footprint verification 
4. Exported all gerber and drill files necessary for manufacturing 
5. Exported the final schematics 
6. Fixed inconsistencies in the MD files for the documentation so all MD, schematic and pcb files match descriptions and values.
7. Checked board matching PCBway's standards for manufacturing 
8. Edited the BOM list

![](https://fabricate.hackclub-assets.com/7c761bbaaaa8146f5d1be2c0f6aad4dd2658e169ec71a29f92e8edc9829c52fe/image-png/209518.png)
![](https://fabricate.hackclub-assets.com/edc2603244029fa4fb8e17566d9185e9703f32ca57b500517d23224ebb06e145/image-png/209531.png)

**Total time spent: 2h 30m**

# December 7, 2026: The project files are sorted on github
<!-- fabricate:entry 5088 -->

## we also sorted out the BOM
## Bill of Materials – PCB 7-Segment Wrist Watch

Total for the order as listed: $56.02 (Robot Pi Shop $12.00 + Katranji Shop $14.05 + 11% + PCBway $29.97)
Estimated cost per finished module: $57.5

### Robot Pi Shop – $12.00
- 1x Beetle RP2350 (DFR1188) – U1 – $6.00 – main microcontroller board
- Delivery – $6.00

### Katranji Shop (EKT) – $14.05 ($11.05 parts + $3.00 delivery)
- 1x 74HC595 (EKT_215779) – U2 – $0.50 – shift register driving the segments
- 1x 3461AS 0.36" 4-digit common-cathode red display (EKT_369330) – DS1 – $1.00
- 1x LiPo 3.7V 600mAh protected (EKT_249224) – BT1 – $4.00 – battery
- 5x 2N2222 NPN, TO-92 (EKT_1247) – T1-T5 – $0.75 – 4 digits + buzzer
- 8x 330R 1206 (EKT_250007) – R5-R12 – $0.80 – segment current limiting
- 5x 1K 1206 (EKT_332036, actual value 1K1) – R1-R4, R18 – $0.50 – transistor base resistors
- 5x 10k 1206 (EKT_221918) – R14-R17, R19 – $0.50 – pull-downs
- 1x 100R 1206 (EKT_221929) – R13 – $0.10 – buzzer resistor
- 3x 100nF 1206 (EKT_221410) – C1, C2, C4 – $0.75 – decoupling
- 2x 10uF 1206 (EKT_370737) – C3, C5 – $0.50 – bulk/decoupling
- 3x tactile switch 6x6x7mm (EKT_5711) – SW1-SW3 – $0.45 – buttons
- 1x low-profile slide power switch (EKT_3869) – SW4 – $0.30
- 1x buzzer 1.5V (EKT_216839) – BZ1 – $0.60
- 1x 1N5819 / SS14 SMD diode (EKT_416993) – DB1 – $0.30 – buzzer diode
- Delivery – $3.00

### PCBway – $29.97
- 5x custom PCB (one 5-piece order, ~$5.99 per board)

![](https://fabricate.hackclub-assets.com/a1552132759bdb6aebe12064493d1b94e67b42c1d036302eab4edbb7faca77ed/image-png/githubjournaliin.png)

**Total time spent: 3h**
