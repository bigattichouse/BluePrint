# Design rules for electronics products

**Credit:** John Teel of Predictable Designs (<https://predictabledesigns.com/>)
wrote all the rules in this guide. The ideas, the examples and the numbers
are his. This guide is a short paraphrase in Simplified Technical English,
not a copy. Read his articles for the full text and the reasons. Each
section links its source. Read 2026-12-07.

A rule here is advice, not a datasheet. When a rule gives a number (a
current, a capacitance, a distance), check it against the datasheet of the
part before you use it.

How to use this guide (blueprint-electronics):

- In specification mode, check the design against the sections that
  apply. Name the rule ID when it informs a decision (for example
  "PROT-7: reverse polarity").
- In the dialectic review, turn each rule that applies into a test or a
  check (section 4.2 of the prompt).
- Many rules need only the netlist, the parts and the layout. A design
  tool can test them. Until then, check them by hand before the order.

IDs: `HW` hardware, `SCH` schematic, `PS` power supply, `PROT` protection,
`CAP` capacitors, `BAT` batteries, `ESP` ESP32, `PCB-L` layout, `PCB-O`
checks before ordering, `EMC-C` certification, `EMC-G` grounding. The
number is the source's own number (the articles count down to #1).

## Contents

- [Hardware design rules](#hardware-design-rules)
- [Schematic rules](#schematic-rules)
- [Power supply and protection rules](#power-supply-and-protection-rules)
- [Capacitors and batteries to avoid](#capacitors-and-batteries-to-avoid)
- [ESP32 design rules](#esp32-design-rules)
- [PCB layout rules and checks before ordering](#pcb-layout-rules-and-checks-before-ordering)
- [PCB rules for EMC, certification and grounding](#pcb-rules-for-emc-certification-and-grounding)

## Hardware design rules

Source: "21 Hardware Design Rules You Should NEVER Break", John Teel,
2026-12-02, <https://predictabledesigns.com/hardware-design-rules-never-break/>.
Read 2026-12-07. Paraphrase. The source counts down from 21 to 1.

| ID | Rule | Do this |
|---|---|---|
| HW-21 | Do not put cable connectors on opposite edges of the board. | Small voltage differences across the ground plane make the two cables into a dipole antenna. A few mV can fail the emissions test. Put the cable connectors on one edge. Keep regulators and clocks out of the area between them. If you must split them, add filters and plan the ground and shield connections. |
| HW-20 | Do not ship with the watchdog off. | Reset the watchdog from the main loop, after the critical tasks show that they run. Do not reset it from a timer interrupt: the interrupt continues when the main loop stops. |
| HW-19 | Do not design a board with no test points. | Put a test pad on each power rail, each bus, and each programming or debug signal. They cost nearly nothing. Adding them later needs a new board revision. |
| HW-18 | Do not ignore the idle current of a battery product. | A regulator's idle (quiescent) current can be the largest drain. Example: an AMS1117 at about 5 mA empties 1000 mAh in about 8 days. Low-power regulators take less than 1 µA. Dividers and LEDs also drain the battery. Measure the sleep current of the prototype with a µA meter. |
| HW-17 | Do not omit ground stitching vias. | Put rows of ground vias along the edges, near fast tracks, and around RF parts. |
| HW-16 | Do not leave the debug port open. | Turn on readout protection as the last production step. Example: on the ESP32, burn the debug-disable eFuse and turn on flash encryption. Choose a level that still lets you clear the chip for warranty work. |
| HW-15 | Do not trust snap fits tuned on a 3D printer. | Molded plastic has a different stiffness. Use screws, or test the snaps in the real plastic. |
| HW-14 | Do not use star ground on a mixed-signal board only because a textbook says so. | Long star returns make fast-signal loops into antennas. Use one solid plane. Star ground is still good for audio and power, and near a switching regulator. |
| HW-13 | Do not omit ESD protection on external connections. | Put an ESD diode where each external signal enters the board. Use a low-capacitance part on fast lines (USB). Put a TVS on each power input. Choose a TVS that does not conduct at the normal input voltage and clamps below the regulator's maximum. A plug-in can overshoot to nearly 2× the input voltage. |
| HW-12 | Do not ignore undercuts in a molded part. | An undercut (a snap, a side hole, an outside groove) locks the part in a mold that opens in one direction. A side action adds cost and wear. Change the feature so that it has no undercut, or put a hole in the wall under it so the mold can form it. |
| HW-11 | Do not trust a capacitor's printed value. | X5R and X7R ceramics lose capacitance at DC bias. Example: 10 µF 6.3 V becomes about 3 µF at 5 V. Look at the maker's DC-bias curve at the working voltage. |
| HW-10 | Do not ship without a safe, recoverable firmware update. | Sign each image and check the signature before the image runs. Keep two images, so the old one runs until the bootloader accepts the new one. |
| HW-9 | Do not omit input protection. | Reverse polarity: a series Schottky (a few tenths of a volt) or a P-channel MOSFET (almost no drop). Wrong adapter: an overvoltage protection IC. Spikes: a TVS. Shorts: a fuse or a PTC sized to the tracks and the wiring. |
| HW-8 | Do not put copper under the antenna. | Copy the module's keepout on all layers. Keep metal screws away. |
| HW-7 | Do not break the ground plane under a signal. | Slots, hole cutouts and merged via clearances force a long return path. A 2-layer board is hard: each bottom track cuts the plane. Before fab, look at the ground layer alone. |
| HW-6 | Do not use a bare wireless chip in a first product. | Use a pre-certified module. Radio certification often costs more than $10,000. |
| HW-5 | Do not ship one default password on all units. | Use a unique password per unit, or make the user set one at first start. The UK (since 2024-04), California (since 2020) and the EU (since 2025-08) require this. |
| HW-4 | Do not use more separate plastic parts than you need. | Each part needs its own mold (thousands to tens of thousands of dollars). Combine parts, use stock parts, and ask the molder about a family mold for small parts of similar size. |
| HW-3 | Do not let a MOSFET gate float during reset. | MCU pins float until the firmware sets them. Put about 10k on each gate and each driver enable: a pull-down for a low-side N-channel, a pull-up to the source for a high-side P-channel. Check the pin's boot state: some pins pull up or pulse at boot. |
| HW-2 | Do not charge a lithium battery without a charger IC and protection. | CC/CV charge. A thermistor on the cell stops a charge when the cell is too hot or too cold. No charge below 0 °C. A protection circuit for overcharge, overdischarge and short circuit. |
| HW-1 | Do not design your own AC-to-DC supply. | Use a certified external adapter, or a pre-certified module that still gets a safety review. Certification costs $10,000 or more. |

## Schematic rules

Source: "9 Schematic Rules to NEVER Break", John Teel, 2026-10-01,
<https://predictabledesigns.com/schematic-rules-never-break/>.
Read 2026-12-07. Paraphrase. The source counts down from 9 to 1.

| ID | Rule | Do this |
|---|---|---|
| SCH-9 | Do not omit ESD protection on external connections. | Same as HW-13. |
| SCH-8 | Do not drive a load directly from an MCU pin. | A pin gives about 8-20 mA: one LED is near the limit. Use a BJT or MOSFET, or a driver IC. Put a flyback diode across each coil. |
| SCH-7 | Do not leave boot or strapping pins undefined. | Examples: ESP32 GPIO0 and GPIO2 (boot mode), MTDI (flash voltage), STM32 BOOT0. The level must hold through the reset window. ESP32 internal pulls are weak: a shared line (for example an SD card on MTDI) can override them. Use a resistor, and make sure nothing else drives the pin during reset. |
| SCH-6 | Do not ship a schematic with no test points. | Put pads on the rails and on the debug and test signals. Keep them off the crystal pins and fast lines (the pad capacitance). Add them in the schematic, before layout. |
| SCH-5 | Do not omit I2C pull-ups, and do not stack them. | Four breakouts with 4.7k each give about 1.2k: near the I2C maximum pull-down current at 3.3 V and over it at 5 V. Put the pull-ups in one place. The bus speed and capacitance set the maximum value. The bus voltage and the weakest driver set the minimum. |
| SCH-4 | Do not assign a GPIO without checking what it can do. | Some ESP32 pins are input only, with no pull resistors. ADC2 stops when Wi-Fi is on. Check the pin table for output, analog, PWM and wake. |
| SCH-3 | Do not connect two voltage levels without level shifting. | 5 V into a 3.3 V input pushes current into the 3.3 V rail through the protection diode. 3.3 V into a 5 V CMOS input is below the about 3.5 V high level. Check "5 V tolerant" in the fine print. Use a divider (down, slow), a MOSFET with a pull-up (up), or a translator IC (fast). |
| SCH-2 | Do not use crystal load caps that do not agree with the crystal. | Two 18 pF caps on an 18 pF crystal is wrong: they are in series. Subtract the stray capacitance (pins and tracks, a few pF), then double the remainder: about 30 pF per cap for an 18 pF crystal. Measure the frequency on the first prototype. |
| SCH-1 | Do not let a MOSFET gate or driver input float during reset. | Same as HW-3. |

## Power supply and protection rules

Sources, read 2026-12-07, paraphrase:

- "9 Power Supply Design Rules to NEVER Break", John Teel, 2026-10-22,
  <https://predictabledesigns.com/power-supply-rules-never-break/> (PS-*)
- "7 Protection Circuits You Should NEVER Ship a Product Without", John
  Teel, 2026-09-02,
  <https://predictabledesigns.com/protections-never-ship-without/> (PROT-*)

Some rules are the same as rules in [hardware-rules.md](hardware-rules.md).
The table gives the cross-reference.

### Power supply

| ID | Rule | Do this |
|---|---|---|
| PS-9 | Do not overlook inrush current and the start-up sequence. | Input capacitors act as a short at power-on. Inrush can trip a USB current limit, stop an adapter, or spark at the connector. USB limits a device's input capacitance. Put an inrush limiter or a load switch before the input capacitors: the regulator's soft-start only controls the current after the regulator. Use enable and power-good pins to start the rails in the order the datasheets need. |
| PS-8 | Do not charge lithium without a charger IC and protection. | Same as HW-2. |
| PS-7 | Do not ignore quiescent current. | Same as HW-18. |
| PS-6 | Do not omit input protection. | Same as HW-9. |
| PS-5 | Do not size parts for the average current. | The average sets the battery life. The peak decides if the product works. Add the peak current of each part on the rail, at the highest temperature. Choose a regulator with margin. Size the inductor from the datasheet (saturation current). |
| PS-4 | Do not ignore the layout of a switching regulator. | The buck input-capacitor loop is the most critical. Keep the switch-node copper small. Keep the feedback track away from the switch node. Copy the datasheet layout. |
| PS-3 | Do not trust a capacitor's printed value. | Same as HW-11. |
| PS-2 | Do not choose an LDO without a heat and dropout check. | Power = (Vin − Vout) × I. Example: 12 V to 3.3 V at 500 mA = about 4.4 W. A small package takes about 1 W or less. A 3.3 V LDO with 200 mV dropout sags when a lithium cell is below about 3.5 V. Use a switcher for large drops, a buck-boost for 1 cell. |
| PS-1 | Do not design your own AC-to-DC supply. | Same as HW-1. |

### Protection circuits

| ID | Rule | Do this |
|---|---|---|
| PROT-7 | Add reverse polarity protection. | A series diode drops 0.3-0.7 V. A high-side P-channel MOSFET has almost no drop. Use an ideal-diode controller for high current. A keyed connector is not protection. |
| PROT-6 | Add ESD protection. | A person's static discharge can be 8-15 kV. Put an ESD diode on each external line, at the connector, with a short ground path. Use low-capacitance parts on USB. The MCU's own ESD diodes are not sufficient. |
| PROT-5 | Add overcurrent protection. | A PTC fuse costs a few cents but is slow. An eFuse IC (about $1) is fast and also gives overvoltage lockout. Use a one-time fuse on safety-critical rails. |
| PROT-4 | Add overvoltage and transient protection. | A TVS for short spikes: standoff voltage above the maximum normal input, clamp voltage below the damage level. A TVS cannot take a continuous overvoltage: use an eFuse or an OVP IC for that. USB PD can negotiate up to 48 V on the same cable. |
| PROT-3 | Add inductive kickback protection. | Put a flyback diode across each DC relay coil, solenoid and DC motor, at the coil, not at the driver. The damage adds up over time, so units fail weeks or months later. |
| PROT-2 | Protect the battery. | Use protected cells (overvoltage, undervoltage, overcurrent, short). Use a charger IC that stops the charge at the cell limit, and no charge below 0 °C. Lithium cells need UN38.3 to ship. |
| PROT-1 | Use the watchdog and the brownout detector. | Use the independent watchdog, reset from the main loop (HW-20). Set the brownout level above the minimum voltage for safe flash writes. |

## Capacitors and batteries to avoid

Sources, read 2026-12-07, paraphrase:

- "7 Capacitors You Should NEVER Use in a Product", John Teel, 2026-09-24,
  <https://predictabledesigns.com/caps-never-use/> (CAP-*)
- "7 Batteries You Should NEVER Use in a Product", John Teel, 2026-08-12,
  <https://predictabledesigns.com/batteries-never-use/> (BAT-*)

### Capacitors

| ID | Do not use | Use this |
|---|---|---|
| CAP-7 | Y5V and Z5U ceramics. | Y5V can lose up to 82 % over temperature, Z5U up to 56 %, and DC bias adds to the loss. Use X7R or X5R (X7R: ±15 % over temperature), or C0G for small exact values. |
| CAP-6 | Very small packages (0402, 0201) when you have space. | 0603 is a good default. A 10 µF 0402 at 3.3 V can lose more than half its value. Check the DC-bias curves (Murata, TDK, Samsung), then use 0603 or 0805. |
| CAP-5 | A ceramic on an LDO that needs ESR. | Some older LDOs need output ESR to be stable. Example: LM1117, 0.3-22 Ω. Use a tantalum or electrolytic in the ESR range, or an LDO that is stable with ceramics. Check the load-step response. |
| CAP-4 | X7R or X5R where a C0G belongs. | Use C0G for timing, oscillators, crystal load caps, active filters and precision analog. In an X7R, tolerance, temperature, DC bias and aging together can move the value by 30 % or more. C0G (NP0) is about ±30 ppm/°C, with no DC bias effect and almost no aging, up to about 100 nF. |
| CAP-3 | General electrolytics near heat. | 2000 h at 85 °C is less than 3 months of continuous use. Life about doubles for each 10 °C less (about 32,000 h at 45 °C). Use 105 °C parts rated 5000 h or more, away from heat, or ceramic or polymer parts. |
| CAP-2 | A standard cap where an X or Y cap belongs. | X2 across the AC line, Y1 across the isolation barrier. Better: a certified external adapter. |
| CAP-1 | Solid MnO2 tantalums without heavy derating. | They fail short, often at the inrush, and can burn. Derate to 50 % of the rated voltage, or about 33 % on rails with surges. Example: a 16 V part on 12 V is too high. Polymer tantalums can run at 80-90 %, but have more leakage. |

### Batteries

| ID | Do not use | Use this |
|---|---|---|
| BAT-7 | 9 V alkaline. | About 500-600 mAh, at 3-4× the cost per unit of energy of AA cells. A linear drop to 3.3 V loses about 2/3 as heat. Use 2 × AA (about 3 V), or 1 LiPo with a charger IC. |
| BAT-6 | Alkalines in high-drain products. | A cell sags to about 1.1 V under load. They are poor in the cold and they leak. Use low self-discharge NiMH (1.2 V per cell) or lithium iron disulfide (L91 type). |
| BAT-5 | Coin cells for more than tiny loads. | A CR2032 (3 V, 225 mAh) gives its rating only at a few hundred µA. Its resistance goes from tens to hundreds of ohms. A 10-15 mA radio burst resets the MCU, and you get about 1/3 of the capacity. US Reese's Law (2022): child-resistant compartment and labels. |
| BAT-4 | Sealed-in batteries. | EU Battery Regulation article 11 (from 2027-02-18): the user must be able to replace a portable battery (5 kg or less) with common tools. Keep spares for 5 years. Some products are exempt. A screwed battery door is the fix. |
| BAT-3 | Unprotected 18650 cells. | Below about 2.5 V the cell gets damage and can later short. A short can give 10 A or more. Fake cells claim 9900 mAh. The best real cells are about 3500 mAh. Use protected cells or a BMS pack, from known makers through authorized distributors. |
| BAT-2 | Bare LiPo pouch cells. | Use a pouch with a protection board and a datasheet. Charge with CC/CV and a hard 4.2 V limit, with temperature monitoring. Leave space for swelling. |
| BAT-1 | Uncertified lithium packs. | Ask for the UN38.3 test summary, the cell datasheet and the IEC 62133 report before you pay. Without UN38.3 the pack cannot ship by air. |

## ESP32 design rules

Source: "11 ESP32 Design Rules to NEVER Break in Your Product", John Teel,
2026-11-03, <https://predictabledesigns.com/esp32-design-rules-never-break/>.
Read 2026-12-07. Paraphrase. The source counts down from 11 to 1.

| ID | Rule | Do this |
|---|---|---|
| ESP-11 | Do not put 5 V signals on 3.3 V pins. | ESP32 pins are not 5 V tolerant (about 3.6 V max). 5 V breakout boards often pull I2C to 5 V. Run the sensor at 3.3 V and pull up to 3.3 V, or use a level shifter. |
| ESP-10 | Do not trust raw ADC readings. | On the original ESP32, Wi-Fi uses ADC2, so ADC2 pins stop working with Wi-Fi on. Raw readings vary between chips (two boards can differ by about 10 %) and are not linear near the ends. Use ADC1, use Espressif's calibration, stay away from the range ends, and check against a known voltage. |
| ESP-9 | Choose the exact module part number early. | Modules that look the same have different flash and PSRAM, and PSRAM can take pins. Example: GPIO35 is free on some ESP32-S3 modules and used on others. Size the flash for two images plus growth. |
| ESP-8 | Keep circuits off the strapping pins. | The chip reads these pins at reset. Original ESP32: GPIO12 high at boot sets the flash to 1.8 V and most modules do not boot. GPIO0 low at power-up enters the programming mode. The pins differ between ESP32 versions. |
| ESP-7 | Measure battery life on the whole board. | The chip's deep sleep is about 10 µA. An AMS1117 alone takes about 5 mA. USB-serial chips, LEDs, dividers and sensors add more. A Wi-Fi connect (about 100 mA for 1 s or more) can cost more than the sleep. Use a low-idle regulator, turn off circuits in sleep, and measure a full sleep and wake cycle. |
| ESP-6 | Plan for factory programming. | Put test pads on UART0 TX and RX, EN, the boot pin, power and ground. The boot pin is GPIO0 (ESP32, S3) or GPIO9 (C3). The S3 and C3 have a USB port in the chip. |
| ESP-5 | Turn on secure boot and flash encryption. | They are off from the factory. Without them anyone can load firmware or read the Wi-Fi passwords and keys. Both burn eFuses permanently: practice on test units first. The Wi-Fi settings store (NVS) needs its own encryption. |
| ESP-4 | Use only the antennas in the module's certification. | A different antenna type or a higher gain voids the module's certification. Check the FCC filing. |
| ESP-3 | Keep the antenna clear of copper and metal. | No copper on any layer near the antenna. Let the antenna stick out past the board edge if possible. A lithium battery nearby is metal too. Test the range in the finished enclosure. |
| ESP-2 | Start with a pre-certified module. | Testing costs well over $10,000. At $1 saved per board, you need 10,000 boards to break even. Consider the MINI modules if size matters. |
| ESP-1 | Design the supply for a battery, not only USB. | A 1-cell lithium battery goes from 4.2 V to about 3 V. Many dev-board regulators need about 1 V of headroom and fall below the ESP32's 3 V minimum. Wi-Fi bursts of a few hundred mA cause brownout resets. Espressif recommends a supply of at least 500 mA. Use a buck-boost. Use an LDO only if the product stops before the battery gets too low. Add bulk capacitance at the module. Test at the lowest battery voltage while the radio transmits. |

## PCB layout rules and checks before ordering

Sources, read 2026-12-07, paraphrase:

- "11 PCB Layout Rules to NEVER Break", John Teel, 2026-09-03,
  <https://predictabledesigns.com/pcb-rules-never-break/> (PCB-L*)
- "9 Things You MUST Check Before Ordering Any PCB", John Teel,
  2026-10-14, <https://predictabledesigns.com/must-check-before-ordering-pcb/>
  (PCB-O*)

### Layout rules

| ID | Rule | Do this |
|---|---|---|
| PCB-L11 | Do not use via-in-pad without knowing the cost. | Solder flows into the open via and the joint is weak. Put the via next to the pad, or order filled and capped vias. Thermal vias in a power pad are usually acceptable. |
| PCB-L10 | Do not design a board with no test points. | Same as HW-19. |
| PCB-L9 | Do not omit a heat path for hot parts. | Use the datasheet land pattern and its thermal-via array, into a large copper area. |
| PCB-L8 | Do not run fast tracks near the board edge. | Keep clocks, USB and memory buses 4-5× the track-to-plane height from the edge (about 1 mm or more on most boards). |
| PCB-L7 | Do not omit stitching vias. | Same as HW-17. |
| PCB-L6 | Do not ignore the hot loop of a switching regulator. | Put the input capacitor as near the regulator as possible, and keep the loop on one layer. Copy the datasheet layout. |
| PCB-L5 | Do not route differential pairs as ordinary tracks. | Matched length, controlled impedance, a full plane below, no stubs. Ask the fab for the stackup. |
| PCB-L4 | Do not make power tracks or vias too small. | One small via carries about 1 A. Size each power track for its current with margin (use a track-width calculator). Use pours for high current. Use several vias where power changes layer. |
| PCB-L3 | Do not put copper under the antenna. | Same as HW-8. |
| PCB-L2 | Do not put decoupling caps far from the pin. | Each mm of track adds inductance. Put the smallest cap nearest the pin, with short wide tracks, and the ground via at the cap pad. |
| PCB-L1 | Do not route signals across a plane split. | The return current goes around the gap and makes a large loop. The netlist has no error, so the problem is easy to miss. Check each track against the planes below it. |

### Checks before ordering

| ID | Check | Do this |
|---|---|---|
| PCB-O9 | Run ERC. | Fix or explain each error. ERC does not find a missing pull-up, a missing supply cap or swapped TX and RX: check each IC pin against its datasheet. Get a second person to look. |
| PCB-O8 | Use the fab's rules and stackup. | Take the track, space, drill and copper-to-edge limits from the fab, not the tool defaults. Stay above the minimums. Example: a 50 Ω antenna track is about 3 mm wide on 2 layers, about 1/10 of that on 4 layers. |
| PCB-O7 | Make sure each part is in stock and active. | At least two distributors. No NRND parts. Search the full part number (the suffix sets the package). Order the parts now: PCB-O1 needs them. |
| PCB-O6 | Check the power and ground layout. | DRC does not check current. Follow each rail from the input to each load. Look for thin necks and single vias. |
| PCB-O5 | Make sure the assembled board fits. | Look at the 3D models: tall parts, connector overhang, cable plug space, enclosure walls and holes. |
| PCB-O4 | Make a way to power, program and probe the board. | Put a 0 Ω resistor in the supply to each section: you can power one section at a time and measure its current. Add test points. Make the program-mode pins accessible. |
| PCB-O3 | Look at the output files in a separate viewer. | Update from the schematic, refill pours, run DRC again. Open the Gerbers and drills in another viewer: look for missing layers, offset drills, a missing outline, mask over pads. |
| PCB-O2 | Check each footprint against its datasheet. | Check the land pattern and the pin numbers. 3-pin regulators and transistors differ between makers. Diodes: A/K against 1/2. Connector drawings: top, bottom or mating side. BGA and QFN drawings are often from below. |
| PCB-O1 | Print the layout at 1:1 and put the real parts on it. | Measure the print with a ruler. Put each part on its footprint. A 0.1 mm pitch error is almost 2 mm over 20 pins. |

## PCB rules for EMC, certification and grounding

Sources, read 2026-12-07, paraphrase:

- "11 PCB Design Rules to NEVER Break or You'll Fail Certification",
  John Teel, 2026-11-12,
  <https://predictabledesigns.com/pcb-certification-rules-never-break/> (EMC-C*)
- "9 PCB Grounding Rules to NEVER Break", John Teel, 2026-10-27,
  <https://predictabledesigns.com/pcb-grounding-rules-never-break/> (EMC-G*)

### Certification

| ID | Rule | Do this |
|---|---|---|
| EMC-C11 | Do not ignore creepage and clearance on mains boards. | The peak voltage sets the clearance (air). The RMS voltage sets the creepage (surface). A slot between tracks adds creepage. IEC 62368 distances can be 5 mm or more. Keep the high-voltage part in its own zone, or use an external adapter. |
| EMC-C10 | Do not route tracks under or near the crystal. | Put the crystal near the clock pins, with short tracks. Follow the chip's guide for the copper below. Keep it away from the edge and connectors. |
| EMC-C9 | Do not omit the filter at the power input. | A board that connects to the wall, also through an adapter, gets a conducted emissions test. Put a ferrite bead or small inductor with a capacitor on each side at the power connector. Check that the regulator stays stable. Keep the filter input and output apart. |
| EMC-C8 | Do not let the regulator hot loop grow. | Same as PCB-L6. Put a small ceramic at the regulator input and ground pins, with no vias between. Keep the switch-node copper small. |
| EMC-C7 | Do not drive an external line with a full-speed edge. | The edge rate matters more than the clock rate. Put 22-100 Ω in series at the driver, and use the slowest GPIO speed that works. Not on USB: follow the chip maker. |
| EMC-C6 | Do not let a signal leave the board without ESD protection. | Put the diode at the connector, with the signal track through its pad (not a branch). Give its ground pin its own via at the pad. |
| EMC-C5 | Do not put connectors on opposite edges. | Same as HW-21. |
| EMC-C4 | Do not let the return current change layers with no path near. | Put a ground via next to the signal via. For a ground-to-power plane change, put a small capacitor next to the signal via. Stitch the board edges. |
| EMC-C3 | Do not break the conditions of a pre-certified module. | Copy the antenna keepout on every layer. Use only the listed antenna types and gains. The full product still needs an emissions test. |
| EMC-C2 | Do not route a fast signal over a gap in the plane. | DRC does not find these gaps. One slot under a clock can fail the test. Separate circuits by placement, not by cuts. If a track must cross a gap, put a stitching capacitor across the gap at the crossing (never across a mains isolation gap). |
| EMC-C1 | Do not let a cable leave the board without a filter. | A 1 m cable is a good antenna. A few µA of common-mode current can fail the test. USB: a common-mode choke. Slow lines and power: a ferrite bead and a small capacitor. If not sure, put a footprint for a ferrite with a 0 Ω resistor in it. |

### Grounding

| ID | Rule | Do this |
|---|---|---|
| EMC-G9 | Do not assume ground is 0 V everywhere. | Ground copper has resistance and inductance. For each current, ask where it returns and what else uses that copper. |
| EMC-G8 | Do not give a decoupling cap a long path to the IC ground pin. | Keep the cap at the pin. Give its ground pad its own via to the plane, next to the pad. |
| EMC-G7 | Do not leave connector shields floating. | Plan a short ESD path at the connector. Metal enclosure: bond the shields to it where the cables enter. Plastic: shield to ground at the connector, with the ESD diodes there. |
| EMC-G6 | Do not stitch a multilayer board sparsely. | Stitch along the edges, near fast signals and at layer changes. Stitch a long pour along its length, or remove the pour. |
| EMC-G5 | Do not use star ground on a mixed-signal board only because a textbook says so. | Same as HW-14. |
| EMC-G4 | Do not let the regulator's return path go through analog circuits. | Keep the switching loop tight and the regulator away from the analog part. No high-current returns through the analog area. |
| EMC-G3 | Do not change a fast signal's reference plane without a return via near it. | Same as EMC-C4. |
| EMC-G2 | Do not split analog and digital grounds when signals cross the split. | Use one plane, separate by placement. Connect AGND and DGND pins to the same plane at the chip, unless the datasheet says something else. |
| EMC-G1 | Do not break the ground plane under a signal. | Same as HW-7. On a 2-layer board each bottom track cuts the plane, and a 1.6 mm board puts the plane far from the tracks. Use 4 layers unless almost all the routing is on top. |

