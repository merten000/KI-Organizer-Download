# KI-Organizer – Download

Windows-Programm, das mit Hilfe von KI passende Dateinamen für Bilder, Videos und PDF-Dokumente vorschlägt und die Dateien auf Wunsch umbenennt. Kostenlos, deutsche Oberfläche.

> Dieses Repository enthält den Download, Screenshots und rechtliche Hinweise, **keinen Quellcode**.

## Download

Aktuelle Version: **1.0.0** (Windows, 64 Bit)

➡️ [KI-Organizer-1.0.0-Windows-x64.exe herunterladen](https://github.com/merten000/KI-Organizer-Download/releases/latest)

- Dateigröße: ca. 78,5 MB (82.297.705 Bytes)
- SHA-256: `0638b36820b139a80c3b3be5cae774bbb0bda6d84a2166168c52e4f5153e869b`
- Die Installation gilt für den aktuellen Benutzer und braucht keine Administratorrechte.

Prüfsumme unter Windows kontrollieren (PowerShell):

```powershell
Get-FileHash .\KI-Organizer-1.0.0-Windows-x64.exe -Algorithm SHA256
```

## Was macht das Programm?

Du wählst einen Ordner, markierst eine Datei und lässt dir von einem KI-Anbieter einen Namensvorschlag machen. Bei Videos werden dafür Standbilder verwendet, bei Dokumenten und PDFs der ausgelesene Text. Du kannst den Namen ändern und dann übernehmen. Das Original kannst du behalten oder nach erfolgreicher Übernahme entfernen lassen. Das Programm hat Bereiche für Bilder, Videos und Dokumente/PDF.

Unterstützte KI-Anbieter: OpenAI (ChatGPT), Google Gemini, Anthropic Claude und xAI Grok. Du brauchst dafür **deinen eigenen API-Schlüssel** beim jeweiligen Anbieter.

## Datenschutz in Kürze

- Bilder, Videos und Dokumente werden lokal eingelesen. Standbilder aus Videos erzeugt das Programm lokal mit FFmpeg.
- Es gibt **keine automatische KI-Analyse**. Vor jedem Senden fragt das Programm nach. Erst nach deiner Bestätigung („Ja“) geht etwas an den gewählten KI-Anbieter.
- Gesendet wird nur das, was du auswählst: das Bild, Standbilder eines Videos oder ausgelesener Text. **Nie der Dateiname und nie der Ordner.**
- Beim Anbieter können **Kosten für dein Konto** entstehen. Dort gelten auch dessen Datenschutzregeln.
- Deinen API-Schlüssel kannst du nur für die Sitzung übernehmen. „Dauerhaft speichern“ ist optional, fragt vorher nach (Standardantwort „Nein“) und legt den Schlüssel in der **Windows-Anmeldeinformationsverwaltung** ab, nur für dein Windows-Benutzerkonto.
- Das Programm sucht nicht von selbst nach Updates. Erst ein Klick auf „Nach Updates suchen“ fragt die öffentliche Update-Quelle ab. Ein Update wird nur nach deiner Bestätigung geladen und gestartet.
- Wenn du „Original nach erfolgreicher Übernahme entfernen“ wählst, liegt die Quelldatei kurz als `.kio-<Zufall>.tmp` im eigenen Ordner der Datei. Bei einem Fehler wird sie zurückgelegt.

Die Seite „Datenschutz & Rechtliches“ im Programm beschreibt das ausführlicher. Sie ist keine individuelle Rechtsberatung.

## Screenshots

**Bilder:** Ordner laden, Bild markieren und Namen vorschlagen lassen. Ein Doppelklick öffnet das Bild zur Kontrolle im Windows-Bildprogramm.

![Bilder](screenshots/1-bilder.png)

**Name erstellen:** Vor dem Senden bestätigst du, dass das Bild an den gewählten Anbieter geht.

![Name erstellen](screenshots/2-name-erstellen.png)

**Speichern:** Zielordner wählen und festlegen, ob das Original behalten oder entfernt wird.

![Speichern](screenshots/3-speichern.png)

**KI-Anbieter:** Schlüssel nur für die Sitzung übernehmen, Verbindung testen oder dauerhaft speichern.

![KI-Anbieter](screenshots/4-ki-anbieter.png)

**Einstellungen:** Version, FFmpeg-Status und Update-Abfrage.

![Einstellungen](screenshots/5-einstellungen.png)

## Mitgelieferte Komponenten und Lizenzen

Der Installer enthält Python, PyInstaller, Tcl/Tk, OpenSSL, zlib und weitere Bibliotheken sowie **FFmpeg 9.1** (Build n9.1-7-gb19b76de55-20261130, Variante win64-lgpl-shared). Das Programm startet FFmpeg nur als eigenständiges Programm, um Standbilder aus Videos zu erzeugen. Der FFmpeg-Build steht laut seiner Konfiguration unter der GNU LGPL v3 (ohne GPL-Bibliotheken wie x264 und x265).

Lizenztexte, Quellen und Versionsstände liegen im Installationsordner (Unterordner `licenses`) und hier im Repository:

- [THIRD-PARTY-NOTICES.md](licenses/THIRD-PARTY-NOTICES.md)
- [FFmpeg-Quellcode-Hinweis.txt](licenses/FFmpeg-Quellcode-Hinweis.txt)
- [FFmpeg-Bibliotheken.txt](licenses/FFmpeg-Bibliotheken.txt)
- [licenses/](licenses/) (alle Lizenztexte, auch die der 91 FFmpeg-Bibliotheken)

Die Einordnung der Lizenzen ist eine Information, keine Rechtsberatung.

## Drittanbieter-Komponenten und Microsoft Visual C++ Runtime

Der KI-Organizer enthält Drittanbieter-Komponenten, die für den Betrieb des Programms benötigt werden.

Dazu gehört die Datei `VCRUNTIME140.dll` von Microsoft Corporation. Sie ist Bestandteil der Microsoft Visual C++ Runtime und wird zusammen mit dem KI-Organizer ausschließlich als benötigte Laufzeitkomponente ausgeliefert. Für diese Microsoft-Komponente gelten die einschlägigen Microsoft Software License Terms und die Bestimmungen für „Distributable Code“. Vorhandene Urheberrechts-, Marken- und sonstige Schutzvermerke dürfen nicht entfernt oder verändert werden. Die Verwendung von Microsoft-Marken darf nicht den Eindruck erwecken, dass der KI-Organizer von Microsoft stammt, von Microsoft unterstützt oder von Microsoft empfohlen wird.

Der KI-Organizer enthält außerdem `libtommath.dll`. Die ausgelieferte Datei stammt aus der verwendeten offiziellen CPython-3.14-Windows-Installation und wird von Tcl/Tk für Mehrpräzisionsarithmetik verwendet (SHA-256 `2d760fefb452665b6af8c8d9d29f3a8378f10fc0847cdd9938ea0cb5edf1d573`). Die Versionsnummer ist in der Datei nicht hinterlegt. LibTomMath steht im verwendeten Tcl-Quellstand (Tcl 9.0.4) unter der LibTom License (SPDX: Unlicense).

Weitere Angaben zu den verwendeten Drittanbieter-Komponenten und ihren Lizenzen stehen in den mitgelieferten Lizenz- und Drittanbieter-Hinweisen.

## Hinweis

Das Programm wird ohne Gewährleistung bereitgestellt. Die Nutzung der KI-Anbieter erfolgt auf eigene Verantwortung und nach deren Bedingungen.

Mehr Videos findest du auf meinem [YouTube-Kanal](https://www.youtube.com/@merten9201).
