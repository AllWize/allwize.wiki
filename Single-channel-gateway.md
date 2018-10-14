You can create a low-cost single-channel gateway using a RC1701HP-OSP module in master mode (or concentrator). The wize2mqtt example of the library shows how to create a node that will act as a bridge between a Wize radio transmission and an MQTT broker.

Check the example here: https://github.com/AllWize/allwize/blob/master/examples/wize2mqtt/wize2mqtt.ino

The key moethod in the example is the `wizeLoop` that monitors the incomming packets and forwards them to a server using MQTT.

https://github.com/AllWize/allwize/blob/bf1e19a66f532d16764beea0e400a79057194094/examples/wize2mqtt/wize2mqtt.ino#L146-L189

