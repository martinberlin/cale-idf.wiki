* **Size:** 1304 * 984, 12.48 inches **Colors:** B/W
* **Manufacturer:** Waveshare (Added electronics/ESP32 support) / Good Display ([GDEW1248T3](http://www.e-paper-display.com/products_detail/productId=414.html) epaper)
* **Controller:** IL0326 (_Note below)
* **Status:** Implemented. Works stable, tests passed,  merged in [CalEPD in version>=0.9.2](https://github.com/martinberlin/CalEPD)
* **Partial update:** Not sure if it can be done, and even if it could, it will be a hard mission considering that the areas need to be calculated in the 4 areas of the display.

![12.38 inches epaper display](https://storage.luckycloud.de/thumbnail/3d3bfde36f7744cb90d5/1024/Waveshare/12.48/Waveshare-12.jpg)

This is an 12.48 inch 4 Grayscale E ink E paper display panel with two FPC interfaces, 1304*984 resolution. An integrated circuit contains gate buffer, source buffer, interface, timing control logic, oscillator, DC-DC, SRAM, LUT, VCOM, and border are supplied with each panel.

**_Note:** Discovered in Good Display product page since Waveshare won't provide it. I guess has more than one IL0326 internally but check on Good Display PDF. Waveshare has nice hardware but the support is sadly not at the level of the things they manufacture.

**Important:** This big display uses a buffer of 160 Kb of DRAM. Dynamic Random Access Memory. So if you will add more things that use DRAM then you will be out very shortly. Hint: Use external PSRAM to do something with this display or a very short and simple program.

### Stats

v1 before SPI optimization (Toggling CS line on every byte)
```
3098 _wakeUp settings+send Buffer
4710 _powerOn
7809 total time in millis
```

**Note** On the manual, it says send byte per byte, but it seems it's possible to toggle Chip Select and send more than 1 byte optimizing communication speed.

v2 after sending complete lines to each Epd slave. Check the [SPI optimization page](https://github.com/martinberlin/cale-idf/wiki/About-SPI-optimization)
```
794 _wakeUp settings+send Buffer (NOTE: 2.3 seconds saved)
4715 _powerOn
5509 total time in millis
```
Please be aware that this display is actually 4 epapers combined that use a different Chip Select+ Busy pin each. DC pin and Reset are shared 2 on the top and 2 on the bottom like in the schema below. So it needs to be instantiated with a different IO class than the other displays. We left an sdkconfig example with the default GPIOs for ESP32devkitC that are already set to be compatible with the [manufacturer's own](https://github.com/martinberlin/esp32-epaper-12.48-waveshare#wifi-config-and-gpios-as-defined-by-waveshare). Just copy it from the [config-examples](https://github.com/martinberlin/cale-idf/tree/master/config-examples): 

    cp config-examples/sdkconfig_Wave12I48 sdkconfig

To include it in your C++ program: 

```c++
#include "wave12i48.h"
Epd4Spi io;
Wave12I48 display(io);
```

### Remarks

This display it's a quite complex construct and it holds also an impressive pixel buffer of 160392 bytes. Hats off to Waveshare to make this PCB to support ESP32!  Please be aware that this big _buffer[160392] is allocated in DRAM so if you really want to make something with this, that connects to WiFi to read sensors, and prints custom text and graphics. Well then you will be out of DRAM!   So use a Wroover or an external PSRAM. That is already out of my domains, since it depends on what kind of Firmware you are doing as a developer.

**This class simply abstracts all this complexity so it can be used just like the other models. Just treat it like a single epaper display.**

[Test video after getting GFX working](https://twitter.com/martinfasani/status/1271592773079138304)

**Waveshare drawing with composite epaper display and SPI reference**
![12.48" Epaper SPI reference](https://user-images.githubusercontent.com/2692928/84562705-d5900680-ad56-11ea-942d-166d57913cd9.png)

**Carlos Fasani, my partner guess on how this Epaper display is internally wired**
![Waveshare 12.48" Epaper display wiring](https://storage.luckycloud.de/thumbnail/3d3bfde36f7744cb90d5/1024/Waveshare/12_48_waveshare_wiring.png)

[Good display sample code for GDEW1248T3](http://www.e-paper-display.com/download_detail/downloadsId%3d695.html)