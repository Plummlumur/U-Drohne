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

## Offen nach der Sicherheitsprüfung (2026-12-25)
Noch nicht im CAD-Modell umgesetzt, wartet auf Freigabe:
- Sicherung 10 A direkt an jedem Akku, vor dem Stecker
- Abschaltung bei leerem Akku (ca. 6,0 V, trennt alles) und Wasserstoff-Katalysator im Rohr
- Zugstange isolieren (nahe an Akku und Steuerplatine)
- Software: Motorfreigabe erst ca. 10 s nach dem Einschalten
