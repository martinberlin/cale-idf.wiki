## CALE-IDF wiki

**E-paper component driver for the ESP-IDF framework and compatible with ESP32 / ESP32S2**

## Latest news

- Martin is on holidays till 13 th July. So in the next two weeks there will be no support.
- New class gdew075T8 (640*384) is added to the supported epaper displays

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

Both in b/w and with their Black/Red Black/Yellow variants. A little note about this two.

It come my attention that I asked for the Controller for a 12.48 inches epaper to Waveshare and I got the following response: 

"We are unable to offer you data about the IC controller of the e-paper, according to our engineer."

I researched a bit more and of course I found what controller it uses. But I also realized that Waveshare, a brand I respect, and that I'm also frequent client purchasing epapers really adds components to this epapers but the manufacturer is Good Display. That's the reason that GxEPD classnames all start with GDEW*.

And it's alright like this. There is no shame in adding value to a product and reselling it, specially when I prefer to pay extra, than to make a complex PCB and all the testing it requires. So please Waveshare, next time a developer asks for technical documentation, instead of replying with an Engineeer obscure response just send me the link to the provider of your epaper. In case my presumptions are invalid, please contact me, and I will update this text accordingly.

If this sparks your interest you can read more about this EPD driver in the [CALE-IDF section](https://github.com/martinberlin/cale-idf/wiki/CALE-IDF). 

Please note this is meant to work only with ESP-IDF if you are using Espressif32-Arduino framework just check out [GxEPD](https://github.com/ZinggJM/GxEPD) library that has many good examples and supports most common Eink displays.