# 💧 Pumpen-Einstellungen

Im Tab **„Pumpe“** werden alle Parameter rund um die Poolpumpe konfiguriert.  
Diese Angaben bestimmen, wie der Adapter die Pumpe steuert, überwacht und bewertet.

---

## ⚙️ Grundlegende Felder

| Feld | Beschreibung | Beispiel |
|------|---------------|----------|
| **Steckdose der Pumpe (Objekt-ID)** | Datenpunkt, mit dem die Pumpe ein- und ausgeschaltet wird | `shelly.0.pool.pump.switch` |
| **Maximale Leistungsaufnahme (Watt)** | Elektrische Nennleistung der Pumpe, dient als Referenzwert für `pump.live.current_power_w` | *400* |
| **Maximale Förderleistung (L/h)** | Hydraulische Nennleistung laut Hersteller | *8000* |
| **Frostschutz aktivieren** | Wenn aktiviert, schaltet die Pumpe automatisch bei niedrigen Temperaturen ein | *Ja / Nein* |
| **Frostschutz-Temperatur (°C)** | Temperaturgrenze, bei der der Frostschutz aktiv wird | *3* |

> 💡 **Hinweis:**  
> Die Steckdosen-ID muss ein beschreibbarer Boolean-State (`true/false`) sein.  
> Der Adapter setzt diesen Wert automatisch auf `true` oder `false`, wenn Steuerlogiken wie Solar, Frost oder Control aktiv sind.

---

## 🧠 Automatik- und Steuerlogik

Sobald die Pumpe korrekt konfiguriert ist, kann sie automatisch von anderen Modulen des Adapters gesteuert werden:

| Steuerung | Auslöser |
|------------|-----------|
| **Solarsteuerung** | Wenn Kollektor-Temperatur deutlich über Pool-Temperatur liegt |
| **Frostschutz** | Wenn Außentemperatur unter dem eingestellten Schwellenwert liegt |
| **ControlHelper (Rückspülen / Wartung)** | Wenn manuell oder zeitgesteuert aktiviert |
| **HeatHelper (Wärmepumpe, geplant)** | Wenn Heizungssteuerung aktiv ist |

> Die Vorrangsteuerung erfolgt in dieser Reihenfolge:  
> **ControlHelper → Solar → Frost → Zeitsteuerung**

---

## 📊 Leistungs- und Durchflussberechnung

Die hier definierten Werte werden vom Adapter verwendet, um den realen Durchfluss und die prozentuale Pumpenleistung zu berechnen:

- **Pumpenleistung [%]** = `current_power_w / max_power_w * 100`
- **Reeller Durchfluss [L/h]** = `max_flow_lh * (current_power_w / max_power_w)`
- **Letzter Durchflusswert** (`last_flow_lh`) wird beim Ausschalten gespeichert.

Diese Daten fließen automatisch in die Bereiche  
`pump.live.*` (Live-Werte) und `pump.learning.*` (Lernsystem) ein.

---

## ❄️ Frostschutzfunktion

Wenn der Frostschutz aktiviert ist, arbeitet der Adapter temperaturabhängig:

| Bedingung | Aktion |
|------------|--------|
| Außentemperatur ≤ Frostschutz-Grenze | Pumpe EIN |
| Außentemperatur > Frostschutz-Grenze + 1 °C | Pumpe AUS |

> Während des Frostschutzbetriebs zeigt der State `pump.status_text` den Zusatz **„(Frostschutz aktiv)“** an.

---

## 🧰 Diagnose & Sicherheit

- Wird eine ungültige Steckdosen-ID angegeben, protokolliert der Adapter eine Warnung.  
- Fehlende Werte für Watt oder L/h verhindern keine Funktion, führen aber zu ungenauen Berechnungen.  
- Die Pumpe darf nur über **eine aktive Steuerquelle** geschaltet werden (nicht gleichzeitig über externe Automatisierungen).

---

## 🧾 Beispielkonfiguration

| Feld | Wert |
|------|------|
| Steckdose der Pumpe | `shelly.0.poolpump.Relay0.Switch` |
| Max. Leistung | 400 W |
| Max. Förderleistung | 8000 L/h |
| Frostschutz aktiv | ✅ |
| Frostschutz-Temperatur | 3 °C |

---

**Zuletzt aktualisiert:** 12. Oktober 2025  
**Adapter-Version:** 0.3.0
