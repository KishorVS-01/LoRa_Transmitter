# 📡 LoRa Transmitter (Sender)

A simple **LoRa transmitter** for the **ESP8266 (NodeMCU)** and an SX1276/SX1278 LoRa module (433 MHz). It sends a text message over LoRa every 3 seconds and prints what it sends to the Serial Monitor. It is the sender half of a LoRa link and pairs with the **LoRa Receiver** project.

## Features

- Sends a LoRa packet at 433 MHz every 3 seconds
- Message is a simple string (`hi lora` by default), easy to replace with sensor data
- Prints each transmission to the Serial Monitor (9600 baud)
- Reports `LoRa Error` and halts if the module is not detected

## Hardware Required

| Component | Qty |
|-----------|-----|
| NodeMCU ESP8266 (or compatible) | 1 |
| LoRa module SX1276/SX1278 (e.g. Ra-02, 433 MHz) | 1 |
| 433 MHz antenna | 1 |
| Jumper wires, breadboard | – |

You also need a receiver node on the same frequency (see the LoRa Receiver project).

## Wiring

| LoRa module | NodeMCU | GPIO |
|-------------|---------|------|
| VCC | 3V3 | – |
| GND | GND | – |
| NSS | D8 | 15 |
| RST | D0 | 16 |
| DIO0 | D4 | 2 |
| SCK | D5 | 14 |
| MISO | D6 | 12 |
| MOSI | D7 | 13 |

See [docs/wiring.md](docs/wiring.md) for important notes (3.3 V only, antenna, boot pins).

## Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software)
- ESP8266 board package (add `http://arduino.esp8266.com/stable/package_esp8266com_index.json` in *Preferences → Additional Boards Manager URLs*, then install **esp8266** from Boards Manager)
- Library (Library Manager): **LoRa** by Sandeep Mistry

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/LoRa_Transmitter.git
   cd LoRa_Transmitter
   ```
2. Open `Transmitter/Transmitter.ino` in the Arduino IDE.
3. Select **Tools → Board → NodeMCU 1.0 (ESP-12E Module)** and the correct port.
4. Upload, then open the Serial Monitor at **9600 baud**.
5. You should see `Sender Host`, then `Sending Data: hi lora` every 3 seconds.

## Testing

Flash the LoRa Receiver sketch to a second board. Each message sent by this transmitter appears on the receiver's Serial Monitor as `Receiving Data: hi lora`.

## Configuration

| Setting | Where | Default |
|---------|-------|---------|
| Message | `String data` | `"hi lora"` |
| Send interval | `delay(3000)` in `loop()` | 3 seconds |
| Frequency | `LoRa.begin(433E6)` | 433 MHz |
| Chip select / reset / DIO0 pins | `#define SS / RST / DIO0` | 15 / 16 / 2 |

Use the frequency allowed in your country and keep it identical on the transmitter and receiver.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `LoRa Error` on start | Check wiring, 3.3 V power and the NSS/RST/DIO0 pins. |
| Receiver gets nothing | Same frequency on both nodes? Antennas attached? Nodes within range? |
| Upload or boot fails | Temporarily disconnect the wires on D8 and D4 (boot pins). |
| Garbled characters | Set the Serial Monitor to 9600 baud. |

## Project Structure

```
LoRa_Transmitter/
├── Transmitter/
│   └── Transmitter.ino    # Transmitter sketch
├── docs/
│   └── wiring.md          # Wiring guide
├── .gitignore
├── LICENSE
└── README.md
```

## Future Improvements

- Send real sensor readings (temperature, soil moisture, water level)
- Add a node ID or sync word so receivers can tell senders apart
- Adjust transmit power, spreading factor and bandwidth for range
- Use deep sleep between transmissions to save battery

## License

Released under the [MIT License](LICENSE).
