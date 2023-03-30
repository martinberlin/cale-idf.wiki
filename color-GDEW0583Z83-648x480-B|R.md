* Size: 648x480 5.83" Colors: B/W/RED
* Controller: UC8159
* Status: Implemented currently in develop branch
* Partial update: Not supported by the controller (Most color epapers do not support partial refresh)

[![logo-Goodisplay](https://user-images.githubusercontent.com/2692928/197337234-b99f0d74-755d-4850-a33f-c79d880bfee0.jpg)
Buy this GDEW0583Z83 epaper here](https://www.good-display.com/product/242.html)

### Statistics 

```
Sending a 38880 bytes buffer via SPI

STATS (ms)
347 _wakeUp settings+send Buffer
2001 update 
2348 total time in millis
```

Preview rendering a 4-bit Bitmap: 

![583](https://user-images.githubusercontent.com/2692928/228559863-fbb18112-d6b1-4d9f-bfa8-313c2c2c9393.jpeg)

Small issue found in certain scenarios (example when there is a lot of black tint)

![583](https://user-images.githubusercontent.com/2692928/228560691-66bbaf22-0042-4547-b731-b1e11d325dbb.jpeg)

If you look at the border where I show with the finger upper-right corner there is a White degrade to Red where is supposed to be red. But that is not unusual and many times when there is an over-population of tint some parts might be slightly off.

### C++ implementation example

```C
#include <color/gdew058z83.h>
EpdSpi io;
Gdew0583z83 display(io);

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
