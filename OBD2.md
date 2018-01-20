OBD2:
Every recently-built car has a standard port to give access to data flowing on the underlying CAN-BUS, and therefore have access to all the **On Board Diagnostic Data**, that the car's ECU can provide.
OBD2 is a port and also a standard and therefore you can buy, for about 10 euro, a "key" (for example see on AMZN) to plug-in the port (located in the bottom, within some feets of distance from the steering wheel).

This "key" are devices with an ELM 327 chip, able to requeste data to ECU and provide this data to an external computer, for example using Bluetooth protocol. Data can be: SPEED, RPM... or you can request for Diagnostic Trouble Codes (DTC).

In our case, we use, as a Field Gateway, a RPI 3 that receives all the data using Bluetooth.

This is the list of data we're currently reading from the car OBD2:
* RPM
* SPEED
* THROTTLE_POS
* AMBIANT_AIR_TEMP
* MAF
* COOLANT_TEMP
* INTAKE_TEMP
* RUN_TIME
* DISTANCE
* WARMUPS
* ENGINE_LOAD


A good **introduction** on what is OBD2 and what kind of data can be extracted from OBD2 interface:

* [OBD2 explained](https://youtu.be/OhShoU_E-0g)

A very good explanation of **OBD2 PIDS** is in Wikipedia:

* [OBD2-Wikipedia](https://en.wikipedia.org/wiki/OBD-II_PIDs)

