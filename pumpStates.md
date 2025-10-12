💧 pumpStates (1–3)  
Die drei Dateien **pumpStates.js**, **pumpStates2.js** und **pumpStates3.js** bilden gemeinsam das komplette Datenmodell  
für die Pumpenverwaltung des PoolControl-Adapters.  
Sie legen sämtliche States für Steuerung, Live-Daten und Lernwerte an und bilden damit die technische Basis  
für alle Pumpen- und Umwälzfunktionen.

---

## 🧩 pumpStates.js – Grund- und Steuerdaten
Definiert alle Haupt-States der Pumpe: Steuerung, Leistung, Fehlererkennung und Modusverwaltung.

State | Beschreibung
:-- | :--
`pump.pump_max_watt` | Maximale elektrische Leistung der Pumpe (W)
`pump.pump_power_lph` | Nenn-Durchfluss der Pumpe (l/h)
`pump.frost_protection_active` | Frostschutzfunktion aktiv (boolean)
`pump.frost_protection_temp` | Einschalttemperatur des Frostschutzes (°C)
`pump.pump_switch` | Hauptschalter der Pumpe (EIN/AUS)
`pump.mode` | Betriebsmodus (`auto`, `manual`, `off`, `time`)
`pump.manual_safety_enabled` | Sicherheitsfunktionen im manuellen Modus aktiv
`pump.status` | Textstatus der Pumpe („AUS“, „EIN (Automatik)“ usw.)
`pump.active_helper` | Zeigt an, welcher Helper aktuell Vorrangsteuerung hat (z. B. Control, Solar, Frost)
`pump.error` | Fehlerstatus der Pumpe (true/false)
`pump.current_power` | Aktuelle Leistungsaufnahme (W)
`pump.reason` | Interner Grund für den aktuellen Status (z. B. „Rückspülen“, „Frostschutz“)

Alle States werden beim Adapterstart automatisch angelegt.  
Die meisten Werte sind **persistiert**, um ihre letzte Einstellung beizubehalten.

---

## ⚡ pumpStates2.js – Livewerte & Durchfluss
Ergänzt die Basis-States um Echtzeit-Messwerte und Berechnungen.

State | Beschreibung
:-- | :--
`pump.live.current_power_w` | Aktuelle elektrische Leistung (W)
`pump.live.flow_current_lh` | Reell berechneter Durchfluss basierend auf Leistung (L/h)
`pump.live.flow_percent` | Aktuelle Pumpenauslastung (% der Maximalleistung)
`pump.live.last_flow_lh` | Letzter bekannter Durchflusswert vor Pumpenstopp

Diese Werte werden laufend vom **pumpHelper2** berechnet und in Echtzeit aktualisiert.  
Alle Werte sind **persistent**, sodass Livewerte nach einem Neustart verfügbar bleiben.

---

## 📊 pumpStates3.js – Lern- und Analysewerte
Definiert den Bereich `pump.learning.*` zur Speicherung von Langzeit- und Vergleichsdaten.

State | Beschreibung
:-- | :--
`pump.learning.learned_avg_power_w` | Erlernter Durchschnitt der Leistungsaufnahme (W)
`pump.learning.learned_avg_flow_lh` | Erlernter Durchschnitt des Durchflusses (L/h)
`pump.learning.normal_range_power_low/high` | Untere/obere Grenze des Leistungs-Normalbereichs
`pump.learning.normal_range_flow_low/high` | Untere/obere Grenze des Durchfluss-Normalbereichs
`pump.learning.deviation_power_percent` | Abweichung der aktuellen Leistung vom Durchschnitt (%)
`pump.learning.deviation_flow_percent` | Abweichung des aktuellen Durchflusses vom Durchschnitt (%)
`pump.learning.status_text` | Textbewertung des aktuellen Pumpenverhaltens
`pump.learning.learning_cycles_total` | Anzahl der bisherigen Lernzyklen

Diese Werte werden vom **pumpHelper3** verwaltet,  
der aus realen Laufzyklen Mittelwerte bildet und Abweichungen bewertet  
(z. B. „Pumpe läuft im Normalbereich“ oder „Filterdruck erhöht“).

---

## 🔍 Besonderheiten
- Alle Pumpen-States sind **klar getrennt nach Funktionsebene**:  
  1️⃣ Steuerung & Status  2️⃣ Livewerte  3️⃣ Analyse & Lernen  
- Sämtliche Objekte werden nur bei Bedarf angelegt (`setObjectNotExistsAsync`).  
- Schreibrechte und Persist-Flags werden automatisch gesetzt.  
- Alle Datenpunkte liegen unter `poolcontrol.0.pump.*`.

---

Zuletzt aktualisiert: 12. Oktober 2025  
Adapter-Version: 0.3.0
