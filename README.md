# LED-Kerzen-Labor

Interaktive Simulation einer LED-Kerze mit 1–3 LEDs in einer Wachshülle – zum Spielen mit Flacker-Parametern und als Vorlage für eigene Umbauten.

**Live:** https://ceear.github.io/led-kerzen-labor/

## Funktionen

- Presets: Ruhige Kerze, Teelicht, Kirchenkerze, Zugluft, Feuerschale, Billig-LED
- Regler für Trägheit, Zielwechsel, Helligkeitsbereich, Zittern, Windstöße, LED-Kopplung, Versatz pro LED, Farbtemperatur und Farb-Kopplung
- Helligkeitsverlauf der letzten 6 Sekunden und PWM-Werte pro LED (Gamma 2,2)
- Export als Arduino-/ESP32-Code mit den aktuellen Werten – gleiche 20-ms-Tick-Logik wie die Simulation

## Prinzip

Statt pro Frame einen Zufallswert zu setzen, wird regelmäßig eine neue Zielhelligkeit gewürfelt und träge (Tiefpass) angefahren. Dazu kommen feines Zittern, seltene Windstöße und eine Farbverschiebung Richtung Rot bei sinkender Helligkeit. Mehrere LEDs teilen sich einen gemeinsamen Verlauf (Kopplung) mit zeitlichem Versatz von unten nach oben.

Eine einzige `index.html`, keine Abhängigkeiten.
