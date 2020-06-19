# Phaser

Quad channel 1GS/s RF generator card with dual IQ upconverter and dual 5MS/s ADC and FPGA in EEM form factor

Design files (schematics, PCB layouts, BOMs) can be found at [Phaser/releases](https://github.com/sinara-hw/Phaser/releases).

##  Overview

Initial spec for Phaser

- 4 channels of 1GSPs 14-bit parallel DAC 
- dual IQ mixer + 4GHz VCO + PLL
- Same DAC AFE as Urukul
- 2 channels of 5MSPS ADC, using a 2-channel version of Sampler/BaseMod
- Artix FPGA, probably same as Kasli 
- Clocking same as Urukul, but add a PLL to generate the DAC sample clock
- 2 EEM connectors

top view
![](https://user-images.githubusercontent.com/4325054/75609757-83aad400-5b0b-11ea-8fe7-7b3fab54664c.jpg)

bot view
![](https://github.com/sinara-hw/Phaser/blob/master/DOC/Phaser-bot.png)