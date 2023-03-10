* Size: 240 * 416, inches: 3.7"
* Buffer size: 12480 bytes (No known 4 gray mode)
* Controller: UC8253 (UltraChip)
* Status: Working but still [https://github.com/martinberlin/cale-idf/pull/82](not merged in master) (Or ported to CalEPD component)
* Partial update: Not done yet

```C

#include "goodisplay/gdeq037T31.h"
EpdSpi io;
Gdeq037T31 display(io);

void app_main()
{
   printf("CalEPD version: %s\n", CALEPD_VERSION);
   display.init();
   // Optionally:
   display.fast_mode = true; // false by default
   display.print("Hello CalEPD!");
   display.update();
}
```