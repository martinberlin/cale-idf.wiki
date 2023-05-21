Some time ago I had an issue in the epaper component CalEPD referring to this.
And it's good question. How I can use this C++ component if I want to use only C?

My best answer would be here:
[CalEPD Issue #2](https://github.com/martinberlin/CalEPD/issues/2) I've found a nice C graphical GFX library. 

That you can also use to send your framebuffer to an epaper display. Because if you want to use C++ then use it also in your main file and take profit from all the added functionality (Classes, inheritance, etc. etc)
Otherwise just use C. But then of course use also C components. It's not a drawback, many libraries, including all ESP-IDF components use mostly C. And you can do everything with it. Also Linus Torvalds that dislikes C++ with all his heart will be proud of you!

![C rendered framebuffer](https://github.com/martinberlin/cale-idf/assets/2692928/bf214ac2-df98-4fdb-a50d-09c2b1d96412)
_Framebuffer of this epaper was sent using a C firmware by an STM32 Microchip_
