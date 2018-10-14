The RadioCrafts radio module has a non-volatile memory that can be used to store radio settings that will persist across reboots. That is why the AllWize library initialization code does not change any of the radio module pre-existing settings. 

If you want to set the radio module into a defined state you will have to set it manually either by calling specific methods that modify these settings or by calling a role method (slave, master, repeater).

## Predefined roles

### AllWize::slave()

### AllWize::master()

## Specific settings

### Allwize::setChannel(uint8_t channel, bool persist)

