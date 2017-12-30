I have added a simulation mode, where the Python program doesn't actually read data from OBDII.
In this mode data are statically defined and it sends messages to MQTT broker.
To test with simulation mode you need only an MQTT broker accepting connections.

You can use the script runSimul.sh, provided in the code repository, to see how to launch in simulation mode.
