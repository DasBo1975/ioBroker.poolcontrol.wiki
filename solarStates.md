☀️ solarStates  
Der **solarStates**-Bereich definiert alle States für die Solarsteuerung und deren Überwachung.  
Er bildet die Grundlage für die Arbeit des `solarHelper` und steuert die Solarlogik basierend auf Temperaturdifferenzen,  
Hysterese-Einstellungen und Sicherheitsfunktionen (z. B. Kollektorwarnung).

---

## ⚙️ Aufgabenübersicht

Funktion | Beschreibung
:-- | :--
Solarsteuerung aktivieren | `solar.solar_control_active` schaltet die Solarlogik ein oder aus  
Hysterese-Verzögerung | `solar.hysteresis_active` legt fest, ob Ein/Aus mit Temperaturpuffer erfolgen soll  
Temperaturgrenzen | Einschalt- und Ausschaltgrenzen definieren, wann die Solarheizung aktiv wird  
Warnfunktion | Überwacht den Kollektor auf Übertemperatur  
Betriebsstatus | Zeigt an, ob die Solarsteuerung aktuell läuft (`solar.active`)  
Statusmeldungen | Bereitet Zustände für Logik und Sprachausgabe auf

---

## 🌡️ Angelegte States

State | Beschreibung
:-- | :--
`solar.solar_control_active` | Hauptschalter der Solarsteuerung (true = aktiv)  
`solar.hysteresis_active` | Aktiviert Hysterese zur Vermeidung häufiger Schaltungen  
`solar.temp_on` | Einschaltgrenze (Temperaturdifferenz in °C)  
`solar.temp_off` | Ausschaltgrenze (Temperaturdifferenz in °C)  
`solar.active` | Zeigt an, ob die Solarsteuerung momentan aktiv ist  
`solar.warn_active` | Aktiviert die Warnfunktion bei Übertemperatur  
`solar.warn_temp` | Schwellwert für Warnmeldung (°C)  
`solar.warn_speech` | Sprachwarnung aktiv (true = Sprachausgabe bei Übertemperatur)  
`solar.collector_warning` | Statusmeldung, wenn Kollektortemperatur zu hoch  
`solar.last_state_change` | Zeitstempel der letzten Statusänderung

---

## 🔍 Arbeitsweise

- Die States werden beim Adapterstart angelegt und mit Standardwerten initialisiert.  
- Änderungen an `solar.solar_control_active` oder `solar.hysteresis_active` wirken sich direkt auf die Solarlogik aus.  
- `solar.active` wird vom `solarHelper` automatisch gesetzt oder zurückgesetzt.  
- Die Warnschwelle (`solar.warn_temp`) schützt den Kollektor vor Überhitzung.  
- Alle Werte sind **persistent**, sodass die Einstellungen auch nach Neustarts erhalten bleiben.

---

## 🧭 Nutzung durch andere Module

| Modul | Verwendung |
|:--|:--|
| `solarHelper` | Hauptsteuerung, Ein/Aus abhängig von Deltas und Grenzwerten |
| `temperatureHelper` | Liefert Vergleichswerte für Collector/Pool |
| `speechHelper` | Sprachmeldungen bei Solaraktivität und Warnungen |
| `statusHelper` | Anzeige des aktuellen Solarstatus im Systemüberblick |

---

## ⚠️ Fehlerbehandlung

- Ungültige Werte oder unvollständige Konfiguration werden ignoriert.  
- Warnungen bei Übertemperatur werden im Log (`warn`) ausgegeben.  
- Fehlende States werden bei jedem Start automatisch ergänzt.

---

## 📘 Besonderheiten

- Alle Solar-States liegen unter `poolcontrol.0.solar.*`.  
- Grundlage für automatische Heizungslogik über Solarkollektor.  
- Eng verbunden mit Temperatur- und Pumpensteuerung.  
- Alle Werte werden von `solarHelper` aktualisiert oder genutzt.

---

Zuletzt aktualisiert: 12. Oktober 2025  
Adapter-Version: 0.3.0
