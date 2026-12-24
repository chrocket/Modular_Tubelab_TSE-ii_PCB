# Modular\_Tubelab\_TSE-ii\_PCB

Modular version of Tubelab TSE-ii  https://www.diyaudio.com/community/threads/after-a-14-year-run-the-tse-must-die.331038/







Splits TSE-ii board into single channel pcb's and a ps pcb. This allows the option of separate filament supplies (Coleman, TentLabs, etc.).



## Change from original TSE-ii

### Overall

- CH-1  Splitting board into 3 elements, two identical channel boards and a PS board. The tube positions are kept at the same locations. The PS board is slightly enlarged to allow for terminals.

- CH-2 Adding a 8-position, 1-row barrier terminal block for the PS connections with 9.53mm/.375 mm pitch (such as Eaton A201308 or TE 1546833-8).  This can be jumpered to the PS board.

### Channel Board

- CH-3 Using a Metz 360272 connectors for the coupling capacitor. One can use soldered connection, if undesired

- CH-4 Adding inush limiters, CL-21 for filament, CL-70 for B- and CL-80 for B+ (latter on PS board). These can be jumpered if undesired.

- CH-5 Using Keystone 8191 termanals for the OPT connection

- CH-5 Addition of test points (Keystone 5000 series)

- CH-5 Wakefield 567-OMNI-UNI-34-50 heatsink and 2x 567-OMNI-220C clips

### PS board

- CH-6 Using a variable resistor for R2

- CH-7 Using 7A regulator, MIC29752WWT

- CH-8 Jumper scheme for 2.5/5 v selection

- CH-9 Adding a resistor via termainals to be able to adjust rectifier 5V
- CH-10 Removing R4 (assume will always use a choke)
- CH-11 Adding a terminal block across C6 to allow for boutique rectifier capacitor



## TODO

- Fix footprint of heat sink; check to make sure it's not too close to tube




## Other options

10-mm pitch terminal blocks - partsconnextion CONNEX-80629 or Dinkle DT-55-B01W-XX



## Changelog

2026/12/23 - Removed B- inrush (not needed);  Added fuse clips for OPT
2026/12/24 - initial layout



