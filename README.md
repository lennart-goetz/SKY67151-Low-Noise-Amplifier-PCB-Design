# SKY67151-Low-Noise-Amplifier-PCB-Design
In this repo you can find my PCB Design for the SKY67151. This is a Low noise Amplifier with 34x34mm dimensions to mount into a 35x35mm tinplate housing. This Design is optimized for 1.3 GHz but can be used for a wider Frequency range. 

If you want to build this yourself, I would recommend the following:
  - upload the prod_files.zip to jlcpcb
    - Select 4 Layer, FR4 and 1.6mm thickness.
    - Important: Select "specific Layer stack: JLC04161H-7628) for 50-Ohm impedance
    - if possible: Order a stencil and reflow solder the PCB
  - order the following parts:
    - 1x SKY67151
    - 2x CON-SMA-EDGE-S
    - 1x Würth 691502710002 connector
    - 1x 0402 L 1.8nH
    - 2x 0402 L 8nH
    - 1x 0402 C 20pF
    - 3x 0402 C 56pF
    - 1x 0402 C 1.8pF
    - 1x 0402 C 1nF
    - 2x 0402 C 10nF
    - 1x 0402 R 9.1k Ohm
    - 1x 0402 R 330 Ohm
    - 1x 0402 R 0 Ohm
   
For the 0402 components I would recommend to order at least twice the amount of pieces. These components are very small and are lost easily during the soldering process. It is important to select Components that are designed for high-frequency operation (low parasitics). Please check the data sheet and make sure the Self-resonant-frequency (SRF) of the Inductors and capacitors is higher than 1,3 GHz

![schematic for the pcb](/schematic.png)

You can also find the gerber Files for the PCB in this repo:

![3D view of the PCB](/PCB1.png)
