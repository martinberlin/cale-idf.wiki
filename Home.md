## CALE-IDF

E-paper component driver for the ESP-IDF framework, compatible with ESP32 / ESP32S2

This is the start of a C++ component for ESP-IDF that can be used as a library for Epaper displays. My intention was to create a library similar to GxEPD but only to be used in IDF >= v.4.0 that it compiles without Arduino libraries and that it follows as much as possible modern Object-Oriented C++.

 
### Compiling

The requirement is [Espressif IDF Framework](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started) Please note that last updates are still not in master and are being done it: **refactor/oop Branch**
Make sure to check out that branch before compiling and flashing your ESP32.

If it's an ESP32

    idf.py -D IDF_TARGET=esp32 menuconfig

If it's an ESP32S2

    idf.py -D IDF_TARGET=esp32s2 menuconfig

Make sure to edit "CALE configuration" in the Kconfig menuoptions.

### Configuring the Epaper model

So far there is the only Model since this is the beginning of this component.
To use it you just have to add this 2 lines in your main.cpp 

    // This declares an SPI class
    EspSpi io;
    // Injects this io in the Display for model Gdew0213i5f (2.13" b/w)
    Gdew0213i5f display(io);

After this point, you can already call all the functions in the display component:

   display.init(true); // true to activate debug
   display.setRotation(1);
   display.fillScreen(GxEPD_WHITE);

And also the Adafruit GFX functions like: 

   //#include <Fonts/FreeMono9pt7b.h>
   display.setFont(&FreeMono9pt7b);
   display.setTextColor(GxEPD_BLACK);
   display.setCursor(20,20);
   display.println("Hello world!");

Check our cale.cpp example to see more details. 

### How to add my custom epaper class

Basically you need to copy the header class in components/CalEPD (/include) 
and also a model class that is similar to your display model (Ex. gdew0213i5f.cpp copy to yourdisplay.cpp)

If your display is already implemented by Jean-Marc GxEPD classes you can just reverse engineer it and use the same SPI commands. Warning: It's not a task for the faint of the heart!
