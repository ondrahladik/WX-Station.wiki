## Microcontroller
This project is primarily created and developed for the standard ESP32. Many such boards are manufactured, but generally I recommend a board labeled **ESP-WROOM-32**.

## Sensors

| Sensor          | Description                                                                    | Disable | Interface | Notes          |
|-----------------|--------------------------------------------------------------------------------|---------|-----------|----------------|
| **BME280**      | Measures temperature, humidity, and pressure. Essential for station operation. | No      | I2C       | Required       |
| **BH1750**      | Measures illuminance in lux (lx), converted to W/m² in the firmware.           | Yes     | I2C       | Optional       |
| **MS-WH-SP-RG** | Rain sensor module.                                                            | —       | —         | Coming soon    |

I2C wiring:  
- SDA - GPIO 21
- SCL - GPIO 22