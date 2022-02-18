# Phaser

Quad channel 1.25 GS/s RF generator card with dual IQ upconverter and dual 5 MS/s ADC and FPGA in EEM form factor

Design files (schematics, PCB layouts, BOMs) can be found at [Phaser/releases](https://github.com/sinara-hw/Phaser/releases). 
* layout variant __Phaser_Baseband__ has no dual IQ mixer
* layout variant __Phaser_Upconverter__ is populated with the dual IQ mixer. 

##  Overview

- 4 channel 625 MS/s from FPGA
- 4 channels of 1.25 GS/s 16-bit parallel DAC ([DAC34H84](https://www.ti.com/product/DAC34H84))
- dual IQ mixer + 0.3 GHz to 4.8 GHz VCO + PLL ([TRF372017](https://www.ti.com/product/TRF372017))
- 31.5 dB range digital step attenuator (like Urukul)
- 2 channels of 5 MS/s ADC, using a 2-channel version of Sampler/BaseMod
- Artix xc7a100t/15t FPGA
- Internal MMCX clock from Kasli/Clocker and external SMA
- 2 EEM connectors

## Gateware

* 5 tone 25 MS/s IQ DDS per channel in coredevice gateware
* IQ sample stream over 1.5 Gb/s EEM link
* 20x interpolation from 25 MS/s to 500 MS/s
* digital upconversion in gateware on Phaser
* deterministic latency
* interfaces to all spi buses and peripherals

https://github.com/quartiq/phaser

Norman Krackow's STFT master [thesis](https://m-labs.hk/thesis_nkrackow.pdf) and the [two](https://www.youtube.com/watch?v=TV8So8vI2Pk)
[talks](https://drive.google.com/file/d/1KMLXQ11cuyzN09dHehMQABn9zQBVsPlx/view?usp=sharing) also contain a useful introduction to Phaser.

## Photo

![](https://user-images.githubusercontent.com/4325054/75609757-83aad400-5b0b-11ea-8fe7-7b3fab54664c.jpg)

## Operational Notes
* v1.0 and v1.1 require forced air cooling ([link](https://github.com/sinara-hw/Phaser/issues/101#issuecomment-682044877)).
* For the upconverter variant, IQ modulation that involves a DC component is not supported ([link](https://github.com/sinara-hw/Phaser/issues/148)). 