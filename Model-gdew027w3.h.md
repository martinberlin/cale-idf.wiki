* Size: 176 * 264
* Inches: 2.7
* Buffer size: 5808
* Controller: **IL91874**
* Status: **Not Working** communicates and refreshes but not with the _buffer sent

Is not working in ESP-IDF with our reverse engineering of GxEPD class, need to research more, use GxEPD for this one. The controller is different than first working IC driver IL0373 and also the buffer is bigger but still, 5.8K should not be a problem

### Comments

This is the epaper that TTGO T5S models use.
The  2.7” active area contains 264×176 pixels, 4 Grayscale, and has 1-bit white/black full display capabilities. It needs help with fixing/testing if you want to collaborate.
Being tested in branch: **refactor/oop**

### Tech specs

[Check Good Display product page](http://www.good-display.com/products_detail/productId=319.html)

[IC Driver IL91874 v0.3 (pdf)](https://storage.luckycloud.de/d/3d3bfde36f7744cb90d5/files/?p=/IL91874_V0.3.pdf)