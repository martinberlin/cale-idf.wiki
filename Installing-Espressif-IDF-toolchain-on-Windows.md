Since many developers use Windows as operative system I though it will be a nice act, to make a simple guide with some screenshots, showing how to set things up in a simple way.
For the sake of clarity wanted to mention I used to test this Windows 10 and I don't have an idea how is with other versions since I'm a Linux user and was never interested in buying a Windows License. So the screenshots might not match your version but it should be a similar process.

### First things first, what are we installing?

> **ESP-IDF is Espressif's official IoT Development Framework for the ESP32, ESP32-S, ESP32-C and ESP32-H series of SoCs. It provides a self-sufficient SDK for any generic application development on these platforms, using programming languages such as C and C++**

As a resume from my side, this Framework will let you build, compile and flash Firmware to your ESP32 family of chips. 
ESP-IDF requires some prerequisite tools to be installed so you can build firmware for supported chips. The prerequisite tools include Python, Git, cross-compilers, CMake and Ninja build tools.
There is a guide and links here to download the IDF framework:
https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/windows-setup.html

### Pre-requisites

Make sure you have at least **3GB free**. The installer says about 2 GB depending on your selection but if you start downloading repositories and building stuff, you need more than that!

![logo_windows_install](https://user-images.githubusercontent.com/2692928/198870067-80110f93-405e-4474-87c8-e9678ec1e794.png) To start click on Windows installer download and then select one of the options:

![Installer_options](https://user-images.githubusercontent.com/2692928/198870139-206039b9-3c01-4f07-a596-d263d537658a.jpg)

I selected there the ESP-IDF 4.4 Offline installer, since I don't want any IDE, and usually use Microsoft VSCODE (That works in Linux also)
Once it's downloaded we can just select the language of choice and start installing it. As you can see this will install: 

- GNU Compiler Collection (GCC) -> This is what compiles our C / C++ code into binary so a MCU can run it
- GNU development tools ("binutils")
- GNU Debugger ("gdb")
- OpenOCD
- KConfig Frontends -> This is what opens a set of options called menuconfig (That is kind of standard and also used for example to select the options when you compile a Linux kernel)

You need to accept the agreement to install this and keep forward. Depending on your configuration, you might get:
* Checking "Long Paths Enabled" in Windows registry  [WARN] -> Just let them run Powershell apply this fix for you and keep on

Then comes the select components, that you can leave all by default, I'm installing this in a computer that is not mine so I choose only what is needed:

![IDF_select_components](https://user-images.githubusercontent.com/2692928/198870608-086f436a-2491-4377-a8d8-a8dd82196302.jpg)

Make sure that you select the right MCU, for example if you have ESP32 S2 or S3, select that version otherwise you won't be able to build your Firmware with that target.
After doing that it might be a good moment to arm yourself with patience and grab a cup of good coffee.

![cafe](https://user-images.githubusercontent.com/2692928/198870871-bad9abcf-4dc5-4f30-b24b-564068720c14.jpg)

Be warned that some warning pop-ups might come since this will install some stuff using Powershell, so it will ask if you trust Espressif Systems, I don't since I trust only my mother but still I said yes to avoid more pop-ups coming.
Then at the end you will be prompted to add this to Powershell and command prompt, plus adding Windows Defender exclusions, which I said yes again to all since like that you won't be bothered when you want to build your firmware.

To finish this will open a command terminal and install the ESP-IDF tools to your PATH, meaning it will be accessible from any directory.
![welcome-to-IDF](https://user-images.githubusercontent.com/2692928/198871093-fe0c972d-7d1d-4409-9fab-d2acd8589064.jpg)

And that was easy peasy right?
But let's not go so fast, cowboy (or the feminine version of that ;) now let's take some extra time and learn some of the commands that you need plus at the end let's flash some Hello World, or flash a LED so you can brag about it in Twitter now that you have Elon Musk attention.







