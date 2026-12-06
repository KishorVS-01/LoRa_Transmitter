# Wiring Guide

The sketch uses GPIO15 (SS), GPIO16 (RST) and GPIO2 (DIO0), which are `D8`, `D0` and `D4` on a **NodeMCU ESP8266**. The SPI pins are the board's hardware SPI.

| LoRa module (SX1276/SX1278, e.g. Ra-02) | NodeMCU ESP8266 | GPIO |
|-----------------------------------------|-----------------|------|
| VCC                                     | 3V3             | –    |
| GND                                     | GND             | –    |
| NSS (CS)                                | D8              | 15   |
| RST                                     | D0              | 16   |
| DIO0                                    | D4              | 2    |
| SCK                                     | D5              | 14   |
| MISO                                    | D6              | 12   |
| MOSI                                    | D7              | 13   |

## Notes
- **3.3 V only.** SX127x modules must not be powered from 5 V.
- **Attach the antenna before powering on.** Transmitting without an antenna can damage the module.
- **Boot pins:** D8 (GPIO15) and D4 (GPIO2) affect booting. If upload or boot fails, disconnect the LoRa NSS/DIO0 wires temporarily.
- **Frequency:** the sketch uses 433 MHz. Use a module and antenna for your legal band (433 MHz, 868 MHz or 915 MHz depending on your region) and change `433E6` on both boards.
- The transmitter and receiver must use the same frequency (and the same sync word, spreading factor and bandwidth if you change them).
