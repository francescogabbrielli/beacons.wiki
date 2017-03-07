# Intro

BeaconsTransponder is a prototype app that works as a "bluetooth-proxy", in general for Bluetooth LE devices and in particular for iBeacons and Eddystone.

When the authorized devices are in range it connects to them with the aim of maximizing the up-time and minimizing the battery usage of both the devices and the smartphone. Its main function is to track the sensors and query the data-logger (if any), adding time and space (geolocation) information. When a remote connection to the server is available, it uploads the data to a remote server/database.

[[images/screenshot.png]]

# Downloads

The last implementation covers reliable bluetooth-connection, background data-logger queries and quick tracking with basic charts and map svisualization 

[Latest Pre-Release APK](https://github.com/francescogabbrielli/beacons/releases/tag/0.6)

