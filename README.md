# 3D Printed ESP32 Weather Station with ESPHome

![Photo of the finished weather station in a garden: a white printed cup anemometer, a wind vane and the rain gauge with its sloped funnel on a white aluminium cross frame](images/cover.jpg)

A complete backyard weather station you can print. An ESP32 running ESPHome measures temperature and humidity (DHT22 inside a printed radiation shield), air pressure (BMP180), wind speed (printed cup anemometer), wind direction (printed wind vane with four hall sensors, eight directions) and rainfall (printed tipping-bucket rain gauge). Open the station's own web page on your phone or computer to see every reading. It also connects to Home Assistant if you use it.

Remix of [DIY Weather Station With ESP32](https://www.instructables.com/DIY-Weather-Station-With-ESP32/) by Giovanni Aggiustatutto, with the rain gauge from his [DIY Arduino Rain Gauge](https://www.instructables.com/DIY-Arduino-Rain-Gauge/), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The ESPHome configuration the guide flashes is `firmware/weather-station.yaml` (with `firmware/secrets.yaml.example` for your Wi-Fi details), adapted from the code in the original article. It validates and compiles with ESPHome 2026.12 for the ESP32 DevKit, but Hawkridge has not yet run it on a physical build. The 14 print files are in `print-files/`. The original files are in `source/upstream/`: the weather station article's STL files and Home Assistant dashboard in `files/`, its inline code rebuilt as files in `code/`, its step photos in `images/`, and the rain gauge article's STL files and photos in `rain-gauge/`.

This weather station measures temperature and humidity, air pressure, wind speed, wind direction and rainfall. The
sensors are printed: a radiation shield keeps the sun off the DHT22, a cup anemometer and a wind vane use hall sensors
and magnets, and a tipping-bucket rain gauge flips a small spoon every 0.173 mm of rain. An ESP32 in a waterproof box
reads everything with ESPHome and shows it on its own web page. Home Assistant can read the same values if you use it,
but it is not needed.

Plan two weekends: one for printing, one for assembly and wiring. You need a 3D printer, basic soldering and a drill.

### What you need

- The printed parts (section 2): about 600 g of PETG or ASA. White keeps the radiation shield cool. PLA works for a
  season but softens in hot sun.
- Everything in the Bill of Material: an ESP32-WROOM-32U board with an external antenna, a DHT22 module, a BMP180
  module, six KY-003 hall sensor modules, two 4-channel level converters, a 5 V USB adapter and a 3 m USB cable,
  perfboard, headers and JST-XH connectors, 3-core cable and an outdoor Cat5e cable, two waterproof boxes, PG7 cable
  glands, a 608ZZ and a 635ZZ bearing, 10 x 3 mm magnets, a 16 mm tube, 3 mm acrylic sheet, a flat aluminium bar,
  rectangular aluminium tube for the optional frame, M4 and M5 threaded rod, nuts, washers and screws, heat shrink and
  UV-resistant cable ties.
- A computer with the Chrome or Edge browser (for the first flash) and a 2.4 GHz Wi-Fi network at the mounting place.
- Tools: soldering iron, hot glue gun, wire stripper, HSS drill bits and a junior hacksaw. A screwdriver and spanners
  for M4 and M5 nuts help.

### 1. Flash the ESPHome configuration

Do this first, on the bench, so you can test each sensor as you build it.

1. Install ESPHome on your computer (`pip install esphome`, or the ESPHome Device Builder add-on if you run Home
   Assistant). The configuration was checked with ESPHome 2026.12.
2. From this repository, copy `firmware/weather-station.yaml` and `firmware/secrets.yaml.example` into one
   folder. Rename the second file to `secrets.yaml` and fill in your Wi-Fi name and password and two new passwords of
   your own (one for the fallback hotspot, one for updates). Never share `secrets.yaml`.
3. Plug the ESP32 into the computer with a data USB cable and run `esphome run weather-station.yaml`. Pick the USB port
   when asked. The first build takes several minutes.
4. When it has finished, open `http://weather-station.local` (or the IP address shown in the log) in a browser. You see
   a page with every sensor. Without sensors connected the values show as unknown; that is expected.

Later updates go over Wi-Fi: run the same command and choose the network address instead of the USB port.

If the ESP32 cannot join your Wi-Fi it opens a hotspot called `Weather-Station-Setup`. Join it with the fallback
password from `secrets.yaml` and enter the Wi-Fi details on the page that opens.

### 2. Print the parts

Print in PETG or ASA, 0.2 mm layers, 3 walls, 20 % infill. The file names are the ones in the download.

| File | Print | Notes |
|---|---|---|
| Radiation shield cap.stl | 1 | Closed top of the shield |
| Radiation shield ring.stl | 2 | Louvre rings under the cap |
| Radiation shield bracket.stl | 1 | Holds the stack and the DHT22 board |
| Wind vane base.stl | 1 | Bearing pocket on top, four sensor posts |
| Wind vane hood.stl | 1 | Turns with the vane and carries the magnet |
| Wind vane arm holder.stl | 1 | Clamps the arm tube on the spindle |
| Wind vane nose.stl | 1 | Front of the arm, holds the counterweight bolt |
| Wind vane tail holder.stl | 1 | Back of the arm, holds the fin |
| Anemometer base.stl | 1 | Bearing pocket on top, hall sensor slot |
| Anemometer centre piece.stl | 1 | Rotor hub |
| Anemometer cup.stl | 3 | Cups with arms |
| Rain gauge base.stl | 1 | Housing for the tipping spoon |
| Rain gauge tipping spoon.stl | 1 | Turns on an M5 rod |
| Rain gauge funnel.stl | 1 | Catches the rain, 154 x 94 mm opening |

### 3. Cut list

| Part | Material | Length | Use |
|---|---|---|---|
| Shield rods | M4 rod | 2 x 120 mm | Hold cap, rings and bracket together |
| Funnel rods | M4 rod | 4 x 150 mm | Carry the funnel above the rain gauge |
| Base corner rods | M4 rod | 4 x 75 mm | Clamp the top plate to the rain gauge base |
| Vane spindle | M5 rod | 1 x 150 mm | Turns in the 635 bearing |
| Spoon pivot | M5 rod | 1 x 70 mm | Axle of the tipping spoon |
| Vane arm | Tube | 1 x 250 mm | Between nose and tail holder |
| Tail fin | Acrylic | 1 x about 120 x 100 mm | Arrow-shaped fin, cut to taste |
| Top plate | Acrylic | 1 x about 200 x 110 mm | Rain gauge top, carries the funnel rods |
| Straps | Flat bar | 2 x about 200 mm | Under the rain gauge, stiffen the funnel rods |
| Frame bar | Frame tube | 1 x 800 mm | Optional frame, sensors on top |
| Frame feet | Frame tube | 2 x 300 mm | Optional frame, cross pieces |
| Uprights | Frame tube | 2 x 200 mm | Optional frame, anemometer and vane |

File the ends of the threaded rods so the nuts start easily. Drill holes after you have the printed parts, marking
through their holes; that way the spacing always matches.

### 4. Prepare the hall sensors

Each KY-003 module has the A3144 hall sensor, a 10k pull-up and an LED that lights when a magnet is near. The sensors
have to sit inside the printed parts while the boards stay dry.

1. Unsolder the three-leg sensor from four modules (wind vane) and from one module (anemometer). Solder 15 cm of
   3-core wire between each sensor and its module, same leg order. Seal the joints with heat shrink.
2. For the rain gauge, solder the sensor at the end of a 3-core cable long enough to reach the electronics box, and put
   its module in the box. Slide clear heat shrink over the sensor and seal both ends with hot glue.
3. The A3144 only reacts to one pole of the magnet. Hold the magnet to the marked face of each sensor before gluing
   anything: the module LED must light. Mark the side of the magnet that works.

### 5. Build the radiation shield

1. Solder the DHT22 module's 3-core cable (VCC, data, GND) and glue the module inside the bracket so air can pass all
   round it.
2. Stack the bracket, the two rings and the cap on the two 120 mm M4 rods, with a washer and nut on each end. Tighten
   until the parts are just held.
3. Bolt or cable-tie the bracket to a post or to the frame, at least 1.5 m above the ground and away from walls that
   heat up in the sun.

### 6. Build the wind vane

1. Press the 635ZZ bearing into the 20 mm pocket on top of the vane base. Push the 150 mm M5 spindle up through it from
   below and clamp the inner ring between two M5 washers and nuts, so the spindle turns with the bearing.
2. Glue the four hall sensors into the four posts on the base, marked face up, in the order north, east, south and
   west. Run their wires out through the small hole at the edge.
3. Glue a magnet into the underside of the hood, near the rim, marked side down, so it passes over the sensors. Slide
   the hood onto the spindle, then the arm holder, and lock them with a washer and an M5 nylon lock nut on top.
4. Push the 250 mm tube through the arm holder. Fit the nose on the front end with the M8 x 40 bolt inside as a
   counterweight, and the tail holder on the back. Pin both with an M4 x 30 screw and nut through their side holes.
5. Cut the fin from 3 mm acrylic, slide it into the slot of the tail holder and fix it with two M4 x 30 screws, washers
   and nuts. Slide the arm in the holder until the vane balances on the spindle, then tighten the pin screw.
6. Put the four hall modules on a small piece of perfboard in the small junction box under the vane. Join their 5 V
   and GND, and connect 5 V, GND and the four signals to the Cat5e cable that goes to the electronics box. Write down
   which colour is which direction.
7. Fix the vane base to its upright with two M4 x 30 screws through the two 4 mm holes in the base.

When the magnet is between two sensors both light, which gives the in-between directions (for example north-east).

### 7. Build the anemometer

1. Put the 608ZZ bearing in the pocket on top of the anemometer base. Push the M5 x 50 screw up through it from below
   (the head sits in the bore under the bearing), add an M5 washer and nut on top and tighten it on the inner ring.
2. Hold the bearing down with two 2.6 x 8 mm self-tapping screws and M4 washers in the two small holes beside it; the
   washers overlap the outer ring.
3. Glue the hall sensor into the slot beside the bearing, marked face up, and lead its wire out through the 4 mm hole
   in the bottom.
4. Glue a magnet into the underside of the centre piece so it passes over the sensor once per turn.
5. Slide the three cup arms into the centre piece, all cups facing the same way round, and clamp each with an M3 x 25
   screw and nylon lock nut.
6. Fit the centre piece on the screw with a washer and an M5 nylon lock nut. It must spin freely and touch nothing.
7. Fix the base to its upright with two 2.6 x 8 mm self-tapping screws into the holes in its bottom, or glue it on a
   plate.

### 8. Build the rain gauge

1. Push the 70 mm M5 pivot through the tipping spoon, with a washer and M5 nylon lock nut each side of the spoon so it
   rocks freely but cannot slide. Drop the pivot into the grooves in the base walls and clamp it outside the walls with
   washers and nuts.
2. Glue a magnet on the side of the spoon and the hall sensor to the base wall, so the sensor switches each time the
   spoon tips from one side to the other. Check with the module LED.
3. Cut the top plate from 3 mm acrylic, about 200 x 110 mm. Mark and drill the four base corner holes (4.5 mm), the
   four funnel rod holes so the funnel sits centred above the spoon, and a 30 mm hole under the funnel spout.
4. Clamp plate and base together with the four 75 mm M4 rods, washers and nuts. Under the base, the two flat bar straps
   run across and take the lower ends of the four 150 mm funnel rods.
5. Put the funnel on the four funnel rods with nylon lock nuts above and below, level it, and make sure the spout drips
   into the middle of the spoon.
6. Pour water in slowly: the spoon must tip left and right and empty through the openings in the bottom.

### 9. Build the electronics box

1. Solder female headers on perfboard for the ESP32 and for the two level converters, so they plug in.
2. Wire the level converters: HV to 5 V (the ESP32 5 V pin, from USB), LV to the ESP32 3.3 V pin, both GND to GND.
3. Put a JST-XH socket on the board for each cable: vane (6 pins: 5 V, GND and four signals), anemometer, rain gauge
   and DHT22 (3 pins each). Crimp or solder the matching plugs on the cables.
4. Glue the BMP180 module inside the box near the bottom and drill a small grid of 2 mm holes under it so outside air
   reaches it. Wire it to 3.3 V, GND, SDA and SCL.
5. Drill holes for the PG7 cable glands in the bottom of the box (one per cable and one for USB) and a hole for the
   antenna socket in the side. Fit the antenna to the ESP32's U.FL socket.

### 10. Wiring

| Signal | Goes through | ESP32 pin |
|---|---|---|
| DHT22 data | direct (module powered from 3.3 V) | GPIO4 |
| BMP180 SDA | direct (3.3 V) | GPIO21 |
| BMP180 SCL | direct (3.3 V) | GPIO22 |
| Rain gauge hall | level converter | GPIO23 |
| Anemometer hall | level converter | GPIO19 |
| Vane north hall | level converter | GPIO33 |
| Vane west hall | level converter | GPIO25 |
| Vane south hall | level converter | GPIO26 |
| Vane east hall | level converter | GPIO27 |

- The hall modules run on 5 V. Their outputs go to the HV side of the level converters; the LV side goes to the ESP32.
  Never connect a 5 V hall output straight to an ESP32 pin.
- Power the DHT22 module from 3.3 V, not 5 V, so its data line stays at a level the ESP32 can take. Keep its cable to
  a few metres.
- All grounds are common.

### 11. Mount the station

The frame is optional: you can fix the sensors to a roof edge or a fence instead.

1. Drill the 800 mm bar for the rain gauge in the middle (four M4 x 30 screws through the holes in its floor) and for
   the two uprights at the ends.
2. Bolt the two 300 mm feet across under the bar and the two 200 mm uprights at the ends with M5 x 50 screws and lock
   nuts. The anemometer goes on one upright, the wind vane on the other.
3. Mount the station level, in the open, with the vane's north sensor pointing to true north.
4. Run the cables along the frame with UV-resistant cable ties and leave a drip loop before each cable gland.

### 12. First run and calibration

1. Power the box from the USB adapter. Keep the adapter indoors or in a covered outdoor outlet.
2. Open `http://weather-station.local`. Turn the vane by hand: the wind direction must step through N, NE, E, SE, S,
   SW, W and NW. If two directions are swapped, swap the two signal wires or the pin numbers in the YAML.
3. Spin the anemometer: the wind speed must rise. The value per revolution (`wind_kmh_per_rpm`, 0.18) is the original
   author's estimate. To calibrate, hold the anemometer out of a car window on a calm day at a steady known speed, read
   the reported value and scale the factor; flash again.
4. Pour 100 ml of water slowly into the funnel and count the tips. 0.173 mm per tip (`rain_mm_per_tip`) belongs to the
   original funnel; with these print files it stays valid, but you can measure your own: rain in mm per tip =
   (water per tip in ml x 1000) / funnel opening area in mm2.
5. Readings: temperature, humidity, air pressure, wind speed (km/h), wind direction, rain rate (mm/h), rain since
   restart (mm), box temperature, Wi-Fi signal and uptime.

### 13. Home Assistant (optional)

If you run Home Assistant, it finds the station on the network: accept it under Settings, Devices and services. Every
reading appears as a sensor, including the wind direction. The rain total starts again at 0 after a restart; use a
Utility Meter helper on "Rain since restart" for daily, weekly and monthly totals that survive restarts.

### Troubleshooting

- **Web page does not open:** look for the ESP32's IP address in your router, or connect over USB and read the log
  with `esphome logs weather-station.yaml`.
- **Temperature and humidity show unknown:** check the DHT22 wiring and that the module gets 3.3 V; very long cables
  can stop it answering.
- **Air pressure shows unknown:** the I2C scan in the log lists 0x77 when the BMP180 is wired right.
- **A direction never shows:** the magnet does not pass close enough or faces the wrong way; check the LED on its module.
- **Rain counts without rain:** the spoon may be bouncing; add a little weight to it or move the sensor so it switches
  only near the end of the tip.
- **Wind speed stays 0:** the magnet passes too far from the sensor, or the screw is too tight on the bearing.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-esp32-weather-station-printed/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=esp32-weather-station-printed)
- [Bill of Material (PDF)](docs/3D%20Printed%20ESP32%20Weather%20Station%20with%20ESPHome%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/3D%20Printed%20ESP32%20Weather%20Station%20with%20ESPHome%20-%20Build%20Guide.pdf)

## Repository contents

- `firmware/` - the ESPHome configuration the guide flashes (`weather-station.yaml`), the secrets template and a short README, CC BY-NC-SA 4.0.
- `print-files/` - the 14 print files (STL) with descriptive names: radiation shield cap, ring and bracket; wind vane base, hood, arm holder, nose and tail holder; anemometer base, centre piece and cup; rain gauge base, tipping spoon and funnel, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructables (`Instructables, published 2022-09-27 and 2022-09-12`): the weather station STL files and the Home Assistant dashboard in `files/`, the step 7 ESPHome code and step 8 Home Assistant template rebuilt from the article text in `code/`, the author's step photos in `images/`; and in `rain-gauge/` the rain gauge STL files (`Cucchiaio` is the tipping spoon, `Imbuto` the funnel) and photos.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifests with hashes, both Instructable records and the licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Giovanni Aggiustatutto, DIY Weather Station With ESP32 - https://www.instructables.com/DIY-Weather-Station-With-ESP32/ and DIY Arduino Rain Gauge - https://www.instructables.com/DIY-Arduino-Rain-Gauge/ (`Instructables, published 2022-09-27 and 2022-09-12`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. Both original Instructables, DIY Weather Station With ESP32 and DIY Arduino Rain Gauge, with their print files, code and photos, were published by Giovanni Aggiustatutto under CC BY-NC-SA 4.0 (Instructables licence records in `docs/upstream-license.txt`, `docs/upstream-instructable.json` and `docs/upstream-instructable-rain-gauge.json`). This remix, including the adapted ESPHome configuration in `firmware/`, is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms.

Changes in this repository: the ESPHome configuration updated for ESPHome 2026.12 with English names, the wind direction worked out on the ESP32 and a built-in web page, so Home Assistant is optional; the rain gauge from the author's companion article included; a Bill of Material with US-available parts and every bearing, rod, nut and screw size on its own row; cut lengths and fixing hardware read from the print files; and a rewritten build guide. Print files unchanged (renamed in `print-files/`).
