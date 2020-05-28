Please note we added the weird name of Model.h to the pages of this Wiki so you can simply copy and paste it directly to your C++ files.
To add the right Class of your display model you just have to include it in the cpp file:

    // Should match with your Epaper module, size 
    #include <gdew027w3.h>

With only that line the class is ready to be instantiated: 

    EpdSpi io;
    Gdew027w3 display(io);

Please check each page where the testing details and results for each display will be published.

Credits go to Jean-Marc Zingg for his long year's research and working drivers for all these eink displays. I just want to add more information and if possible add links to PDF on a server in the cloud to ensure that they are not broken.