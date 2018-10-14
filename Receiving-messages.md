To receive messages from another Wize-capable device with your device you have to set it into `master` mode. In master mode your device will get all messages in the same channel, parse them and trigger a callback function where you can process them.

The `master` example in the examples folder is a good starting point to configure you receiving device.

## Master mode

The minimum set up to start listening to messages from a Wize network is this:

```
Allwize allwize(&Serial, RESET_PIN);
allwize.begin();
allwize.master();
allwize.setChannel(CHANNEL_04);
```

Internally, the `master` method, configures different options like enabling master role, disable sleeping, setting TX power to 20dBm or setting the data rate to 2400bps. All these settings can be overwritten with your own after the call to the `master` method.

## Processing messages

When a new message arrives, the library parses it and stores it in an internal buffer. You can check that buffer from your code this way:

```
if (allwize.available()) {
    allwize_message_t message = allwize->read();
    // use the message object
}
```

The `allwize_message_t` structure stores different characteristics of the message. Not all of them might be present as it will depend on the format, encryption,... But these are the possible fields:

* `uint8_t c`: Control field, a description of the packet type
* `uint8_t ci`: Control Information field
* `char man[4]`: 3 char manufacturer code
* `uint8_t type`: Type of device reported by the sender
* `uint8_t version`: Version of the device reported by the sender
* `uint8_t address[4]`: Address of the sender
* `uint8_t len`: Length of the payload
* `uint8_t data[RX_BUFFER_SIZE]`: Binary payload
* `uint8_t rssi`: RSSI of the message