* **main/deep-sleep-clock-v2.cpp** [Demo epaper deesleep clock](https://github.com/martinberlin/cale-idf/wiki/Demo-epaper-clock)
* **main/demo-touch.cpp** Touch demo using Good display: GDEW027W3-T 
![Touch short video with GDEW027W3-T](https://user-images.githubusercontent.com/2692928/94661605-938bd000-0307-11eb-95b3-28bbb68c68bb.png)

[Demo Video](https://twitter.com/martinfasani/status/1310294140329041921) was made using the Arduino ESP32 library that is now being adapted to ESP-IDF
* **main/demos/cale-sensor.cpp** This demo shows how to add a RISING interruption that triggers an image download and render in the epaper. Is though to be used in gallery expositions that want to have an interactive device.
* **main/demos/demo-fonts.cpp** A very easy sketch to show how to load different fonts using Adafruit GFX
* **main/cale.cpp** [CALE is our Web-service](https://cale.es) to deliver BMP images or JPG to your WiFi devices. Has HTML edition/ Calendar rendering and also the possibility to add a Gallery so your epaper requests every time the next image

### RainMaker WiFi provisioning demo

* In branch: [feature/42-wifi-provisioning](https://github.com/martinberlin/cale-idf/tree/feature/42-wifi-provisioning) 
* Requires for big displays an ESP32-WROVER or similar with PSRAM (>400*300 pixels or more than a 80Kb buffer)

Please find it in the directory [/main/demos/rainmaker](https://github.com/martinberlin/cale-idf/tree/feature/42-wifi-provisioning/main/demos/rainmaker) and make sure to select in the CMakeFiles the right CPP demo.
There are more instructions on the [WiKi page RainMaker WiFi provisioning](https://github.com/martinberlin/cale-idf/wiki/RainMaker-WiFi-provisioning)