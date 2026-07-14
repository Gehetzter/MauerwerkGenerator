# Mauerwerk-Eckverband Planer

Standalone-HTML-Anwendung zur lokalen Planung eines rechteckigen Mauerwerks mit Tor- und Türöffnung.

## Technischer Stand
- Eine Datei: `index.html`
- Reines HTML/CSS/Plain JavaScript
- Keine externen Bibliotheken
- Keine Server- oder Cloud-Abhängigkeit
- Alle Berechnungen laufen lokal im Browser

## Aktuelle Eingaben (mit Defaultwerten)

| Parameter | Default |
|---|---|
| Gebäudebreite | 6.99 m |
| Gebäudelänge | 8.99 m |
| Torbreite | 3.5 m |
| Türbreite | 1 m |
| Abstand Tür zu Tor | 0 cm |
| Steinlänge | 36.5 cm |
| Steinbreite | 24 cm |
| Anzahl Reihen | 4 |
| Mörtelfugenbreite | 10 mm |
| Minimale Schnittlänge | 9 cm |

## Geometrie und Öffnungen
- Rechteckiger Grundriss
- Mauerdicke entspricht der Steinbreite
- Tor liegt mittig in der Vorderwand
- Tür liegt auf der linken Seite des Tors
- Türposition wird über Abstand `Tür zu Tor` eingestellt

## Verbandslogik
- Berechnung für alle vier Außenwände
- Berechnung über frei einstellbare Anzahl Reihen
- Reihenweise alternierender Eckverband (ungerade/gerade Reihen)
- Segmentweise Lösung zwischen Ecken und Öffnungen
- Bevorzugung ganzer Steine an Segmenträndern, wenn geometrisch sinnvoll

## Fugen- und Schnittregeln
- Normale Mörtelfuge wird in der Geometrie berücksichtigt
- Minimale Schnittlänge wird eingehalten
- Zusatz-Mörtelstücke sind erlaubt bis maximal 9 cm
- Zusatz-Mörtel wird in der SVG als eigenes rotes Mörtelstück mit Länge dargestellt
- Mörtelstücke werden in der Reihenfolge zwischen den Steinen gerendert

## Optimierung
- Möglichst wenige Schnittsteine
- Möglichst wenige ungünstige Schnittfolgen
- Wiederkehrende Schnittmaße werden bevorzugt
- Reststück-Verwendung wird analysiert

## Reststück-/Nummerierungslogik
- Fortlaufende Nummerierung über alle Reihen
- Wiederverwendete Reststücke erhalten keine eigene neue Nummer
- Stattdessen wird die Ursprungsnummer angezeigt
- Schnittsteinliste enthält Reihe, Wand, Schnitt, Rest und Wiederverwendungsinfo

## SVG-Ausgabe
- Für jede Reihe wird eine eigene SVG-Karte erzeugt
- Maßstäbliche Draufsicht
- Ganze Steine: hellgrau
- Schnittsteine: rot
- Tor: grün markiert mit Label inkl. Breite
- Tür: blau markiert mit Label inkl. Breite
- Parameterblock in der Mitte jeder SVG (tabellarisch)

## Bedienfunktionen
- `Verband berechnen`
- `Alle SVG herunterladen`
	- Exportiert jede Reihe als eigene SVG-Datei
- `Drucken`
	- Druckt alle erzeugten SVGs, jeweils eine SVG pro Seite

## Hinweise
- Der aktuelle Stand dokumentiert das implementierte Verhalten der Anwendung.
- Bei Änderungen an der Geometrielogik (insbesondere Ecken/Fugen) sollte diese README mit aktualisiert werden.
