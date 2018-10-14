## Board & port

Before trying to build or flash your sketch you have to tell the IDE what is your target board and where is it connected to. The code the IDE will generate is specific for the target board so it won't work (it will not even let you upload it) if the target board is different from the actual board you want to run the code into.

![Arduino IDE board & port selection](images/arduino-board-port.png)

## Building & flashing

The Arduino IDE is deliberately simple. The toolbar has only 6 buttons and you will probably use only 2 or 3 of them on regular basis.

* Build: compile the sketch. It will build your code into machine language, resolving all dependencies. The code will be specific for the target board you define.
* Flash: upload the image to your board. It will use the defined serial port to talk to your device.
* Monitor: see debug messages from the board.

![Arduino Build & Flash](images/arduino_build_flash.png)