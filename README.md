# Modular\_Tubelab\_TSE-ii\_PCB

Modular version of Tubelab TSE-ii  https://www.diyaudio.com/community/threads/after-a-14-year-run-the-tse-must-die.331038/







Splits TSE-ii board into single channel pcb's and a ps pcb. This allows the option of separate filament supplies (Coleman, TentLabs, etc.).



## Change from original TSE-ii

### Overall

* CH-1  Splitting board into 3 elements, two identical channel boards and a PS board. The tube positions are kept at the same locations. The PS board is slightly enlarged to allow for terminals.  Keeping width the same 5.5 in.
* CH-2 Adding Keystone 8191 terminals for external connections. This can be jumpered to the PS board.

### Channel Board

* CH-3 Using a Metz 360272 connectors for the coupling capacitor. One can use soldered connection, if undesired
* CH-4 Adding in-rush limiters:

  * CL-110 10->0.19 ohm, 30 s, 0.1-3.2A  Rectifier, 2A3 filaments
  * CL-140, 50-0.89 ohm, 90 s, 0.4-1.6A, B+
  * B-, none
  * CL-210, 30->0.59 ohm, 30s 0.3-1.5A, 5842 filament
* CH-5 Using Keystone 8191 terminals for the OPT connection
* CH-5 Addition of test points (Keystone 5000 series)
* CH-5 Wakefield 567-OMNI-UNI-34-50 heatsink and 2x 567-OMNI-220C clips

### PS board

* CH-6 Using a variable resistor for R2, filament current sense resistor; Allows fine tuning of voltage; necessary for in-rush, which introduce a slight voltage drop.
* CH-7 Using 7A regulator, MIC29752WWT
* CH-8 Jumper scheme for 2.5/5 v selection
* CH-9 Adding a resistor via terminal to be able to adjust rectifier 5V
* CH-10 Removing R4 (assume will always use a choke)
* CH-11 Adding a terminal block across C6 to allow for boutique rectifier capacitor





## Changelog

2026/12/27 - Replaced terminal blocks with individual 8191 terminals

2026/12/24 - initial layout

2026/12/23 - Removed B- inrush (not needed);  Added fuse clips for OPT


