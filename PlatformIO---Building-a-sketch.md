A PlatformIO project only requirement is a `platformio.ini` file in the root of the project. This file defines the board and framework, build settings and library dependencies. There are quite a few options you can set in this file, you can check them all at the [platformio.ini documentation](http://docs.platformio.org/en/latest/projectconf.html). Most of the options have default values so a minimum configuration file can be:

```
[env:esp8266]
platform = espressif8266@1.7.0
board = esp12e
framework = arduino
lib_deps =
    EspSoftwareSerial
    AsyncMqttClient
```

In this case we are defining a build environment (you can define more than one target in the same file) for a `esp12e` board, which is a generic Espressif ESP8266 with 4Mb module. We are also saying we will be using the Arduino framework and that we will be using a couple of 3rd party libraries (EspSoftwareSerial and AsyncMqttClient).

If nothing else is defined, PlatformIO expects a certain project folder structure: a `src` folder with the code files and a `lib` folder for custom libraries. Note that if you are using a 3rd party library that's already in the PlatformIO library manager you just have to refer it in the `lib_deps` option like in the file above.

So a basic project structure could be:

```
my_project/
  libs/
    (empty)
  src/
    main.cpp
  platformio.ini
```

To build the project you just have to go to the project root folder (where the `platformio.ini` file is) and run:

```
platformio run -e esp8266
```

If there is only one environment, or you want to build them all, or you have defined a default environment with the `env_default` setting, you can just:

```
platformio run
```

And, there is a shortcut available for `platformio`, so just type:

```
pio run
```

Once your project builds successfully, you might want to flash it to the target board. If using Windows, please ensure you have the proper drivers for your USB programmer. In Linux you might want to install custom udev rules (see the notice the tool will display).

To flash your board just type:

```
pio run -t upload
```

Done!

Now, if you are using serial output for debugging purposes PlatformIO uses minicom.py under the hood to access your serial port:

```
pio device monitor -b 115200
```

