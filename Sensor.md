# Sensor

This module consist of everything needed to run a sensor. It originally is a copy of the one given by us by our teachers. It consist of the SensorApplication class, and the sensors and network packages.


## Network package

This package consist of the network part of the sensor. Currently consist of the NodeSocket

The NodeSocket establishes a connection to the server and allow for sending the log information to it.

## Sensors package

The sensors package contains everything (in our case) to simulate the data. The bounded sensor is the a super class that allows us to simulate the data with the sub classes RoomTempratureSensor and RoomHumiditySensor. The bounded sensor takes in a 

## SensorApplication class

This is the main application class. This calls one of the sensor simulators and then sends it to the server trough the nodesocket.