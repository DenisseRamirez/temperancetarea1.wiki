# Get the Temperance SPARC going!
The Temperance SPARC Version 1.0 is only available for the PIC18F4550. Future versions will include more devices. Until then, you need the following hardware and software:
- [PICkit™ 3 In-Circuit Debugger/Programmer](https://www.microchip.com/developmenttools/ProductDetails/PG164130#additional-summary)
- [PICkit 3 Stand Alone Programmer App v1.0](https://www.microchip.com/development-tools/pic-and-dspic-downloads-archive)

## 1. Connect the PICkit™ 3 to the PIC18F4550
Refer to the following image to connect the microcontroller with the programmer.

[[https://github.com/DenisseRamirez/temperancetarea1/blob/master/Media/WIKI_IMAGE_PICKIT3.png]]
[[https://github.com/DenisseRamirez/temperancetarea1/blob/master/Media/WIKI_IMAGE_PIC_PINOUT.png]]
## 2. Connect the PICkit™ 3 to the computer
Use a mini-USB to USB cable to connect both devices. Run the PICkit 3 Stand Alone Programmer App v1.0. If the steps were done correctly, the program should detect the PICkit™ 3:

[[https://github.com/DenisseRamirez/temperancetarea1/blob/master/Media/WIKI_IMAGE_PROGSS.png]]
## 3. Download Temperance SPARC
Save the [.hex file](https://github.com/DenisseRamirez/temperancetarea1/releases) in a known directory.
## 4. Write the .hex file into the PIC18F4550
Go back to PICkit 3 Stand Alone Programmer App v1.0, pres CTRL + I and choose the .hex file. Once it is loaded, click on Write.

[[https://github.com/DenisseRamirez/temperancetarea1/blob/master/Media/WIKI_IMAGE_PROGSS2.png]]

Temperance SPARC is ready to go.