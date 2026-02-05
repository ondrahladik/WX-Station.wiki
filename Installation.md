WX-Station can be uploaded to your ESP32 in two ways:

- **Arduino IDE:** the standard method, which requires installing the Arduino IDE itself as well as all required libraries.
- **Web flasher:** a simpler option where the latest firmware version is always available.

## Arduino IDE

To successfully build and upload the firmware, the following libraries are required:

| Library                 | Link                                                |
|-------------------------|-----------------------------------------------------|
| Adafruit Unified Sensor | https://github.com/adafruit/Adafruit_Sensor         |
| Adafruit BME280         | https://github.com/adafruit/Adafruit_BME280_Library |
| WiFiManager             | https://github.com/tzapu/WiFiManager                |
| PubSubClient            | https://github.com/knolleary/pubsubclient           |
| ArduinoJson             | https://github.com/bblanchon/ArduinoJson            |
| BH1750                  | https://github.com/claws/BH1750                     |

## Web flasher