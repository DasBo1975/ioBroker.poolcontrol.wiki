📊 statusStates  
Der **statusStates**-Bereich definiert alle States zur allgemeinen Systemüberwachung.  
Er enthält zentrale Informationen über den aktuellen Adapter-, Pumpen- und Saisonstatus  
und dient als Grundlage für Diagnose- und Analysefunktionen.

---

## ⚙️ Aufgabenübersicht

Funktion | Beschreibung
:-- | :--
Systemzustand speichern | Erzeugt States für System-OK, Warnungen und Fehlertexte  
Pumpenaktivität verfolgen | Hält letzte Start-/Stopp-Zeitpunkte und Zähler fest  
Saisonstatus anzeigen | Zeigt an, ob die Poolsaison aktiv ist  
Text- und JSON-Zusammenfassungen | Speichert Statusübersichten in Klartext und strukturierter Form  
Mitternachts-Reset | Setzt tägliche Pumpenzähler automatisch zurück  
Datenbasis für Diagnose | Liefert Statusinformationen für `diagnosticHelper` und `aiHelper`

---

## 🧩 Angelegte States

State | Beschreibung
:-- | :--
`status.summary` | Textuelle Gesamtübersicht (z. B. „Pumpe aktiv – Solar ON – System OK“)  
`status.overview_json` | JSON-Version der Übersicht zur Weiterverarbeitung  
`status.last_summary_update` | Zeitstempel der letzten Aktualisierung  
`status.pump_last_start` | Zeitpunkt des letzten Pumpenstarts  
`status.pump_last_stop` | Zeitpunkt des letzten Pumpenstopps  
`status.pump_today_count` | Anzahl der Pumpenstarts am heutigen Tag  
`status.pump_was_on_today` | Zeigt an, ob die Pumpe heute bereits lief  
`status.system_ok` | Wahr/Falsch-Wert für Gesamtsystemstatus  
`status.system_warning` | Aktives Warnflag (true = Warnung aktiv)  
`status.system_warning_text` | Beschreibung der aktiven Warnung  
`status.season_active` | Zeigt an, ob die Poolsaison aktuell aktiv ist

Alle States werden **persistent** angelegt und beim Adapterstart automatisch geprüft.  
Sie bilden die Kernstruktur des systemweiten Statusbereichs.

---

## 🔍 Arbeitsweise

- Wird beim Start des Adapters initialisiert.  
- Der `statusHelper` aktualisiert die Werte ereignisgesteuert bei jeder Statusänderung.  
- Der tägliche Reset (00:00 Uhr) setzt nur Zähler, nicht Text- oder Systemwerte zurück.  
- Die Text- und JSON-Felder (`summary` / `overview_json`) werden bei jeder Pumpen- oder Solaraktivität neu berechnet.  
- `system_warning` wird automatisch deaktiviert, sobald kein Fehler mehr aktiv ist.

---

## 📊 Nutzung durch andere Module

| Modul | Verwendung |
|:--|:--|
| `statusHelper` | Erstellt und aktualisiert alle Werte  
| `controlHelper` | Liest Saisonstatus und Pumpenaktivität  
| `diagnosticHelper` | Nutzt Systemwarnungen und JSON-Übersicht  
| `aiHelper` | Liest Zusammenfassungen für Sprach- oder Textausgaben  
| `textoutputsHelper` | Baut daraus Benutzeranzeigen und Berichte

---

## ⚠️ Fehlerbehandlung

- Ungültige oder fehlende Werte werden übersprungen.  
- Warnungen erscheinen als `warn`, Routinen als `debug`.  
- States mit inkonsistentem Typ oder fehlendem Schreibrecht werden beim Start automatisch korrigiert.  
- Alle Änderungen werden im Log protokolliert.

---

## 📘 Besonderheiten

- Alle States liegen unter `poolcontrol.0.status.*`.  
- Keine eigene Logik – rein datenorientierte Sammlung.  
- Grundlage für Diagnose-, Statistik- und KI-Module.  
- Vollständig eventbasiert und ohne Timer-Polling.

---

Zuletzt aktualisiert: 12. Oktober 2025  
Adapter-Version: 0.3.0
