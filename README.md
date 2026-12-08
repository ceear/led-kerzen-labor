# LED-Kerzen-Labor

Interaktive Simulation einer LED-Kerze mit 1–3 LEDs in einer Wachshülle – zum Spielen mit Flacker-Parametern und als Vorlage für eigene Umbauten.

**Live:** https://ceear.github.io/led-kerzen-labor/

## Funktionen

- Presets: Echte Kerze (gemessen), Ruhige Kerze, Teelicht, Kirchenkerze, Zugluft, Feuerschale, Billig-LED
- Regler für Trägheit, Zielwechsel, Helligkeitsbereich, Zittern, Windstöße (Stärke und Schwingfrequenz), LED-Kopplung, Versatz pro LED, LED-Abstand, Farbtemperatur und Farb-Kopplung
- Farbe und Pegel pro LED wählbar: RGB-LED (Kelvin), Warmweiß, Gelb/Amber, Orange, Rot – zum Ausprobieren von Mischungen aus einfachen bedrahteten LEDs
- Helligkeitsverlauf der letzten 6 Sekunden und PWM-Werte pro LED (Gamma 2,2)
- Export als Arduino-/ESP32-Code mit den aktuellen Werten (12-Bit-PWM für einfarbige LEDs, RGB für adressierbare) – gleiche 20-ms-Tick-Logik wie die Simulation

## Prinzip

Statt pro Frame einen Zufallswert zu setzen, wird regelmäßig eine neue Zielhelligkeit gewürfelt und träge (Tiefpass) angefahren. Dazu kommen feines Zittern, seltene Windstöße und eine Farbverschiebung Richtung Rot bei sinkender Helligkeit. Mehrere LEDs teilen sich einen gemeinsamen Verlauf (Kopplung) mit zeitlichem Versatz von unten nach oben.

Windstöße sind wahlweise ein kurzer Einbruch oder – wie bei echten Flammen gemessen – eine gedämpfte Schwingung (ca. 5–10 Hz), die nach 1–2 s abklingt.

Eine einzige `index.html`, keine Abhängigkeiten.

## Referenzen

Messungen und Analysen echter Kerzen, auf denen das Preset „Echte Kerze (gemessen)“ beruht:

- Tim (cpldcpu): [„Reverse engineering“ a real candle](https://cpldcpu.github.io/2016/01/05/reverse-engineering-a-real-candle) – Photodiode am Oszilloskop; ruhige Flamme mit langsamer, kleiner, normalverteilter Schwankung, bei Luftzug Schwingung um 5 Hz
- Tim (cpldcpu): [Hacking a candle flicker LED](https://cpldcpu.wordpress.com/2013/12/08/hacking-a-candleflicker-led/) – Analyse des Algorithmus billiger Flacker-LEDs (LFSR)
- Pierre Muth: [Another Candle](https://hackaday.io/project/29331-another-candle) – Messung, Analyse und Nachbau auf PIC10F320 ([Code](https://github.com/pierre-muth/another-candle))
- Philip Ching, Cornell University: [Synthesis of a LED-Candle with Realistic Dynamics](https://people.ece.cornell.edu/land/courses/eceprojectsland/STUDENTPROJ/2001to2002/pc59/) – Flammendynamik bei ruhiger und bewegter Luft
- [Flickering candle flames and their collective behavior](https://arxiv.org/abs/2207.02019) (arXiv) – Flackerfrequenz einzelner und gebündelter Kerzen
