* Size: 880 * 528 Colors: B/W (no grayscale support)
* Manufacturer: Waveshare
* Inches: 7.5
* Controller: Unknown
* [Specifications and SPI commands Reference (pdf)](https://www.waveshare.com/w/upload/2/27/7inch_HD_e-Paper_Specification.pdf)
* Partial update: Not implemented (we didn’t see any example)
* Status: **Implemented and tested**

![gdew075HD](https://user-images.githubusercontent.com/2692928/110679768-221a4c80-81d8-11eb-907d-8f1a485b3929.jpeg)

### Buffer size and statistics

```
Sending a 58080 bytes buffer via SPI

STATS (ms)
572 _wakeUp settings+send Buffer
2201 update 
2774 total time in millis
```

### Comments

Tracked in [Issue 35](https://github.com/martinberlin/cale-idf/issues/35) this epaper took some trial and error to get it running since the Waveshare demo file did not have the right SPI commands.
Only the black version is implemented but it won’t be hard to get the red/black working. It has a very nice resolution, costs almost the same as the V2 version 800*480, having 10% more resolution. Fonts render very nice using Adafruit GFX and our class.

### How the pixel buffer looks in this display

![Epaper buffer](https://user-images.githubusercontent.com/2692928/110684093-05344800-81dd-11eb-88e5-9524d8b96c22.png)

### Implementation test

```c
#include <gdew075HD.h>
EpdSpi io;
Gdew075HD display(io);

extern "C" {
    void app_main();
}

void app_main(void)
{
   display.init(true);     // Activate debug
   display.setRotation(0); // Optionally change rotation

   // Write something
   display.setCursor(10,100);
   display.println("CalEPD the epaper component you can trust");

   // Type display.* to discover more of the inherited GFX functions fillCircle, fillTriangle, etc
}
```
