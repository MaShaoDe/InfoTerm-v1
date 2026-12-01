<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright (C) 2026 FerienBSD aka Marcel Sauder -->

# Hardware Variante: D1 mini mit Display ST7789 (2 Zoll, ohne Touch)

Stand 01.12.2026. Neutrale Plattform für Anzeigen aller Art. Die Anwendungen liegen in eigenen Repositories (zum Beispiel ein Ticker in YongWu-NLMs). Quelle: Aufbau auf dem Breadboard (Tischtest Marcel Sauder, 01.12.2026). Alles, was nicht gemessen oder nicht bestätigt ist, steht als «offen» oder «Vorschlag».

## 1. Bauteile

| Teil | Typ | Anzahl | Stand |
|---|---|---|---|
| Mikrocontroller Board | D1 mini mit ESP8266 | 1 | bestätigt |
| Display | 2,0 Zoll TFT SPI, 240 x 320, Treiber ST7789, 3,3 V Logik (Modul OTFT-SPI GMT020-02-8P) | 1 | Treiber bestätigt im Tischtest (Farben und Rahmen richtig) |
| Hintergrundlicht | am Modulpin BL | | im Test an 3V3, schaltbar: offen (siehe 3) |

Das Modul hat keinen Touch, keinen MISO Pin und keinen SD Slot.

## 2. Pinbelegung

| Display Modul | D1 mini | GPIO | Bemerkung |
|---|---|---|---|
| VCC | 3V3 | | Logikpegel 3,3 V, nie 5 V |
| GND | G | | |
| SCL | D5 | 14 | feste Hardware SPI Leitung (SCK) |
| SDA | D7 | 13 | feste Hardware SPI Leitung (MOSI) |
| CS | D6 | 12 | siehe 2.1 |
| DC | D2 | 4 | |
| RST | D1 | 5 | nicht der Pin «RST» des D1 mini |
| BL | 3V3 | | im Test dauernd an |

### 2.1 Warum CS an D6 und nicht an D8

Mit CS an D8 (GPIO15) liess sich der D1 mini nicht mehr flashen. Beim Start muss GPIO15 tief sein, das Modul zieht CS aber hoch (Vermutung, nicht gemessen). Mit CS an D6 (GPIO12) geht das Flashen mit angestecktem Display. Das Pin RST des D1 mini darf nicht mit dem Display RST verbunden werden: Das Display setzt RST beim Start tief und würde den ESP8266 dauernd neu starten (Neustartgrund «rst cause:2» im Tischtest).

## 3. Hintergrundlicht (offen)

Vorschlag für schaltbares Licht (Nachtabschaltung): Pin D0 (GPIO16) über einen kleinen NPN Transistor (zum Beispiel BC547 mit 1 kΩ an der Basis). Der Strom des Moduls ist nicht gemessen. Viele Module ziehen 20 bis 40 mA, das ist für einen GPIO Pin des ESP8266 grenzwertig.

## 4. Flags für TFT_eSPI (PlatformIO, im Tischtest erprobt)

```
-DUSER_SETUP_LOADED=1
-DST7789_DRIVER=1
-DTFT_RGB_ORDER=TFT_BGR
-DTFT_WIDTH=240
-DTFT_HEIGHT=320
-DTFT_CS=12
-DTFT_DC=4
-DTFT_RST=5
-DSPI_FREQUENCY=20000000
```

Nicht setzen: `TFT_MOSI`, `TFT_SCLK`, `TFT_MISO`. Beim ESP8266 sind SCL und SDA feste Hardware Pins, die Flags führten im Tischtest zu einem Neustart des Programms (Watchdog).

## 5. Offen

- Dediziertes PCB (Schaltplan, Layout, Gerber Dateien, Fertiger, Stückzahl, Gehäuse): geplant, noch nicht begonnen.
- Strom des Hintergrundlichts und Schaltung (3).
- Stromversorgung (USB-C Buchse auf dem PCB als Vorschlag, wie bei der Variante mit Touch).
