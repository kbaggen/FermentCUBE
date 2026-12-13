# Third-party notices

The FermentCUBE firmware is closed source, but it is built with the open-source libraries listed below. Each library stays under its own licence, and its copyright belongs to its authors. The full licence text of each library is at the link given, and is part of these notices.

| Library | Author | Licence |
|---|---|---|
| [Arduino core for ESP32](https://github.com/espressif/arduino-esp32) (incl. WiFi, WebServer, HTTPClient, WiFiClientSecure, ESPmDNS, NetBIOS, Wire, SPIFFS, base64) | Espressif Systems and contributors | [LGPL 2.1](https://github.com/espressif/arduino-esp32/blob/master/LICENSE.md) |
| [ESP-IDF](https://github.com/espressif/esp-idf) (used by the Arduino core) | Espressif Systems and contributors | [Apache 2.0](https://github.com/espressif/esp-idf/blob/master/LICENSE), with third-party parts as listed in its [COPYRIGHT](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/COPYRIGHT.html) |
| [M5Unified](https://github.com/m5stack/M5Unified) | M5Stack | [MIT](https://github.com/m5stack/M5Unified/blob/master/LICENSE) |
| [FastLED](https://github.com/FastLED/FastLED) | FastLED contributors | [MIT](https://github.com/FastLED/FastLED/blob/master/LICENSE) |
| [WiFiManager](https://github.com/tzapu/WiFiManager) | tzapu and contributors | [MIT](https://github.com/tzapu/WiFiManager/blob/master/LICENSE) |
| [ArduinoJson](https://github.com/bblanchon/ArduinoJson) | Benoit Blanchon | [MIT](https://github.com/bblanchon/ArduinoJson/blob/7.x/LICENSE.txt) |
| [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) (incl. NimBLEBeacon) | h2zero, based on Apache Mynewt NimBLE | [Apache 2.0](https://github.com/h2zero/NimBLE-Arduino/blob/master/LICENSE) |
| [OneWire](https://github.com/PaulStoffregen/OneWire) | Paul Stoffregen and others | [MIT-style](https://github.com/PaulStoffregen/OneWire/blob/master/OneWire.cpp) (in the source file) |
| [EcoDs18b20](https://github.com/ecosensors/EcoDs18b20) | EcoSensors (© 2026) | [MIT](https://github.com/ecosensors/EcoDs18b20/blob/master/LICENSE) |
| [ESP32SSDP](https://github.com/luc-github/ESP32SSDP) | Hristo Gochkov, Luc Lebosse, based on uSSDP by Filippo Sallemi | [MIT](https://github.com/luc-github/ESP32SSDP/blob/master/LICENSE) |

## About the LGPL 2.1 (Arduino core for ESP32)

The Arduino core for ESP32 is under the GNU Lesser General Public License 2.1. It is linked into the firmware. As the LGPL requires, if you want to rebuild the firmware with a modified version of the Arduino core, you can ask for the object files of the FermentCUBE firmware by opening an issue at [github.com/kbaggen/FermentCUBE](https://github.com/kbaggen/FermentCUBE/issues). The source code of the Arduino core itself is available at the link above.

## Licence texts

- MIT: https://opensource.org/license/mit
- Apache 2.0: https://www.apache.org/licenses/LICENSE-2.0
- LGPL 2.1: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html
