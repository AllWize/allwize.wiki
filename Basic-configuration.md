The RadioCrafts radio module has a non-volatile memory that can be used to store radio settings that will persist across reboots. That is why the AllWize library initialization code does not change any of the radio module pre-existing settings. 

If you want to set the radio module into a defined state you will have to set it manually either by calling specific methods that modify these settings or by calling a role method (slave, master, repeater).

## Predefined roles

### AllWize::slave()

* Sets the radio into N1 mode (this is the default mode for the current version, will be upgraded to Wize once Wize modules are available).
* Sets network role to slave.
* Sets transmitting power to 20dBm.
* Sets datarate to 2400bps.

### AllWize::master()

* Sets the radio into N1 mode (this is the default mode for the current version, will be upgraded to Wize once Wize modules are available).
* Sets network role to master.
* Sets transmitting power to 20dBm.
* Sets datarate to 2400bps.
* Sets install mode to host, meaning the module will transparently forward all incoming messages to the microcontroller.
* Disables sleep mode.
* Sets message format to Start/Stop including RSSI info.

## Specific settings

### Allwize::setChannel(uint8_t channel, bool persist)

