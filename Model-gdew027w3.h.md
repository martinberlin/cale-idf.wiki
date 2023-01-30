* Size: 176 * 264
* Inches: 2.7
* Buffer size: 5808
* Controller: **IL91874**
* Status: **Working** 
* Partial update: Works great
* RES value: 4.7 Ω

[![logo-Goodisplay](https://user-images.githubusercontent.com/2692928/197335219-98af849e-a868-44fa-afab-60ea70cca1b8.jpg)
Buy this 2.7" epaper here](https://www.good-display.com/product/235.html)

Important to know this older Model gdew027w3 uses a RES value of 4.7 Ohm. Using a 3 Ohm will deliver the wrong voltages for this display and nothing is broken, but you will see the epaper mostly black. It generates the right ones again switching to 4.7 Ω

![Test in main.cpp](https://user-images.githubusercontent.com/2692928/83935803-6007c180-a7bd-11ea-94b0-34f8b97cbde7.jpeg)

### Comments

This is the epaper that the Lilygo TTGO T5S models use.
The  2.7” active area contains 264×176 pixels, 4 Grayscale, and has 1-bit white/black full display capabilities. It needs help with fixing/testing if you want to collaborate.
Being tested in branch: **refactor/oop**

### Tech specs

[Check Good Display product page](http://www.good-display.com/products_detail/productId=319.html)
[IC Driver IL91874 v0.3 (pdf)](https://storage.luckycloud.de/d/3d3bfde36f7744cb90d5/files/?p=/IL91874_V0.3.pdf)

### Aditional information about 2.7 inch for models with touch display

One option is to use the DESPI-V3 small PCB adapter from Goodisplay. But be aware that is only for touch or for SPI. Not for both!
[SPI interface with touch specifications](http://www.e-paper-display.com/DESPI-V3.0%20Specification288f.pdf?method=picker&flag=all&id=16d1f900-f95a-4fe3-afc4-f0e67dc5301b&fileId=850&v=1.zip) A better option is just to get a 6 wire FPC adapter to pins and wire it yourself.

If you want to use the touch function please check the [2.7 Touch version](https://github.com/martinberlin/cale-idf/wiki/Model-gdew027w3T.h-(Touch))