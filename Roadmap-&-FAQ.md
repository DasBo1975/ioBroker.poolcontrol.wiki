# Roadmap & FAQ

Diese Seite beschreibt die geplante Weiterentwicklung des ioBroker.PoolControl-Adapters sowie Antworten auf haeufige Fragen.

## Aktueller Entwicklungsstand

Der Adapter befindet sich aktuell in der stabilen Testphase der Version 0.2.x.  
Die naechste geplante Version ist **0.3.0**.

### Ziele der Version 0.3.0

1. Fertigstellung des GitHub-Wiki (Dokumentation aller States, Helper, Sprachsysteme).  
2. Finalisierung von ControlHelper und SpeechTextHelper (Rueckspuel-Erinnerung, kombinierte Sprachtexte).  
3. Vorbereitung der Version 0.3.0 mit Changelog, io-package.json und finalen Tests.  
4. Kleinere Schoenheitskorrekturen (MigrationHelper, StatusHelper, FrostHelper).

### Langfristige Planung (ab 0.4.x)

- Bluefox-kompatible Widgets (Visualisierung der Pumpen- und Solarsteuerung).  
- Erweiterung des Statistik- und Historienmoduls (Laufzeiten, Rueckspuelungen, Kostenverlaeufe).  
- Einbindung externer Sensoren (ESPHome, Shelly Add-On, Homematic IP).  
- Debug-/Analyseansicht im Admin (optionales Untermodul).

---

## FAQ

### Warum sind einige Datenpunkte nach einem Update leer?

Wenn beim Update ein komplett neuer Objektbaum angelegt wurde, handelt es sich um eine Neuinstallation, nicht um ein normales Update.  
Persistente States behalten ihre Werte nur bei **Updates der bestehenden Instanz**, nicht bei geloeschten Instanzen.

### Was bedeutet "persist"?

Persistente States speichern ihren Wert dauerhaft in der ioBroker-Datenbank.  
Nach Neustart oder Update bleibt der letzte Wert erhalten, solange die Instanz nicht geloescht wird.

### Warum erhalte ich die Meldung "Read-only state written without ack"?

Dieser Hinweis bedeutet, dass ein interner State beschrieben wurde, der eigentlich schreibgeschuetzt ist.  
Der MigrationHelper korrigiert solche Flags automatisch. Fuehre ein Update aus GitHub durch, um die aktuellen Definitionen zu uebernehmen.

### Kann ich den Adapter auf mehreren Instanzen betreiben?

Nein. Der Adapter ist fuer eine Hauptinstanz ausgelegt. Mehrere Instanzen wuerden sich gegenseitig beeinflussen (z. B. doppelte Steuerkommandos).

### Wo finde ich den aktuellen Entwicklungsstand?

- GitHub-Repository: [https://github.com/DasBo1975/ioBroker.poolcontrol](https://github.com/DasBo1975/ioBroker.poolcontrol)  
- Issues und Tester-Feedback: im Bereich *Discussions* oder *Issues*.

---

## Mitwirken

Fehler, Verbesserungsvorschlaege oder neue Ideen sind jederzeit willkommen.  
Bitte eroeffne dazu ein Issue im GitHub-Repository oder schreibe direkt im Forum im Tester-Bereich.

---

Zurueck zur Uebersicht: [[Home]]
