* Size: 800 * 480 7.5 inches. Colors: B/W/YELLOW
* Class compatible with: GDEW075Z09   B/W/RED
* Manufacturer: Good display
* Controller: GD7965 (EK79655)
* [Technical documentation PDF](https://storage.luckycloud.de/d/3d3bfde36f7744cb90d5/?p=/GoodDisplay/GDEW075C64&mode=list)
* Status: Working (See note below)
* Full update time: About 15 seconds (Is super slow)
* Active Size: 163.2 x 97.92 mm / Pixel pitch: 0.205 x 0.204
* Power consumption of the refresh: 26.4 mW

[![logo-Goodisplay](https://user-images.githubusercontent.com/2692928/197335219-98af849e-a868-44fa-afab-60ea70cca1b8.jpg)
GDEW075Z09 B/W/RED](https://www.good-display.com/product/245.html)

![gdew075c64 Yellow 3 color. Z9 is the Red version, same controller](https://user-images.githubusercontent.com/2692928/91653066-4cf34d80-ea9d-11ea-984f-2ed177f87bcb.jpg)

Stats before optimization:
```
Sending a 48000 bytes buffer via SPI
STATS (ms)
3492 _wakeUp settings+send Buffer
2008 update 
5500 total time in millis
```
After sending full X line buffers in a single SPI transaction
```
2251 _wakeUp settings+send Buffer
2003 update 
4255 total time in millis
```

Note: Working. Still some strange effect on the right of the epaper, yellow is kind of desbording from the edge, like if had too much yellow ink. Other than that seems to be working correctly.
[Proof of concept video](https://twitter.com/martinfasani/status/1299963031305236481)