The RadioCrafts radio module has a non-volatile memory that can be used to store radio settings that will persist across reboots. That is why the AllWize library initialization code does not change any of the radio module pre-existing settings. 

If you want to set the radio module into a defined state you will have to set it manually either by calling specific methods that modify these settings or by calling a role method (slave or master).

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

This is a partial list of settings. Check the library documentation for further methods and information.

### AllWize::setChannel(uint8_t channel, bool persist)

Defines the communication channel. The available channels depend on the WMBUS mode. The `persist` flag indicates whether the setting should be stored in non-volatile memory or not (default is `false`).

```
allwize->setChannel(CHANNEL_04, true);
``` 

### AllWize::setNetworkRole(uint8_t role)

### AllWize::setSleepMode(uint8_t mode)

### AllWize::setPower(uint8_t power, bool persist)

Sets the transmit power. It can be one of `POWER_14dBm`, `POWER_17dBm`, `POWER_20dBm`, `POWER_24dBm` or `POWER_27dBm`. Increasing the transmit power helps to reach further or deeper, but also spends much more energy.
The `persist` flag indicates whether the setting should be stored in non-volatile memory or not (default is `false`).

```
allwize->setPower(POWER_20dBm);
``` 

### AllWize::setDataRate(uint8_t dr)

### AllWize::setControlField(uint8_t value, bool persist)

The `persist` flag indicates whether the setting should be stored in non-volatile memory or not (default is `false`).

```
allwize->setControlField(0x46, true);
``` 