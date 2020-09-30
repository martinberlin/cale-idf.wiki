* **main/deep-sleep-clock-v2.cpp** [Demo epaper deesleep clock](https://github.com/martinberlin/cale-idf/wiki/Demo-epaper-clock)
* **main/demo-touch.cpp** Touch demo using Good display: GDEW027W3-T 
![Touch short video with GDEW027W3-T](https://user-images.githubusercontent.com/2692928/94661605-938bd000-0307-11eb-95b3-28bbb68c68bb.png)

[Demo Video](https://twitter.com/martinfasani/status/1310294140329041921) was made using the Arduino ESP32 library that is now being adapted to ESP-IDF
* **main/demos/cale-sensor.cpp** This demo shows how to add a RISING interruption that triggers an image download and render in the epaper. Is though to be used in gallery expositions that want to have an interactive device.
* **main/demos/demo-fonts.cpp** A very easy sketch to show how to load different fonts using Adafruit GFX
* **main/cale.cpp** [CALE is our Web-service](https://cale.es) to deliver BMP images or JPG to your WiFi devices. Has HTML edition/ Calendar rendering and also the possibility to add a Gallery so your epaper requests every time the next image