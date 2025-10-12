📊 statusHelper  
Der **statusHelper** erstellt fortlaufend Systemzusammenfassungen und überwacht den Gesamtzustand des PoolControl-Adapters.  
Er aggregiert wichtige Statusinformationen aus den Bereichen Pumpe, Temperatur, Umwälzung, Solarsteuerung und Systemdiagnose.

---

⚙️ Aufgabenübersicht  
Funktion Beschreibung  
Pumpenstatus überwachen Protokolliert Start- und Stop-Zeitpunkte der Pumpe  
Tageszähler führen Zählt tägliche Pumpenstarts (`status.pump_today_count`) und setzt sie um Mitternacht zurück  
Systemzustand berechnen Ermittelt „System OK“ bzw. „Warnung aktiv“  
Statuszusammenfassungen erzeugen Schreibt `status.summary` (Text) und `status.overview_json` (JSON)  
Letzte Aktualisierungszeit speichern Schreibt `status.last_summary_update`  
Saisonstatus prüfen Liest und aktualisiert `status.season_active`  
Logmeldungen erstellen Schreibt alle Routine-Aktualisierungen als `debug`, Warnungen als `warn`

---

🔍 Arbeitsweise  
Der Helper wird beim Adapterstart initialisiert und überwacht laufend zentrale States:

- `pump.status`  
- `pump.mode`  
- `pump.pump_switch`  
- `temperature.surface.current`  
- `temperature.collector.current`  
- `temperature.outside.current`  
- `runtime.today`  
- `circulation.daily_total`  
- `circulation.daily_required`

Bei jeder Änderung eines dieser States wird eine interne Aktualisierung ausgelöst.  
Dabei werden Text- und JSON-Zusammenfassungen erzeugt und die aktuellen Werte in den  
Status-Ordner (`status.*`) geschrieben.

---

🕓 Tages- und Mitternachts-Reset  
Der Helper führt automatisch einen Reset um **00:00 Uhr** aus:  
- `status.pump_today_count` → 0  
- `status.pump_was_on_today` → false  
- `status.summary` und `status.overview_json` → bleiben erhalten (laufende Anzeige)  
Der Reset wird über einen einmalig geplanten Timer umgesetzt, der täglich neu gesetzt wird.

---

📄 Generierte States  
State | Beschreibung  
:-- | :--  
`status.summary` | Textuelle Übersicht des Systemzustands  
`status.overview_json` | JSON-Version der Übersicht (zur Weiterverarbeitung in Visualisierungen)  
`status.last_summary_update` | Zeitstempel der letzten Aktualisierung  
`status.pump_last_start` | Zeitpunkt des letzten Pumpenstarts  
`status.pump_last_stop` | Zeitpunkt des letzten Pumpenstopps  
`status.pump_today_count` | Anzahl der Pumpenstarts heute  
`status.pump_was_on_today` | Pumpe war heute aktiv (boolean)  
`status.system_ok` | Gesamtzustand des Systems  
`status.system_warning` | Warnflag (z. B. Sensorfehler, Übertemperatur)  
`status.system_warning_text` | Textbeschreibung zur aktiven Warnung  
`status.season_active` | Saisonstatus (aktiv/inaktiv)

---

💬 Beispielhafte Text- und JSON-Ausgabe  
Beispiel für `status.summary`:

> **„Pumpe aktiv – Solarheizung ON – Pooltemperatur 26,4 °C – System OK“**

Beispiel für `status.overview_json`:

```json
{
  "pump": "EIN (Automatik)",
  "temperature_surface": 26.4,
  "solar_active": true,
  "system_ok": true,
  "season_active": true
}

⚠️ Fehlerbehandlung

 - Ungültige oder fehlende States werden übersprungen, Warnung im Log (warn).
 - Routine-Aktualisierungen erscheinen im debug-Level.
 - Fehlerhafte Berechnungen führen nicht zum Abbruch, sondern zur Protokollierung.

📘 Besonderheiten

 - Arbeitet vollständig eventbasiert, ohne Schleifen oder Polling.
 - Sämtliche Berechnungen und Ausgaben erfolgen asynchron.
 - Alle Datenpunkte sind persistiert und werden beim Neustart korrekt wiederhergestellt.

Grundlage für spätere Module wie diagnosticHelper oder aiHelper.