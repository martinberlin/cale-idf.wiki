I wanted to make a short and concise Wiki page explaining how to download cale-idf repository and effectively make an epaper refresh.
First pre-requisite is to have ESP-IDF toolchain installed in your operative system. There is plenty of documentation on how to do it in Linux on Espressif official documentation and I also explained in detail [how to do it on Windows](Installing-Espressif-IDF-toolchain-on-Windows).

And to start with it we should start with learning how the [IDF build system works](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/build-system.html). Sorry about that if you wanted a quick start but using a toolchain has a learning curve and you cannot run if you didn't learn to walk. You need to dig some time on this just as everyone does when learning something new, and that means that for 2 or 3 days you will not flash anything, you will just try to understand concepts before starting hands on.

That is my way to do it, of course if you want to do it the cowboy way, you might right start flashing stuff without understanding how anything works and just go through IDF examples. That's another way to do it. And everyone has to choose what is the best since there are no perfect formulas. But the **build system is a must**. Because doing this you will be building Firmware that is basically a set of components with a C or C++ main file that is going to be used as start point to build the ESP32 program that runs in your microchip.

ESP-IDF is built on top of the [FreeRTOS operating system](https://www.freertos.org) that is a real-time OS for micro-controllers. It's not a bad idea to go into that website and get a grasp of what are the OS basic things. More than that basically ESP-IDF is a toolchain that is CMake based and uses components in order to build your Firmware. The **/components** are usually in that folder and are similar to the libraries that you installed in Arduino-IDE with the difference that this ones are components _only_ for your Firmware that are usually added to your project using *git submodules* that is a really fancy way to add libraries quasy automatically. Since adding submodules this way you are telling git, just go to this URL and download the repository in my components/NAME folder.
So instead of duplicating the code here and there, you just reference an URL in your git repository, and then people cloning this repository with the **--recursive** option is going to download your Firmware code but also your components folder with linked REMOTE components!

The IDF build system page adds a nice example of how that sums up together to do a sample project that shows the current humidity in a Web-Server:

   - The ESP-IDF base libraries (libc, ROM bindings, etc)
   - The Wi-Fi drivers
   - A TCP/IP stack
   - The FreeRTOS operating system
   - A webserver
   - A driver for the humidity sensor
   - Main code tying it all together

Now I will copy the explained parts and dig further with some extra comments:

ESP-IDF makes these components explicit and configurable. To do that, when a project is compiled, the build system will look up all the components in the ESP-IDF directories, the project directories and (optionally) in additional custom component directories. 
**Exactly that is the way it works:** Let's say we have a main/CMakeFiles that says that the entry point of your project is main/webserver.c and the required components are **humidity_sensor**. OK then IDF will build that C file but also go into **components/humidity_sensor** and build that library so it can be all linked together in your firmware.

It then allows the user to configure the ESP-IDF project using a text-based menu system to customize each component. After the components in the project are configured, the build system will compile the project.

The IDF concept to do configuration is based on the [Kconfig language](https://www.kernel.org/doc/html/latest/kbuild/kconfig-language.html), that is the same way that Linux kernel options are offered, so you can just call:

    idf.py menuconfig

And this will scan your entry point src file plus component KConfig files and add this entries to a comprehensive menu, that you can navigate with the arrow keys and change values. This values will be written to an **sdkconfig** file that is full of defines which will be the base to configure your firmware and related components.
