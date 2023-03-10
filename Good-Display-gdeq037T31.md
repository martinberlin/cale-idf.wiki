* Size: 240 * 416, inches: 3.7"
* Buffer size: 12480 bytes (No known 4 gray mode)
* Controller: UC8253 (UltraChip)
* Status: Working but still [not merged in master](https://github.com/martinberlin/cale-idf/pull/82) (Or ported to CalEPD component)
* Partial update: Not done yet

https://user-images.githubusercontent.com/2692928/224329703-c93c9720-f1f8-4c4c-9742-d6568e171bfd.mp4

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