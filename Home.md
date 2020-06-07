## CALE-IDF wiki

**E-paper component driver for the ESP-IDF framework and compatible with ESP32 / ESP32S2**

![CalEPD first tests](https://user-images.githubusercontent.com/2692928/82843034-1cb77400-9edc-11ea-959d-518692130829.jpeg)
_First Eureka moment when the 2.13" Flex display got my Buffer filled and GFX displayed_

This repository is the start of a new CALE Firmware for ESP-IDF and it's also where **CalEPD**, a component to drive epapers, is built and tested before landing in the [it's own repository](https://github.com/martinberlin/CalEPD). 

That way it can be used for another projects as a submodule. 

### CalEPD requires

[Adafruit GFX](https://github.com/martinberlin/Adafruit-GFX-Library-ESP-IDF) as a component.

### Development is still in course

I'm working every weekend and some nights in order to finish version 1.0 as soon as possible. But the good news is that the first drivers are already testeable on the last days of May 2020. And there are instructions coming so you can add your Epaper module too.

The goal is to support most [Epaper displays](https://cale.es/eink-displays) that are >= 400*300 pixeles including: 

* [Good Display >= 4.2"](http://www.good-display.com/products_list/pmcId%3d29.html)
* [Waveshare >= 4.2"](https://www.waveshare.com/product/displays/e-paper/epaper-1.htm)  

Both in b/w and with their Black/Red Black/Yellow variants.

If this sparks your interest you can read more about this EPD driver in the [CALE-IDF section](https://github.com/martinberlin/cale-idf/wiki/CALE-IDF). 

Please note this is meant to work only with ESP-IDF if you are using Espressif32-Arduino framework just check out [GxEPD](https://github.com/ZinggJM/GxEPD) library that has many good examples and supports most common Eink displays.