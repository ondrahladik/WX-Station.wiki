Data are sent to MQTT in the topic set in the web configuration in JSON format, for example:
``` json
{
  "temperature": 11.13,
  "humidity": 41.63,
  "pressure": 1023.17,
  "light": 320.35,
  "rssi": -68
}
```
### Commands
Commands are sent to the topic set in the web configuration as plain text and are used for simple station control.
- `reboot` The WX station restarts.
- `start-ap` WiFi Manager is activated to change the SSID and password for the Wi-Fi connection. (The configuration web is not available while the WiFi Manager is running.)
- `info` Sends program version, local and public IP address values to the database on the info server.
- `update()` Performs an HTTP OTA firmware update. Simply insert the URL of the firmware between the parentheses, for example: update(http://example.com/firmware.bin).