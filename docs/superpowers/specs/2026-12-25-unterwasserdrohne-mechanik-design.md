# Unterwasserdrohne: Mechanik – Design

**Status:** Entwurf vom Auftraggeber freigegeben am 2026-12-25.
**CAD-Modell:** https://claude.ai/artifact/4CXPVmmkEKdZ98ZYDVXQyp (3D Builds, privat)

## Zweck
Autonome Drohne, die einen Schwimmteich vermisst; aus den Daten entsteht ein 3D-Modell.
Bestätigt: Es geht um Form, Tiefenprofil und Volumen, nicht um feine Details.

## Ziele
- Tauchtiefe max. 5 m, Auslegung auf 10 m (ca. 1 bar Überdruck)
- Betriebszeit 30 min (Wunsch)
- Herstellung im FDM-Drucker, PETG oder ASA, Teile höchstens 220 × 220 × 250 mm (bestätigt)
- Einbauplatz für die spätere Elektronik

**Nicht enthalten:** Elektronik, Verkabelung, Firmware, Navigation, Auswertung der Messdaten.
**Darf nicht passieren:** Wasser an der Elektronik; Drohne bleibt bei Ausfall unten.

## Ansätze
1. **Offener Rahmen mit gekauftem Acrylrohr (gewählt):** Die Dichtheit hängt nicht am Druck,
   Teile sind einzeln tauschbar. Nachteil: Zukaufteile, mehr Widerstand als eine glatte Hülle.
2. **Komplett gedruckter Druckkörper:** weniger Zukauf, aber Wasser sickert leicht zwischen den Schichten durch.
3. **Boot mit Echolot:** GPS durchgehend verfügbar, taucht aber nicht.

## Aufbau
- Durchfluteter Rahmen, ca. 450 × 350 × 250 mm; geplant 4–5 kg, nach Konstruktion ca. 9,2 kg (berechnet)
- Acrylrohr 110 mm außen, ca. 300 mm lang; Endkappen mit doppeltem O-Ring,
  eine mit Kabeldurchführungen und Entlüftung; Kappen gefräst oder gedruckt und mit Epoxid versiegelt
- 6 Thruster: 4 schräg (Fahren, Drehen, seitwärts), 2 senkrecht (Tauchen)
- Echolot nach unten, zweiter Sonarplatz zur Seite, Kamera vorn, Tiefensensor, GPS-Mast
- Herausziehbarer Schlitten: Akku 4S ca. 5 Ah, Flugregler, Raspberry Pi, Motorregler
- Leichter Auftrieb, verschiebbarer Ballast, Propellerschutz, Öse für Bergeleine

## Energie
4S × 5 Ah × 14,8 V ≈ 74 Wh, davon 80 % nutzbar ≈ 59 Wh → 30 min bei höchstens ca. 118 W im Mittel.

## Spielraum für die Konstruktion
Genaue Maße, Wandstärken, Schraubenpositionen und Aufteilung der Druckteile.
Thruster-Aufnahmen sind anpassbar, da noch keine Thruster vorhanden sind (ausgelegt auf ca. 100 mm Durchmesser).

## Offen nach der Sicherheitsprüfung (2026-12-25)
Noch nicht im CAD-Modell umgesetzt, wartet auf Freigabe:
- Magnetischer Hauptschalter für die Motoren, von außen bedienbar, Grundstellung „aus“
- Entlüftung mit Schlauchanschluss und Stopfen für den Unterdrucktest
- Hauptsicherung festlegen (vorläufig max. 30 A, Akkukabel min. 4 mm²)
- Engere Schutzgitter (Spalt höchstens 5 mm)
- Vordere Kappe mit Fenster und Acrylrohr sind noch nicht per Festigkeitstest geprüft
