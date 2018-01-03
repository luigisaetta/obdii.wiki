In order to display in Real Time data coming from the gateway installed on the car and to be able to store safely and analyze these data I'm using Cloud Services.

In version 1.0 I'm using an infrastructure, built by me, made by a set of Docker containers connected (actually I'm using Docker Compose).
These set of containers are hosted in one VM created on [Oracle Ravello](https://cloud.oracle.com/en_US/ravello)

(yes, I'm working in Oracle and therefore I'm using Oracle Cloud Services).

The MQTT broker is hosted in one of these containers.

Actually, to start experimenting with the code, you actually need only an MQTT broker hosted somewhere (config in gateway.ini file). Communication with the broker must be secured with TLS (see TLS docs).
For now, I have added a nice Dashboard, built with NodeRED dashboard and a Python program to analyze data coming from a Kafka broker.
