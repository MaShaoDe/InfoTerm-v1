<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (C) 2026 FerienBSD aka Marcel Sauder -->

# InfoTerm v1 Variante B (Anzeige): Schaltplan und Layout Board 1

Stand 01.12.2026. Schaltung nach `hardware/Variante_D1mini_ST7789.md` (Tischtest bestätigt, 01.12.2026). Schaltplan und Platine wurden in KiCad geöffnet und geprüft. Nicht am Gerät getestet, keine Fertigungsdaten (Gerber) erzeugt.

Hardware: CERN-OHL-P-2.0.

## Prüfstand (KiCad, 01.12.2026)

| Prüfung | Ergebnis |
|---|---|
| ERC Schaltplan | 0 Fehler, 12 Warnungen: Symbolbibliothek «InfoTerm» ist in der KiCad Konfiguration nicht eingetragen (die Symbole sind im Schaltplan gespeichert) |
| DRC Platine | 0 Fehler, 0 nicht verbundene Pads, 2 Warnungen: Kreuz über dem Text «ESP32» (gewollt) |
| Footprints | aus der KiCad Bibliothek aktualisiert, Zonen gefüllt |

## Entscheide (Marcel Sauder, 01.12.2026)

- Pro Displaytyp eine eigene, schlanke Platine mit gleichem Baukasten (Aussenmasse).
- Board 1 ist Variante B mit D1 mini (ESP8266), ohne USB-C Buchse: Strom über die USB Buchse des D1 mini.
- Gleiche Aussenmasse wie Variante A (71,12 x 63,5 mm, 4 Löcher M3), damit alle Boards in dasselbe Gehäuse passen. Der D1 mini liegt hier mittig, bei Variante A an anderer Stelle.
- Display über Kabel mit JST XH Stecker 8 polig. Stecker und Kabel immer 8 polig. Bei Displays mit 7 Pins wird der überzählige Draht am Displayende abgeschnitten und isoliert (Lötbrücke JP1 dann offen, sonst führt der freie Draht 3,3 V).
- Hintergrundlicht fest an 3V3 über Lötbrücke, nicht dimmbar, kein Transistor. Gemessen 48,35 mA.
- Nur Leerplatinen, selbst gelötet. Stückzahl 5 oder 10: offen.

## Bauteile

| Ref | Teil | Footprint |
|---|---|---|
| J1 | Buchsenleiste 1x8, 2,54 mm, D1 mini Reihe RST bis 3V3 | PinSocket_1x08_P2.54mm_Vertical |
| J2 | Buchsenleiste 1x8, 2,54 mm, D1 mini Reihe TX bis 5V | PinSocket_1x08_P2.54mm_Vertical |
| J3 | JST XH 8 polig, 2,5 mm Raster, senkrecht (B8B-XH-A), Kabel zum Display | JST_XH_B8B-XH-A_1x08_P2.50mm_Vertical |
| JP1 | Lötbrücke 3V3 nach BL (offen = Licht aus) | SolderJumper-2_P1.3mm_Open_Pad1.0x1.5mm |
| TP1 bis TP8 | Testpunkte THT 1,5 mm: SCK, MOSI, CS, DC, RST, 3V3, GND, GND | TestPoint_THTPad_D1.5mm_Drill0.7mm |

## Netze

| Netz | D1 mini | Display (J3) |
|---|---|---|
| SCK | D5 | SCL (Pin 6) |
| MOSI | D7 | SDA (Pin 5) |
| TFT_CS | D6 | CS (Pin 2) |
| DC | D2 | DC (Pin 3) |
| TFT_RST | D1 | RST (Pin 4) |
| +3V3 | 3V3 | VCC (Pin 7), über JP1 auch BL (Pin 1) |
| GND | G | GND (Pin 8) |

Nicht belegt: RST, A0, D0, D8, TX, RX, D3, D4, 5V (alle mit «nicht verbunden» markiert).

J3 Pin 1 bis 8 entspricht der Reihenfolge am Modul von links nach rechts, mit Blick auf die Pad Seite: BL, CS, DC, RST, SDA, SCL, VCC, GND (Aussage Marcel Sauder, «TS» als CS gelesen). Das 7P Modul ist gleich belegt ohne BL (getestet). Das Kabel wird Draht für Draht nach Pad Name angelötet (J3 Pin 1 an BL, Pin 8 an GND), eine Spiegelung spielt dabei keine Rolle.

## Layout

`infoterm-v1-b.kicad_pcb`: 71,12 x 63,5 mm, 2 Lagen, GND Fläche auf beiden Lagen, Leiterbahn 0,3 mm (3V3 und BL 0,5 mm), Via 0,8 / 0,4 mm.

- D1 mini: mittig, Antenne links ohne Kupfer, USB rechts. Von oben gesehen liegt die Reihe TX bis 5V (J2) oben und die Reihe RST bis 3V3 (J1) unten (nach Foto des D1 mini).
- J3 steht rechts hinter dem Board, um 90 Grad im Uhrzeigersinn gedreht (Pin 1 oben, Pin 8 unten), oberhalb der USB Achse, damit der USB Stecker frei bleibt. JP1 liegt oben links von J3 nahe Pin 1.
- Testpunkte: DC und RST oberhalb des D1 mini, SCK, MOSI, CS und 3V3 unten rechts, GND zweimal. BL hat keinen Testpunkt (messbar an J3 Pin 1 oder JP1).
- Silkscreen: Pin Namen des D1 mini neben den Pads (nicht auf den Pads), «D1 mini ESP8266» mit durchgestrichenem «ESP32», USB, Antenna, no copper, J1, J2, «J3 Display». Rückseite: «Solder side», Copyright.

## Offen

- Ausdruck 1:1 (Massstab 100 %) mit aufgelegtem D1 mini und XH Stecker: Reihenabstand, Platz für den USB Stecker neben J3, Passung im Gehäuse.
- J3 Pin Reihenfolge am Modul bestätigen.
- Test am Gerät (Aufbau, Anzeige, Hintergrundlicht).
- Gehäuse: nicht begonnen. Gerber Dateien, Fertiger und Stückzahl: offen.
- Variante A (`hardware/kicad/`): Reihenlage des D1 mini mit dem Foto vergleichen, möglicherweise vertauscht (nicht geprüft).
- Symbolbibliothek «InfoTerm» in KiCad einbinden, um die ERC Warnungen zu beseitigen (Vorschlag).
