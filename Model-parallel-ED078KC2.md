* Size: **1872 * 1404** 7.8"  16 levels of gray
* IC controller: [IT8951](IT8951-Eink.com-16-bit-parallel-controllers)
* Parallel 16 bit (Cannot be controlled by EPDiy so far)
* Buffer sent by: ESP32 using SPI at 24Mhz
* Status: In development and tracked in [issue #45](https://github.com/martinberlin/cale-idf/issues/45)
* Buffer size: 1314144 bytes (1.3 MB) 2 pixels per byte
* Requirements: ESP32 with PSRAM only. This buffer is instantiated directly on the external RAM.

![ED078KC2](https://user-images.githubusercontent.com/2692928/133589509-cf2cd96d-dbe3-432f-b988-e30e54713df4.png)