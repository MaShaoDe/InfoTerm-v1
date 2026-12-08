<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (C) 2026 Marcel Sauder aka FerienBSD -->

# Alternative: ESP32-C3 im D1 mini Format auf Board Variante A

Stand 08.12.2026. Vorschlag, offen: nichts davon ist gebaut oder getestet. Neutrale Plattform, keine Anwendung.

## 1. Board

- TZT ESP32-C3 im D1 mini Format, ESP32-C3-MINI-1-N4, CH340G, USB-C (Angaben und Pinbild: Händlerseite AliExpress, Stand 08.12.2026, nicht gemessen).
- Abmessungen laut Händler 31,20 x 25,70 mm. Passt es in J1 und J2 (Reihenabstand): offen, am Board messen.
- Pinbelegung der Reihen laut Pinbild des Händlers:
  - Reihe TX bis 5V: IO21 (TX0), IO20 (RX0), IO18, IO10, IO7, IO6, GND, 5V.
  - Reihe EN bis 3V3: EN, IO0, IO1, IO2, IO3, IO4, IO5, 3V3.

## 2. Zuordnung auf Board Variante A (Vorschlag)

Quelle der Netze: `hardware/kicad/infoterm-v1.kicad_pcb`, Stand Rev 0.3.

| Pad | Netz | D1 mini (ESP8266) | ESP32-C3 Board |
|---|---|---|---|
| J1.1 | RESET | RST | EN |
| J1.3 | LED | D0 | IO1 |
| J1.4 | SCK | D5 | IO2 |
| J1.5 | MISO | D6 | IO3 |
| J1.6 | MOSI | D7 | IO4 |
| J1.7 | TFT_CS | D8 | IO5 |
| J1.8 | +3V3 | 3V3 | 3V3 |
| J2.3 | T_CS | D1 | IO18 |
| J2.4 | DC | D2 | IO10 |
| J2.6 | BUZ_D4 | D4 | IO6 |
| J2.7 | GND | G | GND |
| J2.8 | +5V | 5V | 5V |

Nicht belegt auf Board Variante A: J1.2, J2.1, J2.2, J2.5.

SPI Pins legt die Firmware per Software auf diese GPIOs (ESP32-C3 GPIO Matrix, Vorschlag). Ein Umbau des PCB wäre dafür nicht nötig.

## 3. Offene Punkte

- IO2 ist meines Wissens ein Strapping Pin (SCK): im ESP32-C3 Datenblatt prüfen, nicht geprüft.
- IO18 hängt meines Wissens am nativen USB (T_CS): im Datenblatt prüfen, nicht geprüft.
- Summer: Pegel von IO6 beim Start prüfen (Summer muss beim Einschalten still sein).
- Hat das Board eine Diode am 5V Pin: offen. Bis dahin nie USB am Board und J5 zugleich anschliessen.
- Strom WLAN Spitzen gegen Polyfuse 1 A und USB-C Netzteil: nicht gemessen.
- Firmware: neue Umgebung in `platformio.ini` mit eigenen Pin Flags (nicht angelegt).
