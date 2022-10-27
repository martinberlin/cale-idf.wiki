* Size: 640 * 400 4.01"  Black/Red/Yellow/Blue/Green/Orange (7 colors)
* Controller: [SPD1656](https://www.waveshare.com/w/upload/b/bf/SPD1656_1.1.pdf)
* Status: Implemented, tested and merged in master
* [Product page](https://www.waveshare.com/4.01inch-e-paper-hat-f.htm)
* <b>Important before buying:</b> This epaper colors are very washed out if it's used in a low temperature environment. It should be only used in places that have warm temperatures (18°C and above) The models that [Good-Display offers like GEDY073D46](https://github.com/martinberlin/cale-idf/wiki/Model-7-color-gdey073d46.h) are much better color-wise.
* Refresh time: 12 seconds
* For the same technology bigger 5.65 inches check the [Wave517color class](https://github.com/martinberlin/cale-idf/wiki/Model-color-wave5i7color.h)
* [Render a color photo in this eink display](https://github.com/martinberlin/cale-idf/wiki/Model-color-wave5i7color.h#rendering-a-4-bit-per-pixel-bitmap)

![4 01inch-e-Paper-HAT](https://user-images.githubusercontent.com/2692928/108618834-9061bf80-7421-11eb-9d15-8520fff757b2.jpg)


Test code:

```c++
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "color/wave4i7Color.h"

// Single SPI EPD
EpdSpi io;
Wave4i7Color display(io);

extern "C" { void app_main(); }

void app_main(void)
{
   printf("CalEPD version: %s\n", CALEPD_VERSION);
   // Initialize class
   display.init(false);
   // Draw some colorful squares
   uint16_t rectW = display.width()/4; // For 640 = 160 pix width
  
   display.fillRect(      1, 1, rectW, rectW, EPD_RED);
   display.fillRect(rectW  , 1, rectW, rectW, EPD_GREEN);
   display.fillRect(rectW*2, 1, rectW, rectW, EPD_YELLOW); 
   display.fillRect(rectW*3, 1, rectW, rectW, EPD_BLUE);
   // Refresh epaper
   display.update(); 
}
```

## More information and technical details

Please check the [Wave5i7color class](https://github.com/martinberlin/cale-idf/wiki/Model-color-wave5i7color.h) to read more technical details about colors and how GFX / epaper buffer work together. 

## Color reference and epaper buffer

Every pixel in the epaper buffer takes 4 bits. Technically 3 will be enough but they make it 4 so it's easier for programming. So every byte holds 2 pixels.

```
Color 	BIN 	HEX
Black 	0b0000 	0x0 	
White 	0b0001 	0x1 	
Green 	0b0010 	0x2 	
Blue 	0b0011 	0x3 	
Red 	0b0100 	0x4 	
Yellow 	0b0101 	0x5 	
Orange 	0b0110 	0x6
```

**Example 2 bytes: 4 color pixels**

```
Data 	0 0 1 0 | 0 1 0 1   0 1 0 0 | 0 1 1 0 				
Colors  Green     Yellow    Red       Orange       
Byte 	0x25 	            0x46
```   