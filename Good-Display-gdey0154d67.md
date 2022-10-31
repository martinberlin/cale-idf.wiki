* Size: 200 * 200, 1.54 inches
* Controller: SSD1681
* Status: Working only for monochrome updates in branch **idf_5**
* 4 gray mode: Implemented. Use **setMonoMode(false)**
* Partial update: Needs to be implemented
* Similar model to [gdeh0154d67](https://github.com/martinberlin/cale-idf/wiki/Model-gdeh0154d67.h) (same controller)
* Red/Black version: [gdeh0154z90](https://github.com/martinberlin/cale-idf/wiki/Model-color-gdeh0154z90.h)

[![logo-Goodisplay](https://user-images.githubusercontent.com/2692928/197335219-98af849e-a868-44fa-afab-60ea70cca1b8.jpg)
Buy this 1.54" epaper here](https://www.good-display.com/product/388.html)

![gdeh0154d67 epaper](https://user-images.githubusercontent.com/2692928/198969013-cfb7c903-1446-4681-952c-693f3fd848a4.jpg)

### Implementation demo

```C
#include "goodisplay/gdey0154d67.h"

// FONT Adafruit GFX - Only after display library
#include <Fonts/ubuntu/Ubuntu_M12pt8b.h>

EpdSpi io;
gdey0213b74 display(io);

void app_main()
{
   display.init();
   // By default is true, set to false to check STATs difference
   display.spi_optimized = true;
   display.setCursor(4, 10);
   display.setTextColor(EPD_BLACK);
   display.setFont(&Ubuntu_M12pt8b);
   display.println("Hello GitHub");
   display.update();
}
```

### Update statistics

All times are in milliseconds. With spi_optimized set to false:

```
STATS (ms)
141 _wakeUp settings+send Buffer
1906 _powerOn
2048 total time in millis
```

With spi_optimized true by default:

```
STATS (ms)
44 _wakeUp settings+send Buffer
1905 _powerOn
1950 total time in millis
```