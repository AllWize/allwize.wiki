You have two ways to install the AllWize library on a PlatformIO project: either manually from the command line or as a project dependency. The second way is the recommended one since it allows to define your project dependencies so anyone will be able to build it at any time.

## Install library manually

[PlatformIO Core](https://platformio.org/install/cli) provides a command line interface (CLI) tool with multiple options to access the different features provided by PlatformIO. One of these features is the library manager. 

Search the library:

```
$ pio lib search AllWize
Found 1 libraries:

AllWize
=======
#ID: 5804
Arduino-compatible library to interface RC1701HP-OSP/WIZE radio modules

Keywords: wize, radio, radiocrafts, wmbus4
Compatible frameworks: Arduino
Compatible platforms: Atmel AVR, Atmel SAM, Espressif 32, Espressif 8266
Authors: AllWize.io, Xose Pérez

```

To install the library use the `install` command from the root of your PlatformIO project:

```
$ pio lib install AllWize
Library Storage: /home/allwize/workspace/mhz16/.piolibdeps
Looking for AllWize library in registry
Found: https://platformio.org/lib/show/5804/AllWize
LibraryManager: Installing id=5804
Downloading...
Unpacking  [####################################]  100%
AllWize @ 1.0.1 has been successfully installed!

```

This method will install the library so it can be used from your code but it will not add it as a dependency of the project. Check the following section to know why you should add it as a dependency.

## Define library dependency

You can install any library available in the library manager using the method above. But, unless you are testing something, you will probably hand your code to someone else (client, tester, community,...). If this is the case you will want to have a way to define your project dependencies.

A PlatformIO project is defined in the `platformio.ini` file in the root of the project. That file hold information about platforms, frameworks, building settings,... and also library dependencies. This will be the preferred way to define you project dependencies.

```
[env:leonardo]
platform = atmelavr
board = leonardo
framework = arduino
build_flags = -DALLWIZE_DEBUG_PORT=SerialUSB
lib_deps =
    AllWize
    SoftwareSerial
```

In this case you are defining a project to be build for an Arduino Leonardo using the Arduino framework, it will automatically install the latest version of the AllWize and SoftwareSerial libraries and we are enabling serial debug over the USB port from the AllWize library.

