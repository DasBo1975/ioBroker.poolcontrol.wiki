⏱️ runtimeStates  
Der **runtimeStates**-Bereich definiert alle States für Pumpenlaufzeiten, Tageszähler und Umwälzungsdaten.  
Er bildet die Grundlage für den `runtimeHelper` und dient gleichzeitig der Visualisierung und statistischen Auswertung  
der täglichen und saisonalen Pumpenaktivität.

---

## ⚙️ Aufgabenübersicht

Funktion | Beschreibung
:-- | :--
Laufzeiten erfassen | Erfasst Start-, Stopp- und Summenlaufzeiten der Pumpe  
Tages- und Gesamtlaufzeit | Speichert Werte formatiert als Stunden-/Minutentext  
Saisonstatistik | Zählt kumulierte Laufzeiten über die gesamte Saison  
Pumpenstarts zählen | Erfasst, wie oft die Pumpe pro Tag gestartet wurde  
Umwälzwerte berechnen | Liefert Liter- und Soll-Vergleiche für die Tagesumwälzung  
Reset um Mitternacht | Setzt Tageswerte und Zähler automatisch zurück  

---

## 🧩 Angelegte States

State | Beschreibung
:-- | :--
`runtime.total` | Gesamtlaufzeit der Pumpe (formatiert, z. B. „142 h 21 m 17 s“)  
`runtime.today` | Laufzeit der Pumpe am aktuellen Tag  
`runtime.start_count_today` | Anzahl der Pumpenstarts heute  
`runtime.current_session` | Laufzeit seit dem letzten Einschalten  
`runtime.season_total` | Gesamtlaufzeit der laufenden Saison  
`circulation.daily_total` | Tatsächlich umgewälzte Wassermenge (Liter)  
`circulation.daily_required` | Soll-Umwälzmenge laut Konfiguration  
`circulation.daily_remaining` | Verbleibende Menge bis zum Sollwert  

Alle States werden **persistent** gespeichert, damit sie nach einem Neustart erhalten bleiben.  
Die Berechnungen erfolgen durch den `runtimeHelper`.

---

## 🔍 Arbeitsweise

- Die States werden beim Adapterstart angelegt und bei jedem Pumpenstart/-stopp aktualisiert.  
- Die Werte werden aus `pump.pump_switch` und `pump.live.flow_current_lh` berechnet.  
- Um Mitternacht erfolgt automatisch ein Tages-Reset:  
  - `runtime.today` → 0 h 0 m 0 s  
  - `runtime.start_count_today` → 0  
  - `runtime.current_session` → 0 h 0 m 0 s  
- Die Soll-/Ist-Vergleiche (daily_total ↔ daily_required) dienen der Umwälzlogik im `controlHelper`.

---

## 📊 Nutzung durch andere Module

| Modul | Verwendung |
|:--|:--|
| `runtimeHelper` | Laufzeitberechnung, Reset, Tageszähler |
| `controlHelper` | Nachpump- und Umwälzprüfungen |
| `statusHelper` | Anzeige von Laufzeit und Aktivität |
| `statisticsHelper` *(geplant)* | Saison- und Durchschnittsauswertung |

---

## ⚠️ Fehlerbehandlung

- Ungültige Werte (z. B. fehlender Durchfluss) werden übersprungen.  
- Alle Berechnungen laufen mit `ack:true`, um Schleifen zu vermeiden.  
- Fehler werden im Log mit `warn` protokolliert, Routinemeldungen im `debug`-Level.  
- States werden bei jedem Start auf Konsistenz geprüft und ggf. ergänzt.

---

## 📘 Besonderheiten

- Alle States liegen unter `poolcontrol.0.runtime.*` bzw. `poolcontrol.0.circulation.*`.  
- Rein datenorientiert, keine Steuerlogik.  
- Grundlage für spätere Statistik- und Analysefunktionen.  
- Kompatibel mit allen bisherigen Adapterversionen (ab v0.2.0).

---

Zuletzt aktualisiert: 12. Oktober 2025  
Adapter-Version: 0.3.0
