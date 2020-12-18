* **Size:** 1304 * 984, 12.48 inches **Colors:** RED/B/W
* **Manufacturer:** Waveshare (Added electronics/ESP32 support) / Good Display ([GDEW1248Z95](https://www.e-paper-display.com/products_detail/productId%3d408.html) epaper)
* **Controller:** IL0326 
* **Status:** Implemented. Working on it so far printing only one color, will be merged in [CalEPD in version>=0.9.4](https://github.com/martinberlin/CalEPD)
* **Partial update:** Color epapers from Goodisplay do not support partial update
* **Requires:** An ESP32 board with PSRAM like [ESP-WROVER B: Check details](https://github.com/martinberlin/cale-idf/wiki/Model-wave12i48.h#esp32-wroover-hack-for-this-epaper)

## In development

As I don't own one of this Red/Black epapers this is being developed and tested [in Issue 22](https://github.com/martinberlin/cale-idf/issues/22) with the help of [Xeijin](https://github.com/xeijin)

![12.48 epaper Reb/Black](https://user-images.githubusercontent.com/291385/102565237-f43fd300-40d4-11eb-956d-62d4f0a865eb.png)

## SPI commands specification

Commands guide PDF is here for the [GDEW1248Z95 3 color epaper](https://www.e-paper-display.com/GDEW1248Z95%20V1.1%20Specification11a8.pdf?method=picker&flag=all&id=de105ef3-31d1-4ef1-b6a8-9b63cd4a2652&fileId=679&v=0.zip) (Page 9: Command table)

There it specifies the commands to initialize data transfer:

**0x10** is DTM1, White/Black Data

**0x13** is DTM2, White/Red Data