* Size: 104 * 212, 2.13 inches 
* Controller: SSD1680Z
* Status: 4 gray mode being implemented 
* Partial update: works but needs to be adjusted 


[![logo-Goodisplay](https://user-images.githubusercontent.com/2692928/197335219-98af849e-a868-44fa-afab-60ea70cca1b8.jpg)
Buy this 2.13" epaper here](https://www.good-display.com/product/391.html)

Still being implemented 
https://user-images.githubusercontent.com/2692928/198814097-cbae348b-2a68-4aa3-af7d-4da928867a7c.MOV

### Implementation example 

```C
#include "goodisplay/gdey0213b74.h"

// FONT used for title / message body - Only after display library
#include <Fonts/ubuntu/Ubuntu_M12pt8b.h>
EpdSpi io;
 
gdey0213b74 display(io);

void app_main()
{
   display.init();
   display.setCursor(4, 10);
   display.setTextColor(EPD_WHITE);
   display.setFont(&Ubuntu_M12pt8b);
   display.println("Hello GitHub");
   display.update();
}

```


