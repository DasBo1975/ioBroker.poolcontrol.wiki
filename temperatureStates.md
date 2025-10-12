🌡️ temperatureStates  
Der **temperatureStates**-Bereich definiert alle Datenpunkte für Temperaturmessungen im PoolControl-Adapter.  
Hier werden die Sensoren angelegt, deren Messwerte in Echtzeit überwacht und für Berechnungen (z. B. Solar-Differenzen) genutzt werden.  
Die Werte bilden die Grundlage für Module wie `temperatureHelper`, `solarHelper`, `frostHelper` und `controlHelper`.

---

## ⚙️ Aufgabenübersicht

Funktion | Beschreibung
:-- | :--
Sensorverwaltung | Legt alle in der Instanz aktivierten Temperatursensoren an  
Delta-Berechnungen | Erstellt Differenzwerte (z. B. Kollektor – Außen)  
Min/Max-Werte | Tagesbezogene Extremwerte je Sensor  
Stündliche Änderung | Berechnet die Temperaturänderung pro Stunde  
Reset um Mitternacht | Setzt Min/Max-Werte automatisch zurück  
Mehrfachverwendung | Liefert Werte an Solar-, Frost- und Statistik-Logik

---

## 🧩 Angelegte Sensoren

Standardmäßig unterstützt der Adapter bis zu **6 Sensoren**, deren Aktivierung und Objekt-IDs in der Admin-Konfiguration festgelegt werden können:

Schlüssel | Bedeutung
:-- | :--
`collector` | Temperatur am Solarkollektor  
`outside` | Außentemperatur  
`surface` | Pooloberfläche  
`ground` | Bodentemperatur / Technikraum  
`flow` | Solar-Vorlauf  
`return` | Solar-Rücklauf

Nur Sensoren mit aktivierter Checkbox und gültiger Objekt-ID werden überwacht.  
Für jeden aktiven Sensor werden automatisch Min-/Max- und Änderungswerte angelegt.

---

## 🔍 Delta-Berechnungen

Die Datei erstellt drei feste Differenzwerte unter `temperature.delta.*`:

State | Berechnung | Bedeutung
:-- | :-- | :--
`temperature.delta.collector_outside` | collector − outside | Temperaturdifferenz zwischen Solarkollektor und Umgebung  
`temperature.delta.surface_ground` | surface − ground | Temperaturunterschied Pooloberfläche ↔ Boden  
`temperature.delta.flow_return` | flow − return | Differenz Solar-Vorlauf ↔ Rücklauf

Diese Werte dienen u. a. der Solarsteuerung, Frostüberwachung und Effizienzanalyse.

---

## 🕓 Reset & Persistenz

- **Tages-Reset:** Min/Max-Werte werden um Mitternacht automatisch zurückgesetzt.  
- **Persistenz:** Alle aktiven Sensoren bleiben über Neustarts erhalten.  
- **Restore:** Nach Neustart werden die letzten Werte wiederhergestellt.

---

## 📘 Besonderheiten

- Strukturiert nach Sensorgruppen (`collector`, `surface`, `outside`, …).  
- Alle Datenpunkte liegen unter `poolcontrol.0.temperature.*`.  
- Wird automatisch durch den Adapter beim Start angelegt.  
- Grundlage für Temperatur-, Solar- und Frostberechnungen.

---

Zuletzt aktualisiert: 12. Oktober 2025  
Adapter-Version: 0.3.0
