# tum-moodle-archive

[English](README.md) · [简体中文](README.zh-CN.md) · Deutsch

Eine Chrome/Edge-Erweiterung (Manifest V3), die die eigenen TUM-Moodle-Kurse scannt und die Dateien in lokale Ordner speichert, sortiert nach Semester, Kurs und Kategorie.

Ich habe sie gebaut, weil es mühsam ist, sich durch jeden Kurs zu klicken und Vorlesungsfolien, Übungen und Lösungen einzeln herunterzuladen, und weil ich eine saubere lokale Kopie meiner Lernmaterialien wollte, die so aufgebaut ist wie Moodle.

## Wie es funktioniert

Die Erweiterung läuft in der bereits angemeldeten Browser-Sitzung. Sie liest die Kursliste und die Dateilisten genauso wie die Moodle-Weboberfläche und lädt die Dateien dann über den normalen Download-Mechanismus des Browsers herunter.

- **Nutzt die bestehende Sitzung.** Sie fragt nie nach dem Passwort und rührt die Zwei-Faktor-Authentifizierung nie an. Ist man bei Moodle angemeldet, funktioniert sie; ist man es nicht, dann nicht.
- **Nichts wird hochgeladen.** Alle Dateien landen direkt im lokalen Ordner `Downloads`. Es gibt keinen Server, keinen Account und keine Telemetrie.
- **Inkrementell.** Sie merkt sich, was schon heruntergeladen wurde, sodass ein erneuter Lauf nur neue Dateien holt.
- **Filter nach Kategorie.** Kategorien wie Lectures, Exercises, Solutions, Exams, Formula Sheets, Scripts und Others lassen sich einbeziehen oder überspringen.
- **Zweisprachige Oberfläche.** Chinesisch und Englisch.
- **Sortierung mit Blick auf Deutsch.** Die Dateiklassifizierung erkennt deutsche Bezeichnungen für Kursmaterial (Klausur, Übung, Lösung, Formelsammlung, Skript), sodass die Dateien in der richtigen Kategorie landen.

## Ausgabestruktur

Die Dateien werden so abgelegt, dass die lokale Kopie der Kursstruktur entspricht:

```
Downloads/TUM_Archive/<Semester>/<Course>/<Category>/<file>
```

## Installation

Das ist eine entpackte Erweiterung (nicht im Chrome Web Store).

1. Dieses Repository klonen oder herunterladen.
2. `chrome://extensions` (bzw. `edge://extensions`) öffnen.
3. **Developer mode** aktivieren.
4. Auf **Load unpacked** klicken und den Projektordner auswählen.
5. Bei TUM Moodle anmelden, die Erweiterung öffnen und einen Scan starten.

## Einschränkungen

- Sie sieht nur, worauf der eigene Account ohnehin Zugriff hat; sie verschafft keine zusätzlichen Berechtigungen.
- Das Markup von Moodle ändert sich mit der Zeit. Wenn sich das Layout einer Kursseite ändert, muss das Scannen eventuell angepasst werden.
- Sie ist für die Moodle-Instanz der TUM und deren Kurslayout gedacht, nicht für Moodle allgemein.

## Haftungsausschluss

Das ist ein persönliches, inoffizielles Werkzeug zum Archivieren der **eigenen** Kursmaterialien. Es steht in keiner Verbindung zur Technischen Universität München, wird nicht von ihr unterstützt und ist nicht mit ihr verbunden. Das Urheberrecht an den heruntergeladenen Materialien und die Nutzungsbedingungen der eigenen Hochschule sind zu beachten.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
