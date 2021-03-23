* Size: 200 * 200, 1.54 inches
* Controller: IL3829
* Status: Working
* Partial update: Working - But needs more testing and makes ghosts in second update (Don't use till is fixed)
* Touch: For this epaper size there is a [touch panel from Good Display](https://www.good-display.com/product/1.54-inch-touch-screen,-for-1.54-inch-e-paper-display-258.html)
* Similar model to [gdeh0154d67](https://github.com/martinberlin/cale-idf/wiki/Model-gdeh0154d67.h) (d67 is newer and with SSD1681 controller)
* For the [Heltec automation model include heltec0151.h](https://github.com/martinberlin/cale-idf/blob/master/components/CalEPD/include/heltec0151.h)

### More information

Used by Waveshare in the [1.54" b/w epaper display](https://www.waveshare.com/wiki/1.54inch_e-Paper_Module)

![200x200 b/w 1.54" Waveshare eink](https://user-images.githubusercontent.com/2692928/87541764-19ea2b80-c6a2-11ea-9858-91147b8b229d.jpg)

### Touch size

Outline Size: 31x33.5 mm
Connector: 6 pin FPC (I2C + INT pin that goes Low on a touch event)
This model touch class is not implemented. But touch as component already exists and can be used also separate from the class. 

To see a model that has Touch implemented check [gdew027w3T.h](https://github.com/martinberlin/cale-idf/wiki/Model-gdew027w3T.h-(Touch))