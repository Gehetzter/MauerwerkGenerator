# Anforderungen: HTML-Anwendung zur Planung eines Mauerwerk-Eckverbands

## Allgemeines
Es soll eine eigenständige HTML-Datei (index.html) erstellt werden, die ohne Installation oder Webserver direkt im Browser lauffähig ist.

### Technische Anforderungen
- Nur HTML, CSS und Plain JavaScript verwenden.
- Keine externen Bibliotheken oder Frameworks.
- Keine Abhängigkeiten von Internetdiensten.
- Alle Berechnungen erfolgen lokal im Browser.
- Die SVG-Ausgabe wird direkt in die Webseite eingebettet.
- Kein PDF-Export erforderlich.

---

## Eingabewerte
Folgende Eingabefelder sollen vorhanden sein:

| Parameter | Standardwert |
|---|---|
| Gebäudebreite | 7 m |
| Gebäudelänge | 9 m |
| Torbreite | 4 m |
| Türbreite | 1 m |
| Steinlänge | 36 cm |
| Steinbreite | 24 cm |
| Steinhöhe | 24 cm |
| Mörtelfugenbreite | 10 mm |
| Minimale Schnittlänge | 9 cm |

Zusätzlich soll ein Button **Verband berechnen** vorhanden sein.

---

## Gebäude
Es handelt sich um einen rechteckigen Grundriss.

- Breite und Länge sind frei einstellbar.
- Die Mauerdicke entspricht der Steinbreite.
- Berechnet werden alle vier Außenwände.

---

## Öffnungen
### Tor
- Das Tor befindet sich mittig in der Gebäudebreite.
- Es liegt in der Vorderwand.

### Tür
- Die Tür befindet sich rechts neben dem Tor.
- Sie wird mittig im verbleibenden Wandstück zwischen Tor und rechter Gebäudeecke angeordnet.

---

## Verband
Es soll ein klassischer Eckverband erzeugt werden.

### Erste Reihe
- Beginn mit einem ganzen Läuferstein.
- Die angrenzende Wand beginnt mit einem um 90° gedrehten Binderstein.
- Dadurch entsteht eine verzahnte Mauerecke.

### Zweite Reihe
- Die Eckausbildung wird spiegelbildlich zur ersten Reihe ausgeführt.
- Der Verband setzt sich korrekt über alle vier Gebäudeecken fort.

---

## Fugen
Die eingestellte Mörtelfugenbreite ist bei allen Berechnungen zu berücksichtigen.

---

## Optimierung
Der Verband soll automatisch optimiert werden.

### Ziele
- Möglichst viele ganze Steine verwenden.
- Möglichst wenige Schnittsteine erzeugen.
- Keine Schnittstücke kürzer als die eingestellte Mindestlänge (Standard 9 cm).
- Falls mehrere Lösungen möglich sind, diejenige mit den wenigsten Schnitten wählen.
- Möglichst wiederkehrende Schnittmaße bevorzugen.

---

## Berechnung
Zu berechnen sind ausschließlich:
- Erste Mauerschicht
- Zweite Mauerschicht

Die Berechnung umfasst:
- Alle vier Außenwände
- Sämtliche Gebäudeecken
- Toröffnung
- Türöffnung
- Vollständigen Eckverband

---

## SVG-Ausgabe
Nach der Berechnung sollen zwei SVG-Grafiken direkt auf der Webseite erscheinen.

### SVG 1
Darstellung der ersten Mauerschicht.

### SVG 2
Darstellung der zweiten Mauerschicht.

Die Darstellung erfolgt maßstäblich als Draufsicht.

---

## Darstellung der Steine
Jeder Stein wird als eigenes SVG-Rechteck dargestellt.

Für jeden Stein gilt:
- Schwarze Umrandung
- Hellgraue Füllung bei ganzen Steinen
- Rote Füllung bei geschnittenen Steinen

---

## Nummerierung
Alle Steine werden fortlaufend nummeriert.

Die Nummerierung beginnt bei Stein 1 und läuft über beide Reihen ohne Neustart weiter.

Die Nummer wird mittig im Stein dargestellt.

---

## Schnittsteine
Geschnittene Steine werden:
- Rot dargestellt
- Zusätzlich mit ihrer tatsächlichen Länge in Zentimetern beschriftet

Beispiel:
- Stein 28
- Schnittlänge 21 cm

---

## Ausgabebereich
Unterhalb der Eingabemaske werden angezeigt:
1. SVG der ersten Reihe
2. SVG der zweiten Reihe

Die SVGs werden unmittelbar in die HTML-Seite eingebettet und bei jeder Neuberechnung vollständig aktualisiert.

---

## Nicht erforderlich
Folgende Funktionen sind ausdrücklich nicht erforderlich:
- PDF-Export
- CAD-Export
- Externe Bibliotheken
- Canvas
- Anklickbare Steine
- Datenbank
- Server
- Benutzerverwaltung

---

## Ziel
Die Anwendung soll automatisch einen technisch sinnvollen Mauerwerksplan für die ersten beiden Reihen eines rechteckigen Gebäudes mit Eckverband erzeugen, Tor und Tür berücksichtigen, den Verband optimieren und das Ergebnis als maßstäbliche SVG-Darstellung mit fortlaufend nummerierten Steinen und gekennzeichneten Schnittsteinen direkt im Browser anzeigen.
