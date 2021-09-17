* Size: Various sizes, 6" (1448x1072), 7.8" (1872x1404 is the first to be tested) 
* Sold by: Waveshare. [Wiki link](https://www.waveshare.com/wiki/7.8inch_e-Paper_HAT), [IT8951 Datasheet](https://www.waveshare.com/w/upload/1/18/IT8951_D_V0.2.4.3_20170728.pdf)
* Controller: IT8951
* Status: Being implemented.
* Arduino ESP32 class: [GxEPD2](https://github.com/ZinggJM/GxEPD2/tree/master/src/it8951)
* Input: SPI or USB with Eink demo software. Alternatively slow I2C.
* Output: 16 bit parallel interface
* Notes: Take care when connecting epaper 40 pin FPC to the IC controller. The notation 1 - 40 in eink FPC should coincide with the PCB marks, connecting it upside down will not work and you might damage your IT8951. SPI connector is on the other side of the PCB just below the 30 pin FPC.

![it8951_einkdotcom](https://user-images.githubusercontent.com/2692928/133585257-4ca19b4a-afa5-48cc-a341-bd5980daac75.jpg)

### Pin configuration for SPI

```
GND  -> ESP32 Ground
5V   -> ESP32 usb/5v PIN 
RST  Reset pin (Low active)         -> Any Output capable GPIO 
CS   Chip select (Low active)       -> Any Output capable GPIO 
HRDY Busy stats pin (Low when busy) -> ESP32 GPIO X needs only Input capabilities
MOSI Data in for the epaper         -> ESP32 GPIO 23
MISO Data out                       -> To read device info from ESP32
CLK  Clock                          -> GPIO 18

// Check working pin configuration in config-examples/lolin32-pro 
```

If you are working with a Lipo 3.7 v battery you will need a boost up converter to feed the IT8951 with 5 volts. The 5v should be strong and exact for this configuration to work correctly. 

Remember to run

    idf.py menuconfig

And enable in Component config --> ESP32-specific --> Support for external RAM

## SPI Command & Parameters

This SPI has no DC signal to differentiate between command or data cycle, so every packet needs to contain a preable word to signalize if it's data or command. This are the preambles:

```
Packet Type    Preamble word (16 bit)
Command        0x6000 
Write Data     0x0000 
Read Data      0x1000  
```

For SPI read/write cycle please check page 25 of the Datasheet.