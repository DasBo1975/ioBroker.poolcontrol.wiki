# 🌡️ temperatureHelper

Der **temperatureHelper** ist für alle Temperaturmessungen im PoolControl-Adapter verantwortlich.  
Er überwacht die konfigurierten Sensoren, berechnet Temperaturdifferenzen,  
führt Min/Max-Aufzeichnungen und berechnet stündliche Temperaturänderungen.

---

## ⚙️ Aufgabenübersicht

| Funktion | Beschreibung |
|-----------|---------------|
| Sensoren überwachen | Abonniert alle aktiven, in der Instanz konfigurierten Temperatursensoren |
| Aktuelle Werte schreiben | Aktualisiert laufend `temperature.<sensor>.current` |
| Differenzen berechnen | `temperature.delta.collector_outside`, `surface_ground`, `flow_return` |
| Tages-Min/Max je Sensor | `temperature.<sensor>.min_today` / `max_today` |
| Änderung pro Stunde | `temperature.<sensor>.delta_per_hour` |
| Reset um Mitternacht | Setzt Tages-Min/Max-Werte automatisch zurück |

---

## 🧩 Aktivierte Sensoren

Beim Start prüft der Helper, welche Sensoren im Admin-Tab *Temperatur & Solarsteuerung* aktiviert sind.

Mögliche Sensoren:

| Schlüssel | Bedeutung |
|------------|------------|
| `collector` | Temperatur am Solarkollektor |
| `outside` | Außentemperatur |
| `surface` | Pooloberfläche |
| `ground` | Bodentemperatur / Technikraum |
| `flow` | Solar-Vorlauf |
| `return` | Solar-Rücklauf |

Nur Sensoren, deren Checkbox „aktiv“ gesetzt ist und eine gültige Objekt-ID besitzen, werden überwacht.

---

## 🔍 Berechnete Werte

### Aktuelle Temperaturen
Für jeden aktiven Sensor wird der aktuelle Messwert als  
`temperature.<sensor>.current` gespeichert.

Beispiel:

temperature.collector.current = 42.5 °C
temperature.surface.current = 26.7 °C


### Temperatur-Differenzen
Der Helper berechnet automatisch drei Deltas:

| State | Berechnung | Bedeutung |
|--------|-------------|-----------|
| `temperature.delta.collector_outside` | `collector - outside` | Temperaturdifferenz zwischen Solarkollektor und Umgebung |
| `temperature.delta.surface_ground` | `surface - ground` | Temperaturunterschied Wasseroberfläche ↔ Boden |
| `temperature.delta.flow_return` | `flow - return` | Differenz Solar-Vorlauf ↔ Rücklauf |

### Tages-Min/Max
Für jeden Sensor werden die Tages-Minimal- und Maximalwerte erfasst:

temperature.surface.min_today
temperature.surface.max_today


Die Werte werden täglich um **Mitternacht automatisch zurückgesetzt**  
(`_scheduleDailyReset`), bleiben aber während des Tages persistent.

### Temperaturänderung pro Stunde
Aus einem Verlauf der letzten zwei Stunden wird regelmäßig die Änderung pro Stunde berechnet:

temperature.surface.delta_per_hour = +0.8


Dieser Wert zeigt, wie stark sich die Temperatur innerhalb einer Stunde verändert hat  
(z. B. Solarwirkung, Abkühlung in der Nacht usw.).

---

## 🕓 Ablauf bei Messwertänderung

1. Der Adapter erhält ein neues Temperatur-State-Event von einem Sensor (`handleStateChange`).  
2. Der aktuelle Wert wird gespeichert und in `temperature.<sensor>.current` geschrieben.  
3. Alle Deltas werden neu berechnet.  
4. Min/Max-Werte werden geprüft und ggf. aktualisiert.  
5. Der Verlauf (`history`) wird fortgeschrieben, um `delta_per_hour` zu ermitteln.

Alles geschieht **ereignisgesteuert**, es gibt keine zyklischen Timer.

---

## 🔁 Restore & Reset

- Beim Adapterstart werden vorhandene `min_today` / `max_today`-Werte aus dem Object-Store wiederhergestellt.  
- Um Mitternacht wird automatisch ein Tages-Reset durchgeführt.  
- Nach dem Reset werden Min/Max auf `null` gesetzt, damit neue Werte am Folgetag neu aufgebaut werden.

---

## ⚠️ Fehlerbehandlung

- Ungültige oder nicht numerische Sensorwerte werden ignoriert.  
- Für jede Schreib- oder Leseoperation gibt es sauberes Fehler-Logging (`warn`).  
- Nicht konfigurierte Sensoren werden im Debug-Log als *„keine Sensoren konfiguriert“* ausgegeben.

---

## 🧾 Beispielhafter Objektbaum

<pre>
temperature
├── collector
│   ├── current = 41.7
│   ├── min_today = 38.1
│   ├── max_today = 42.3
│   └── delta_per_hour = +0.6
├── surface
│   ├── current = 26.4
│   ├── min_today = 24.8
│   ├── max_today = 27.2
│   └── delta_per_hour = +0.3
└── delta
    ├── collector_outside = 17.2
    ├── surface_ground = 4.1
    └── flow_return = 6.5
</pre>


---

**Zuletzt aktualisiert:** 12. Oktober 2025  
**Adapter-Version:** 0.3.0
