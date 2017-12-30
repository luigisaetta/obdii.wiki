In version 1.0 data reads from OBDII are formatted in a **JSON** msg and sent to an **MQTT** broker hosted online.
Msgs are not compresssed as normally we're using 4G connection from the SmartPhone.

For MQTT connectivity I'm using **MQTT Paho client for Python**. See: https://www.eclipse.org/paho/clients/python/

To install Paho client library:

pip install paho-mqtt


MQTT messages are sent using QoS = 1 which means that MQTT protocol is taking care of the reliiability of message delivery. QoS = 1 means that it is guaranteed that each msg is delivered at least once.

The handling of MQTT connectivity and publishing is encapsulated inside the **Device** class.
