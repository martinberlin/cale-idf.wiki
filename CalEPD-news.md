#### October, 2020

- [Touch integration with FT6X36 component](https://github.com/martinberlin/FT6X36-IDF) In this month we focused our development efforts in adding touch to 2.7 epaper from Good Display. This has enabled for the first time, to have an epaper IDF component, that support touch and enables making an [UX on epaper for ESP32](https://twitter.com/martinfasani/status/1313811924522536960).
[A short video](https://twitter.com/martinfasani/status/1312877893001895943) showing touch integrated with the gdew027w3T class.

### September, 2020

- [Gdew0583z21](https://github.com/martinberlin/cale-idf/wiki/Model-gdew0583z21.h) Good Display 5.83 b/w/r 3 color eink added. Refresh takes like 10 seconds but the red looks amazing. No grays or partial update is supported in color models.
7.5 inch color model from Goodisplay is also added.
- [Gdew0583t7](https://github.com/martinberlin/cale-idf/wiki/Model-gdew0583t7.h) Good Display 5.83 b/w model added after testing. In the next weeks I will focus on getting grayscales and additional colors to work.

## Summer, 2020

Multi SPI epaper 12.48 class Wave12I48 is working. This epaper has Waveshare added electronics and ESP32 support. It has a 160 Kb buffer, so it leaves no DRAM for your program. Check my PSIRAM hack to replace the DevKitC with a ESP32 WROVER-B board if you want to have a working sketch with additional libraries (WiFi, download image from www, etc) Without PSIRAM only a very basic sketch can be made.