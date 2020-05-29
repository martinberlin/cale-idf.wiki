Please note we added the weird name of Model.h to the pages of this Wiki so you can simply copy and paste it directly to your C++ files.
To add the right Class of your display model you just have to include it in the cpp file:

    // Should match with your Epaper module, size 
    #include <gdew027w3.h>

With only that line the class is ready to be instantiated: 

    EpdSpi io;
    Gdew027w3 display(io);

Please read your model page to check the testing details and results for each display. Check specially that the status is working before implementing it.
If you want to help in models folder there is a subfolder called "broken" where classes that didn't make the display refresh correctly land.

We will create a new Wiki page for each model adding part of our process to get them working and also comments on different settings along with technical details like:
 Size, Buffer, Controller, etc. 
 Buffer calculation: If it's not given calculate it like model Size (Width*Height/8)
Credits go to Jean-Marc Zingg for his long year's research and working drivers for all these eink displays. I just want to add more information and if possible add links to PDF on a server in the cloud to ensure that they are not broken.