* Size: 400 * 300 4.2"
* Controller: IL0398
* Status: Working correctly
* Tested on ESP32 / ESP32S2

### Stats

This time in milliseconds was tested in a S2, and it's v1.0 without optimization, sending a byte at time with SPI and toggling the Chip Select (SS) state.
v1 original version GxEPD style
```
3210 _wakeUp settings+send Buffer
2006 _powerOn
5217 total time in millis
```

v2 using [SPI optimization](https://github.com/martinberlin/cale-idf/wiki/About-SPI-optimization)
```
2569 _wakeUp settings+send Buffer
2007 _powerOn
4577 total time in ms (640 milliseconds optimized)
```

![Gdew042t2 400x300](https://user-images.githubusercontent.com/2692928/83839777-3ab37e80-a6fd-11ea-9dcb-35e392b2f860.jpeg)