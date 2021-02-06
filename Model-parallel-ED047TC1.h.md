* Size: 960 * 540 4.7"  6 levels of gray
* Controller: Unknown
* [Product page](https://www.aliexpress.com/item/1005002006058892.html)
* Status: Implemented and merged in master
* Refresh time: 600 milliseconds
* Communication protocol: Parallel with 8 data lines

This super fast parallel epaper was sent to our studio by [LILYGO](http://www.lilygo.cn/products.aspx?TypeId=50031&fid=t3:50031:3).
The implementation is done using as a base [EPDiy component](https://github.com/martinberlin/cale-idf/wiki/Parallel-epapers-driven-by-Epdiy-with-I2S-Data-bus).

## Product description and internal GPIOs

![Product schematic](https://user-images.githubusercontent.com/2692928/104806606-18c4c300-57d9-11eb-8f84-9ed9f3218db4.jpeg)

```c++
// Run idf.py menuconfig-> Component Config -> E-Paper driver and select:
// Display type: LILIGO 4.7 ED047TC1
// Board: LILIGO T5-4.7 Epaper
// In the same section Component Config -> ESP32 Specifics -> Enable PSRAM
#include "parallel/ED047TC1.h"
Ed047TC1 display;

void app_main(void) {
   display.init(true);
   display.setCursor(50,100);
   // Use all inherited GFX methods: setFont, setTextColor, fillRect, fillCircle, etc*
   display.println("Hello fast epaper");
   display.update();
   vTaskDelay(2000 / portTICK_PERIOD_MS);
   display.clearScreen();
}
  
```
