# RFID Based Door Lock Access Control System using Arduino
An RFID-based door access control system built on Arduino Uno. The door unlocks only for authorised RFID cards, and the system status is shown on an LCD.

## How it works
1. The system initializes the LCD and RFID reader and shows "Put your card".
2. The user scans an RFID card.
3. The MFRC522 reader reads the card UID.
4. Arduino compares it with the stored authorized UID.
5. **Match:** the servo rotates, the door unlocks and the LCD shows "Door is Open". Scanning the card again closes the door ("Door is Closed").
6. **No match:** the door stays locked and the LCD shows "Wrong Card".

## Components
| Component | Details |
|---|---|
| Arduino Uno R3 | ATmega328P, main controller |
| MFRC522 RFID reader | 13.56 MHz, SPI interface |
| RFID card/tag | Used as the authentication key |
| 16x2 LCD with I2C module | HD44780, I2C address 0x27 |
| SG90 servo motor | 180 degrees, locks/unlocks the door |
| Breadboard, jumper wires, USB power | |

## Software
- Arduino IDE (Arduino C/C++)
- Libraries: `SPI.h`, `MFRC522.h`, `LiquidCrystal_I2C.h`, `Servo.h`

## Results
- Valid card: UID verified, servo opens the door
- Invalid card: access denied, door stays locked
- LCD shows the door status

## Advantages
Keyless, low cost, fast access, easy to use and maintain.

## Limitations
Limited security, small memory, no built-in networking, short reading range, depends on power.

## Future scope
- IoT integration for remote access via Wi-Fi and a phone app
- Cloud dashboard with entry logs and alerts
- Fingerprint or face recognition as a second factor

## Applications
Home security, office access control, hotels.

## Project details
Built in 2026 as a B.Tech ECE project at AWH Engineering College.

**Guide:** Manu Prasad

**Team:**
- Aagney M
- Aarcha Sunil M
- Hajara Hafiz
- Hridhya E
- Rifa Riyas P M

## Files
- `code/` Arduino sketch
- `docs/` project presentation
- `images/` circuit diagram and photos
