* Size: 122 * 250, 2.13 inches 
* Controller: SSD1680Z
* Status: 4 gray mode is [not working as described](https://www.good-display.com/news/135.html) by Goodisplay. Took a deep look in [SSD1680Z datasheet](https://v4.cecdn.yun300.cn/100001_1909185148/SSD1680.pdf) and in their examples but no luck
* Branch: idf_v5
* Partial update: works but needs to be adjusted. Is being executed at the moment in a place in RAM that is 50px below expected, making a copy of the contents above (Don't use for now)

Note that new models that are added from Good-Display.com will be now entitled Good-Display in the Wiki to put them in a closer place in the menu.
Until this 4 gray matter is resolved for me this epaper does not have 4 gray mode. Simply using the Red buffer that in this model is supposed to handle grays has no effect at all. Also doing a:


```C
    IO.cmd(0x26); //RAM1 buffer: SPI2
    for(i=0;i<bufferLenght;i++) {
        IO.data(0xFF);
    }
```

Has absolutely no effect in the display rendering. Unless there is a tech update in next weeks I will be dropping 4 gray support on this model.

[![logo-Goodisplay](https://user-images.githubusercontent.com/2692928/197335219-98af849e-a868-44fa-afab-60ea70cca1b8.jpg)
Buy this 2.13" epaper here](https://www.good-display.com/product/391.html)

Still being implemented 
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
}

```


