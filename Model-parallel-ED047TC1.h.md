* Size: **960 * 540** 4.7"  6 levels of gray
* Controller: Unknown
* Dimensions: 11.4 * 6.3 CM (About 4 mm height including epaper)
* [Product page](https://www.aliexpress.com/item/1005002006058892.html)
* Status: Implemented and merged in master (Check note below about partial update)
* Refresh time: 600 milliseconds
* Communication protocol: Parallel with 8 data lines
* Partial update is still being tested and only added in **feature/27-i2s-data-bus** branch
* Touch interface is still in development ([Reference from Lilygo demo here](https://github.com/Xinyuan-LilyGO/LilyGo-EPD47/blob/master/examples/touchtest/touchtest.ino))

This super fast parallel epaper was sent to our studio by [LILYGO](http://www.lilygo.cn/products.aspx?TypeId=50031&fid=t3:50031:3).
The implementation is done using as a base [EPDiy component](https://github.com/martinberlin/cale-idf/wiki/Parallel-epapers-driven-by-Epdiy-with-I2S-Data-bus).

## Product description and internal GPIOs

This 4.7-inch version continues the low-power design, the sleep mode current is about 170uA, and two optional battery modes are designed on the back. A 6pin touch screen interface is reserved as an optional accessory to facilitate your application. The touch screen is coming so it will take some weeks to implement it in the class like we already did with [2.7" from Goodisplay](https://github.com/martinberlin/cale-idf/wiki/Model-gdew027w3T.h-(Touch)).

There are 5 buttons reserved on the side, 3 of which are custom buttons, which can define functions flexibly. One is the reset button.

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

## Analysis of pixel buffer

The challenge that is still pending is to implement partial update. For that we need to crop and extract a small buffer area from the big buffer. The image below is the start of the analysis to implement this:

![parallel_buffer](https://user-images.githubusercontent.com/2692928/107199615-f5b3ba80-69f6-11eb-85f7-cffbd43fdbe4.png)