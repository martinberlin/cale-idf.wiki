Recently we got a new batch of epapers and we are adding them in branch **develop** that will be soon merged. Hopefully right after Espressif launches their new IDF framework version 5 in all platforms.

New epapers will be classified by brand name, in this case starting from Good-Display, and also added in the WiKi like that. They will also be placed in a new directory called goodisplay/ so it's easier to find and implement in your code.
Here are the first batch which is already full implemented in **develop** branch:

* [7 color ACEP GDEY073d46 800x480](https://github.com/martinberlin/cale-idf/wiki/Good-Display-7-color-gdey073d46.h)
* [GDEY0154d67 1.54" 200x200](https://github.com/martinberlin/cale-idf/wiki/Good-Display-gdey0154d67) with 4 Grays support
* [GDEY0213b74 2.13" 122x250](https://github.com/martinberlin/cale-idf/wiki/Good-Display-gdey0213b74) with 4 Grays support and partial update
* [GDEY027T91 2.7" 176x264](Good-Display-gdey027T91) with 4 Grays support and partial update 
* 2 more to come in the next days

Important to note that color epapers usually do not have partial update support. 

And some of this new 4 grays might still not supporting correctly partial update, still there are corrections to be made, and they are not easy peasy since they require hours of testing (That I don't have)