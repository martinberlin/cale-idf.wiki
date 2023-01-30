* Size: 122 * 250, 2.13 inches 
* Controller: [SSD1680Z](https://v4.cecdn.yun300.cn/100001_1909185148/SSD1680.pdf)
* 4 gray mode: Implemented. Use **setMonoMode(false)** to check it out
* Partial update: works but needs to be adjusted. Is being executed at the moment in a place in RAM that is 50px below expected, making a copy of the contents above (Don't use for now)
* RES value: 3 Ω

Note that new models that are added from Good-Display.com will be now entitled Good-Display in the Wiki to put them in a closer place in the menu.

[![logo-Goodisplay](https://user-images.githubusercontent.com/2692928/197335219-98af849e-a868-44fa-afab-60ea70cca1b8.jpg)
Buy this 2.13" epaper here](https://www.good-display.com/product/391.html)

![gdey0213b74 epaper](https://user-images.githubusercontent.com/2692928/199023112-7d642b06-087d-4dca-943f-87c86c48e32c.png)


Still being implemented. Thanks Good-Display for the assistance on this! 
https://user-images.githubusercontent.com/2692928/198814097-cbae348b-2a68-4aa3-af7d-4da928867a7c.MOV

### Implementation example 

```C
#include "goodisplay/gdey0213b74.h"

// FONT Adafruit GFX - Only after display library
#include <Fonts/ubuntu/Ubuntu_M12pt8b.h>

EpdSpi io;
gdey0213b74 display(io);

void app_main()
{
   display.init();
   display.setCursor(4, 10);
   display.setTextColor(EPD_BLACK);
   display.setFont(&Ubuntu_M12pt8b);
   display.println("Hello GitHub");
   display.update();

   // Add a 4 Gray demo
   display.setMonoMode(false); // 4 grays slower update
   uint8_t xCircle = display.width()/2;
   display.fillScreen(EPD_WHITE);
   display.fillCircle(xCircle,31, 30, EPD_DARKGREY);
   display.fillCircle(xCircle,81, 30, EPD_LIGHTGREY);
   display.fillCircle(xCircle,121, 30, EPD_BLACK);
   display.fillCircle(xCircle,171, 30, EPD_WHITE);
   display.setCursor(4, 140);
   display.setTextColor(EPD_LIGHTGREY);
   display.println("4 GRAY");
   display.update();
}

```


