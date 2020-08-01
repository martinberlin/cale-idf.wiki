* Size: 148 * 72 Inches: 1.1
* Buffer size: 148 * 72 / 4 every pixel has 4 bits
* Gray levels: 4
* Controller: UC8156
* Status: Working
* Partial update: Working perfectly
* Manufacturer: [Plasticlogic.com](https://www.plasticlogic.com/products/displays/displays-with-ultrachip/1-1-inch-display)
* [demo video](https://youtu.be/1KEpe8OyaMc)

The 1.1″ Lectum display is a flexible active-matrix EPD with Ultrachip UC8156 single chip EPD controller, integrated drivers and power management. It supports 148 x 70 pixels.
The technology of this epapers is very modern and they refresh super fast this one taking less than half a second. They also support 3 levels of gray plus white and partial refresh. A demo is available, just update main/CMakeLists.txt to compile the plasticlogic demo uncommenting:

    SRCS "demo-epaper-plasticlogic.cpp"

Compiling any demo first requires runnning first:

    idf.py menuconfig

And editing the Display configuration referencing the GPIOs you have wired to the SPI display interface. Keep in mind that the MOSI, RST and CLOCK pin should be output pins. In the folder config-examples we left some demos of pin configurations that are proved to be working.

This Epd was tested with the SPI interface from Paperino that has a Bosch accelerometer connected to CS2 and being read via MISO pin, but at the moment this is still not implemented. My main focus was to make the Epaper driver work first. 
One cool feature of this controller is that uses a 4 wire SPI and returns a display size ID using MISO. This could work theoretically to make a class supporting more than one display or to validate that you are using the right class for the Epaper.

## Commands/Data need to be atomic without DC pin

Since this 4 wire SPI has no Data Command pin, the data should follow the command in a single transaction, it cannot be sent in a transaction followed by a next one with data. As an example this is how the initial commands are sent:
![MOSI wakeup](https://user-images.githubusercontent.com/2692928/89092570-45b02580-d3b3-11ea-9df4-4fd29dba4a18.png)

And this is temperature query, data incoming via MISO pin:
![MISO read temperature](https://user-images.githubusercontent.com/2692928/89092600-6ed0b600-d3b3-11ea-9367-7ea77ec1131d.png)

This should work both on ESP32 and esp32S2 provided you are on IDF Version >= 4.0

Many thanks to Robert from [Paperino project](https://github.com/RobPo/Paperino) for sending two Epaper samples to my studio in Berlin.

