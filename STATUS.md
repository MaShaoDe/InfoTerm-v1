# Status InfoTerm v1

Höchstens 30 Zeilen. Immer überschreiben, nicht anhängen. Erledigtes streichen.

## Stand
- Firmware 0.1.0 (Vorschlag): neutraler Prototyp aus der Arbeitszeit Terminal Firmware 0.11.0. ID und PIN am Touch Display, Infoseite bei 4 Sekunden Druck, Web Menü, WLAN aus `secrets.txt`. Die neutrale Fassung ist nicht kompiliert und nicht am Gerät getestet (offen). Marcel Sauder: Das InfoTerm läuft im Live Betrieb (Aussage 01.12.2026), mit welcher Firmware, ist nachzutragen.
- Variante A, Touch: D1 mini Klon, Display MSP2807 (ILI9341, XPT2046), Summer SFM-20B über BC557 mit 1,5 kΩ an D4. Siehe `hardware/Spezifikation.md`. PCB: Layout in `hardware/kicad/` in Arbeit. Reihenlage des D1 mini war vertauscht, J1 und J2 getauscht (Vorschlag, in KiCad nicht geprüft). Bahnen der 12 betroffenen Netze neu geführt (orthogonal, Vorschlag), DRC 0 Fehler (Marcel Sauder, 01.12.2026), Gerber offen.
- Variante B, Anzeige: D1 mini, Display GMT020-02-8P (ST7789, 240 x 320, 2 Zoll, ohne Touch), CS an D6, DC an D2, RST an D1. Siehe `hardware/Variante_D1mini_ST7789.md`. Treiber im Tischtest bestätigt (Marcel Sauder, 01.12.2026). Die Anwendung dazu (Ticker) liegt im Repository YongWu-NLMs. PCB: `hardware/kicad-variante-b/`, ERC 0 Fehler, DRC 0 Fehler (01.12.2026). Leerplatinen laut Marcel Sauder bei JLCPCB bestellt (5 Stück, 01.12.2026, Lieferung in 2 bis 3 Wochen). Nicht am Gerät getestet, 1:1 Ausdruck nicht gemacht.

## Offen
- Hintergrundlicht (Variante B): gemessen 48,35 mA, fest an 3V3 über Lötbrücke JP1 (Marcel Sauder), kein Transistor. Summer (Variante A): Stromaufnahme und Lautstärke bei 3,3 V messen.
- PCB Variante B: Test am Gerät, Passung D1 mini, XH Stecker und USB Stecker prüfen, Gehäuse. PCB Variante A: Footprints aus Bibliothek aktualisiert (Marcel Sauder), Bahnen an J3 für die grösseren Pads angepasst (Vorschlag, DRC offen), Beschriftung der D1 mini Pads in KiCad prüfen, Gerber. Gemeinsame Platine für A und B: entschieden gegen (eine Platine pro Displaytyp).
- Stromversorgung (Vorschlag: USB-C Buchse), Gehäuse, Fertiger und Stückzahl für beide Varianten.
- Lizenztexte (GPL-3.0, CERN-OHL-P-2.0, CC-BY-4.0) unter `LICENSES/` fehlen noch.
- Test der neutralen Firmware am Gerät: Kompilieren, Infoseite, Web Menü.

## Stolpersteine
- Variante B: CS nie an D8, sonst lässt sich der D1 mini nicht flashen. Display RST nie an den Pin «RST» des D1 mini (Neustartschleife). Flags `TFT_MOSI`, `TFT_SCLK`, `TFT_MISO` nicht setzen (Watchdog Neustart).
