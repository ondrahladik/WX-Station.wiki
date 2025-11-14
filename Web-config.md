## STATION
- **Name:** The station name used only for identification for the Syslog and MQTT PUB/SUB client, especially useful for users with multiple stations.
- **ASL:** This is the station’s elevation in meters, which is used to correctly convert atmospheric pressure to sea level.
## DATA
- **Temp, Humi, Press:** This is the name for temperature, humidity, and pressure that is used when sending HTTP GET parameters to the database, as well as when sending data to the MQTT server as a JSON key.
- **Offset:** Used for correcting temperature, humidity, and pressure. Both positive and negative values are allowed.
- **RSSI:** Just like with the other values, this is used to set the name of the signal strength for sending data to the database and MQTT.
## SERVER
## APRS
## MQTT
## SYSLOG
## INTERVAL
## DEBUG