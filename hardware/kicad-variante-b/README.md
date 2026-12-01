<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (C) 2026 FerienBSD aka Marcel Sauder -->

# InfoTerm v1 Variante B (Anzeige): Schaltplan Board 1

Stand 01.12.2026. Vorschlag, offen: `infoterm-v1-b.kicad_sch` wurde als Text erzeugt und nie in KiCad geöffnet oder geprüft (kein ERC). Beim Öffnen können Fehler auftreten. Schaltung nach `hardware/Variante_D1mini_ST7789.md` (Tischtest bestätigt, 01.12.2026).

Hardware: CERN-OHL-P-2.0.

## Entscheide (Marcel Sauder, 01.12.2026)

- Pro Displaytyp eine eigene, schlanke Platine mit gleichem Baukasten (Aussenmasse, Lage D1 mini).
- Board 1 ist Variante B mit D1 mini (ESP8266), ohne USB-C Buchse: Strom über die USB Buchse des D1 mini.
- Hintergrundlicht fest an 3V3 über Lötbrücke, nicht dimmbar, kein Transistor.
- Nur Leerplatinen, selbst gelötet, Muster 5 oder 10 Stück (offen).

## Bauteile (Vorschlag)

| Ref | Teil | Footprint (Vorschlag) |
|---|---|---|
| J1, J2 | Buchsenleiste 1x8, 2,54 mm, für D1 mini (Reihenabstand am Board messen, offen) | PinSocket_1x08 |
| J3 | Buchsenleiste 1x8 für das Display | PinSocket_1x08 |
| JP1 | Lötbrücke 3V3 nach BL | SolderJumper-2 |

## Netze

| Netz | D1 mini | Display |
|---|---|---|
| SCK | D5 | SCL |
| MOSI | D7 | SDA |
| TFT_CS | D6 | CS |
| DC | D2 | DC |
| TFT_RST | D1 | RST |
| +3V3 | 3V3 | VCC, über JP1 auch BL |
| GND | G | GND |

Nicht belegt: RST, A0, D0, D8, TX, RX, D3, D4, 5V (alle mit «nicht verbunden» markiert).

## Offen

- Reihenfolge der 8 Pins am Display Modul (Annahme: BL, CS, DC, RST, SDA, SCL, VCC, GND) am Modul prüfen.
- Hintergrundlicht: gemessen 48,35 mA (Marcel Sauder, 01.12.2026), Leiterbahn für BL und 3V3 mit 0,5 mm planen.
- Layout, DRC, Gerber Dateien, Gehäuse: nicht begonnen.
- Schaltplan in KiCad öffnen, ERC ausführen.
