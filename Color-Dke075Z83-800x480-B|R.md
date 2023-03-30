* Size: 800x480 7.5" Colors: B/W/RED
* Brand: **DKE**
* Controller: UC8179 (Presumably since I don't have datasheet)
* Status: Implemented currently in develop branch
* Partial update: Not supported by the controller

![7.5-dke Tricolor epaper](https://user-images.githubusercontent.com/2692928/228807182-15c745db-b787-44c1-aa43-7130bd7085dc.png)

[**DKE.top** purchase link](https://www.dke.top/products/high-contrast-eink-75-inch-800x480-resolution-epaper-display-color-screens)

### Statistics

```
Sending a 48000 bytes buffer via SPI

STATS (ms)
422 _wakeUp settings+send Buffer
2002 update 
2425 total time in millis
```

Demo of photo rendered with CALE.es backend
![7 5-photo-cale](https://user-images.githubusercontent.com/2692928/228809429-23cb00ff-445c-4188-a34e-fc7d7c2ddef9.jpeg)

### Implementing it in your C++ program

```C
#include <color/dke075z83.h>
EpdSpi io;
Dke075Z83 display(io);

void app_main(void)
{
   printf("CalEPD version: %s\n", CALEPD_VERSION);
   display.init(false);
   display.println("Hello World");
   display.setTextColor(EPD_RED);
   display.println("This is RED");
   display.fillCircle(display.width()/2, display.height()/2, 150, EPD_BLACK);
   display.update();
}

```