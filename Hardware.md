## Microcontroller
This project is primarily created and developed for the standard ESP32. Many such boards are manufactured, but generally I recommend a board labeled **ESP-WROOM-32**.

## Sensors
### BME280
The BME280 measures temperature, humidity, and pressure, which are essential for the station’s operation and **cannot be disabled**.  

I2C wiring:  
- SDA - GPIO 21
- SCL - GPIO 22

### BH1750
The BH1750 measures illuminance in lux (lx), which is converted to W/m² in the firmware. The sensor **can be deactivated**.

I2C wiring:  
- SDA - GPIO 21
- SCL - GPIO 22

### MS-WH-SP-RG _(comming soon)_