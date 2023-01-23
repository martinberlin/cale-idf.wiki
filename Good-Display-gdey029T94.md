* Size: 176 * 264, inches: 2.9
* Buffer size: 4736 bytes (2x additional buffers in 4 gray mode)
* Controller: SSD1680 (Solomon)
* Status: **Working** 
* Partial update: Works

[![logo-Goodisplay](https://user-images.githubusercontent.com/2692928/197335219-98af849e-a868-44fa-afab-60ea70cca1b8.jpg)
Buy this 2.9" epaper here](https://www.good-display.com/product/389.html)

### Tech specs

[IC Driver SSD1680 (pdf)](https://www.good-display.com/companyfile/101.html)

### Implementation example

Without touch:

```C
#include "goodisplay/gdey029T94.h"
EpdSpi io;
Gdey029T94 display(io);

void app_main() {
  display.init();
  display.setMonoMode(true);       // Use monochorome mode
  display.print("Hello black");
  display.update();

  display.setMonoMode(false);      // Use 4 gray mode (Which uses 2 different buffers)
  display.setCursor(10,20);        // Move text cursor to x:10 y:20
  display.setTextColor(EPD_LGRAY); // Tint color to Light gray
  display.print("Hello GRAY");
  display.update();

  // Now if you want to switch to mono mode again, that layer has still the old buffer, so doing this:
  display.setMonoMode(true);       // Switch to mono again which uses mono buffer that is still there
  display.update();                // Should print again "Hello black"
}
```