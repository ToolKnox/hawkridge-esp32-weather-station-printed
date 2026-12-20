# ESPHome configuration

`weather-station.yaml` is the ESPHome configuration for the 3D Printed ESP32 Weather Station.

1. Copy `secrets.yaml.example` to `secrets.yaml` in the same folder and fill in your Wi-Fi details and two passwords
   of your own. Do not share or upload `secrets.yaml`.
2. Connect the ESP32-WROOM-32U board by USB and run `esphome run weather-station.yaml`.
3. Open `http://weather-station.local` to see the readings. Home Assistant (optional) finds the device on its own.

Pins: DHT22 GPIO4, BMP180 SDA GPIO21 / SCL GPIO22, rain gauge GPIO23, anemometer GPIO19, wind vane north GPIO33,
west GPIO25, south GPIO26, east GPIO27. The hall sensor outputs pass through 5 V to 3.3 V level converters.

Calibration values are at the top of the file: `rain_mm_per_tip` (0.173, measured by the original author) and
`wind_kmh_per_rpm` (0.18, the original author's estimate; calibrate it as the build guide describes).

Checked with ESPHome 2026.12.1: the configuration validates and compiles for `esp32dev`. It has not yet been run on a
physical build.

Adapted by Hawkridge from the ESPHome code in "DIY Weather Station With ESP32" by Giovanni Aggiustatutto
(https://www.instructables.com/DIY-Weather-Station-With-ESP32/). Licence: CC BY-NC-SA 4.0
(https://creativecommons.org/licenses/by-nc-sa/4.0/), the same as the original.
