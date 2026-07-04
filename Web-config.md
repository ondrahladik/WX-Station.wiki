The web configuration is divided into several sections for configuring individual functions. Each function can be fully configured and, of course, also deactivated. Instructions on how to set up these functions are described below.
## MENU
- **Backup:**
  - **Download:** Downloads the configuration JSON file for backing up the configuration.
  - **Restore:** Used to upload a JSON file and restore the configuration.
- **Device:**
  - **WiFi Manager:** WiFi Manager is activated to change the SSID and password for the Wi-Fi connection. (The configuration web is not available while the WiFi Manager is running.)
  - **Factory reset:** Factory settings will be restored.
  - **Reboot:** The WX station restarts.
- **config.json:** Opens the config.json file in a new window.
- **Save:** Saves all configuration; after saving, the station should not need to be restarted.
## STATION
- **Name:** The station name used only for identification for the Syslog and MQTT PUB/SUB client, especially useful for users with multiple stations.
- **ASL:** This is the station’s elevation in meters, which is used to correctly convert atmospheric pressure to sea level.
## DATA
- **Temp, Humi, Press:** This is the name for temperature, humidity, and pressure that is used when sending HTTP GET parameters, as well as when sending data to the MQTT server as a JSON key.
- **Offset:** Used for correcting temperature, humidity, and pressure. Both positive and negative values are allowed.
- **Light: 🔹** This is the name for light sensor that is used when sending HTTP GET parameters, as well as when sending data to the MQTT server as a JSON key. 
- **RSSI:** Just like with the other values, this is used to set the name of the signal strength for sending data to the database and MQTT.  

🔹 This item can be deactivated using the switch next to the name. 
## SERVER
The program can send data via HTTP GET to up to three different servers and one info server.
- **Server _i_:** Sending info values to the server, performed at station startup or on request via the MQTT command `info`. The station name from the second field, program version, local IP address, and public IP address are sent.
- **Server 1, Server 2, Server 3:** Address for sending data to the server. The second field is optional and is used to identify the station, useful if the user has multiple stations; it is sent in the `station` parameter.   

All server addresses must start with http:// or https://, and if no file path is needed, they must end with a slash /. Example: http://example.com/wx.php
 or http://example.com/.
## APRS
Sending data to the APRS.is network. Only temperature, humidity, and pressure are sent to APRS.
- **Host:** Regional rotate APRS server. You can find the address for your region at [aprs2.net](https://www.aprs2.net).
- **Port:** Port for the APRS server, typically 14580.
- **Call:** Your callsign along with the SSID number. For WX stations, SSID -13 is recommended, for example OK1KKY-13.
- **Pass:** Passcode for your APRS callsign. You can generate a passcode at [ok1kky.cz/aprs-generator](https://www.ok1kky.cz/aprs-generator).
- **Lat:** Latitude for APRS. Enter it in this format: 5005.79N (this is the same as 50°05.79'N, that is, degrees and minutes).
- **Lon:** Longitude for APRS. Enter it in this format: 01551.39E (this is the same as 15°51.39'E, that is, degrees and minutes).
- **Comment:** Any comment for your APRS station.
## MQTT
Sending all data to the MQTT server in JSON format. Ideal for real-time data processing, for example, for display on an external screen or other hardware.
- **Server:** MQTT server address.
- **Port:** Port for the MQTT server, typically 1883.
- **Pub topic 1:** Topic for sending data in JSON format.
- **Pub topic 2:** Topic where the value in the configuration that you request via the MQTT get() command will be sent.
- **Sub topic:** Topic on which the station listens for receiving simple commands in plain text. It is possible to set two topics, especially useful for users with multiple stations: one unique topic for controlling a single station and another for controlling multiple or all of their stations.
## SYSLOG
All activity and operations on the station are logged to the Syslog server. It can be used similarly to debug mode, but with the difference that you don’t need to physically connect the station to a computer.
- **Server:** Syslog server address.
- **Port:** Syslog server port, typically 514.
## INTERVAL
- **Reboot:** The scheduled restart interval, which can be set to 6, 12, 24, or 48 hours. It is mainly useful to prevent freezing or other anomalies and to ensure reliable operation of the station.
- **Server, APRS, MQTT:** Intervals for sending data to the database servers, APRS, and the MQTT server.
## HEARTBEAT
The heartbeat LED flashes to indicate the station's current activity. It is an optional yet useful addition to your station. You can read more about how the heartbeat function works on the [Heartbeat](https://github.com/ondrahladik/WX-Station/wiki/Heartbeat) page.
## DEBUG
Debug mode that prints logs to the serial interface, used for debugging and better error detection on the station. For debugging, simply connect a USB cable to the station and view the data in a program like the Arduino IDE, or you can use my online serial monitor at [serial.ok1kky.cz](https://serial.ok1kky.cz). The baud rate needs to be set to **115200**.