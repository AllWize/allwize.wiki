You can create a low-cost single-channel gateway using a RC1701HP-OSP module in master mode (or concentrator). The wize2mqtt example of the library shows how to create a node that will act as a bridge between a Wize radio transmission and an MQTT broker.

Check the example here: https://github.com/AllWize/allwize/blob/master/examples/wize2mqtt/wize2mqtt.ino

The key moethod in the example is the `wizeLoop` that monitors the incomming packets and forwards them to a server using MQTT.

```
void wizeLoop() {

    if (allwize->available()) {

        // Get the message
        allwize_message_t message = allwize->read();

        // Sending message via MQTT
        if (mqtt.connected()) {

            // Init field counter
            uint8_t field = 1;
            char buffer[64];

            // Parse a comma-separated payload
            char * payload;
            payload = strtok((char *) message.data, ",");

            // While there is a field
            while (NULL != payload) {

                // Build topic string with CI and field number
                char topic[32];
                snprintf(topic, sizeof(topic), MQTT_TOPIC, message.ci, field);

                // Publish message
                mqtt.publish(topic, MQTT_QOS, MQTT_RETAIN, payload);

                // Get new token and update field counter
                payload = strtok (NULL, ",");
                field++;

            }

        }

    }

}
```

The method expects a comma-separated list of values and maps them to different MQTT topics based on the `message.ci` parameter (used as node id) and field number. Assuming MQTT_TOPIC is a placeholder string like `team/%d/field_%d`, a payload of "25.4,65,1013.2" with temperature, humidity and pressure values from node with CI 0x0A will be mapped to these MQTT messages:

```
team/10/field_1 25.4
team/10/field_2 65
team/10/field_3 1013.2
```
