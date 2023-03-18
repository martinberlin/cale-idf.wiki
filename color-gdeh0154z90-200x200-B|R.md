* Size: 200 * 200, 1.54 inches Black/Red
* Controller: SSD1681
* Status: Working
* Partial update: Not supported in any color epaper
* Requested in [Issue 47](https://github.com/martinberlin/cale-idf/issues/47)
* Similar model only black is [gdeh0154d67](https://github.com/martinberlin/cale-idf/wiki/Model-gdeh0154d67.h) 
* Contributed by [@thebino](https://github.com/thebino)

![logo-Goodisplay](https://user-images.githubusercontent.com/2692928/197335219-98af849e-a868-44fa-afab-60ea70cca1b8.jpg)

Does not seem to be available anymore in Good-Display.com and replaced by GDEH0154Z90

Preview:
![gdeh0154z90](https://user-images.githubusercontent.com/2692928/131973733-5795b6ba-2743-4efe-8176-7ba971ba37d1.jpeg)

### Implementation example:

```c
#include <color/gdeh0154z90.h>
EpdSpi io;
Gdeh0154z90 display(io);

void app_main(void)
{
   printf("CalEPD version: %s\n", CALEPD_VERSION);
   display.init(false);
   display.println("Hello World");
   display.setTextColor(EPD_RED);
   display.println("This is RED");
   display.update();
}
```