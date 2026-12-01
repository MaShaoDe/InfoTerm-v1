<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (C) 2026 FerienBSD aka Marcel Sauder -->

# InfoTerm v1 Variante B (Anzeige): Schaltplan Board 1

Stand 01.12.2026. Vorschlag, offen: `infoterm-v1-b.kicad_sch` wurde als Text erzeugt und nie in KiCad geöffnet oder geprüft (kein ERC). Beim Öffnen können Fehler auftreten. Schaltung nach `hardware/Variante_D1mini_ST7789.md` (Tischtest bestätigt, 01.12.2026).

Hardware: CERN-OHL-P-2.0.

## Entscheide (Marcel Sauder, 01.12.2026)

- Pro Displaytyp eine eigene, schlanke Platine mit gleichem Baukasten (Aussenmasse, Lage D1 mini).
- Board 1 ist Variante B mit D1 mini (ESP8266), ohne USB-C Buchse: Strom über die USB Buchse des D1 mini.
- Gleiche Aussenmasse und gleiche Lage des D1 mini wie Variante A (71,12 x 63,5 mm, Antenne ohne Kupfer, 4 Löcher M3), damit alle Boards in dasselbe Gehäuse passen. Offen: Passt das für Board 1?
- Display über Kabel mit JST XH Stecker 8 polig. Stecker und Kabel immer 8 polig. Bei Displays mit 7 Pins wird der überzählige Draht am Displayende abgeschnitten und isoliert (Lötbrücke JP1 dann offen, sonst führt der freie Draht 3,3 V).
- Hintergrundlicht fest an 3V3 über Lötbrücke, nicht dimmbar, kein Transistor.
- Nur Leerplatinen, selbst gelötet, Muster 5 oder 10 Stück (offen).

## Bauteile (Vorschlag)

| Ref | Teil | Footprint (Vorschlag) |
|---|---|---|
| J1, J2 | Buchsenleiste 1x8, 2,54 mm, für D1 mini (Reihenabstand am Board messen, offen) | PinSocket_1x08 |
| J3 | JST XH 8 polig, 2,5 mm Raster, senkrecht (B8B-XH-A), Kabel zum Display | JST_XH_B8B-XH-A_1x08_P2.50mm_Vertical |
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

- Reihenfolge J3 Pin 1 bis 8 = Reihenfolge am Modul von links nach rechts (Aussage Marcel Sauder, 01.12.2026, «TS» als CS gelesen, offen): BL, CS, DC, RST, SDA, SCL, VCC, GND. Das 7P Modul ist gleich belegt ohne BL (getestet). Die Reihenfolge gilt mit Blick auf die Pad Seite des Moduls (von unten). Da das Display über Kabel angeschlossen wird, löten wir Draht für Draht nach Pad Name (J3 Pin 1 an BL, Pin 8 an GND), die Spiegelung spielt dann keine Rolle. Nur bei direktem Stecken auf die Platine wäre die Reihenfolge gespiegelt.
- Hintergrundlicht: gemessen 48,35 mA (Marcel Sauder, 01.12.2026), Leiterbahn für BL und 3V3 mit 0,5 mm planen.
- Gehäuse: nicht begonnen.
- DRC und Gerber Dateien: offen.
- Schaltplan in KiCad öffnen, ERC ausführen.

## Layout (Entwurf, offen)

`infoterm-v1-b.kicad_pcb`: Aussenmasse 71,12 x 63,5 mm, 4 Löcher M3, Antennenfreistellung (links neben dem D1 mini kein Kupfer) und Reihenabstand der Stecker J1, J2 aus Variante A, aber der D1 mini ist um 10,16 mm nach oben verschoben: Er liegt mittig, das USB Ende liegt auf der Mittelachse der Platine (weg von den Schrauben, offen: am echten Board prüfen). Mit Antenne links und USB rechts liegt von oben gesehen die Reihe TX bis 5V (J2) oben und die Reihe RST bis 3V3 (J1) unten (nach Foto des D1 mini vom 01.12.2026). Variante A hat den D1 mini an anderer Stelle, nur die Aussenmasse ist gleich.

J3 (XH 8 polig) steht rechts hinter dem Board, um 90 Grad im Uhrzeigersinn gedreht (Pin 1 oben, Pin 8 unten), oberhalb der USB Achse, damit der USB Stecker frei bleibt (offen: Platz für den Stecker am echten Aufbau prüfen). JP1 (Lötbrücke) liegt oben links von J3 nahe Pin 1 (BL).

Silkscreen wie bei Variante A: Pin Namen des D1 mini innen neben den Pads (nicht auf den Pads), «D1 mini ESP8266» mit durchgestrichenem «ESP32», Hinweise USB, Antenna und no copper, J1, J2 und «J3 Display»; Rückseite «Solder side».

Testpunkte (THT, 1,5 mm), beschriftet mit «TP» und Netzname neben dem Pad (kein Kupfer unter der Beschriftung): TP1 SCK, TP2 MOSI, TP3 CS, TP4 DC, TP5 RST, TP6 3V3, TP7 und TP8 GND. DC und RST liegen oberhalb des D1 mini, SCK, MOSI, CS und 3V3 unten rechts. BL hat keinen Testpunkt (messbar an J3 Pin 1 oder JP1).

2 Lagen, GND Fläche auf beiden Lagen, Leiterbahn 0,3 mm (3V3 und BL 0,5 mm), Via 0,8 / 0,4 mm.

Offen:
- Die Datei wurde als Text erzeugt. Marcel Sauder hat den ersten Stand in KiCad geprüft (ERC und DRC ohne Fehler). Dieser neue Stand mit verschobenem D1 mini, J3 rechts und Testpunkten ist nicht in KiCad geprüft. Eigene Prüfung (Abstand 0,2 mm, Randabstand 0,3 mm, Verbindung aller Pads ausser GND) ohne Befund.
- Footprints J1, J2, J3, JP1 aus der KiCad Bibliothek aktualisieren (die erzeugten weichen ab).
- Vor dem DRC alle Zonen füllen (Taste B). GND Pads sind nur über die Flächen verbunden.
- DRC und Gerber Dateien: offen.
