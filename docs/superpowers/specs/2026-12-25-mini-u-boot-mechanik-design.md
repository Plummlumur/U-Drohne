# Mini-U-Boot (Variante 2): Mechanik – Design

**Status:** Entwurf konstruiert, noch nicht baureif. Nichts davon wurde gebaut oder im Wasser getestet.
**CAD-Modell:** https://claude.ai/artifact/EiuApJyXg7hJmNczFjaWWU (3D Builds, privat)

## Vorgaben
- Möglichst klein und einfach, einfache Sensoren, U-Boot-Form
- Zwei Propeller, Tauchen mit Druckluft
- Teich 250 × 50 m, max. 5 m tief; Akkuwechsel zwischen den Fahrten ist in Ordnung
- FDM-Druck in PETG, Bauraum 220 × 220 × 250 mm

## Aufbau (berechnet)
- Ca. 53 × 22 × 17 cm, ca. 2,5 kg; Acrylrohr 90 × 3 mm, 262 mm lang
- Zwei Propeller 50 mm in Schutzdüsen, ein gemeinsames Tiefenruder
- Tauchblase ca. 100 ml, Membranpumpe und Magnetventil
- Auftrieb ca. 95 g mit voller, ca. 20 g mit leerer Blase
- NiMH-Akku 7,2 V / 3000 mAh, Magnetstecker als Hauptschalter
- Ultraschallsensor nach unten, Drucksensor, GPS im Turm

## Sicherheitsänderungen (freigegeben, eingebaut am 2026-12-27)
- Sicherung 10 A an jedem Akku, 4 mm vor dem Akku und vor dem Stecker (XT60)
- Unterspannungsschutz: soll bei 6,0 V alles abschalten und aus bleiben
- Wasserstoff-Katalysator hinten oben im Rohr
- Zugstange und Muttern isoliert, bis auf die letzte Mutter an der hinteren Kappe und die Dichthülse
- Ballastblock 63 mm statt 81 mm, damit der Auftrieb gleich bleibt

## Offen
- Passende Kaufteile für Unterspannungsschutz und Katalysator sind noch nicht gefunden
- Software: Motorfreigabe erst ca. 10 s nach dem Einschalten, Auftauchen ab ca. 6,6 V
- Motoren, Servo, Sensor und Akku sind Platzhalter; vor dem Druck an gekaufte Teile anpassen
