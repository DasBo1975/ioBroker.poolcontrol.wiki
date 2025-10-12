# 🌡️ Temperatur- & Solarsteuerung

Im Tab **„Temperatur & Solarsteuerung“** werden die Sensoren definiert,  
die der Adapter zur Steuerung von Solar, Frostschutz und später auch Heizungsfunktionen verwendet.

---

## 🌡️ Temperaturverwaltung

Hier können bis zu **6 Temperatursensoren** eingetragen werden.  
Jeder Sensor kann einzeln aktiviert oder deaktiviert werden.

| Feld | Beschreibung | Beispiel |
|------|---------------|----------|
| **Sensor aktivieren** | Gibt an, ob der Sensor vom Adapter berücksichtigt wird | ✅ |
| **Objekt-ID** | Pfad zum ioBroker-Datenpunkt (z. B. `hm-rpc.0.MEQ123456.1.TEMPERATURE`) | `hm-rpc.0.Pool.Sensor1.TEMPERATURE` |
| **Beschreibung / Name** | Frei wählbare Bezeichnung (z. B. *Pool*, *Kollektor*, *Außenluft*) | *Kollektor* |

> 💡 **Hinweis:**  
> Der Adapter erwartet Temperaturwerte in **°C**.  
> Es werden ausschließlich aktive Sensoren (Checkbox = aktiv) berücksichtigt.  
> Nicht verwendete Sensoren verursachen keine Warnungen.

---

### 🧩 Typische Sensorbelegung

| Sensor | Verwendung |
|---------|-------------|
| Sensor 1 | **Pooltemperatur (Wasseroberfläche)** |
| Sensor 2 | **Kollektor / Solar-Vorlauf** |
| Sensor 3 | **Solar-Rücklauf oder Technikraumtemperatur** |
| Sensor 4 | **Außentemperatur** |
| Sensor 5 | **Reserve (z. B. Wärmepumpe)** |
| Sensor 6 | **Reserve / Testzwecke** |

---

## ☀️ Solarsteuerung

Der Bereich **„Solar“** legt fest, wann der Adapter die **Poolpumpe im Solarbetrieb** automatisch einschaltet,  
um Wärme aus dem Solarkollektor in den Pool zu übertragen.

| Feld | Beschreibung | Beispiel |
|------|---------------|----------|
| **Solarsteuerung aktivieren** | Schaltet die automatische Solarfunktion ein oder aus | ✅ |
| **Einschaltgrenze (ΔT)** | Temperaturdifferenz Kollektor → Pool zum Einschalten der Poolpumpe | *5* |
| **Ausschaltgrenze (ΔT)** | Temperaturdifferenz Kollektor → Pool zum Ausschalten | *2* |
| **Hysterese aktivieren** | Verhindert häufiges Ein- und Ausschalten bei kleinen Temperaturschwankungen | ✅ |

> Beispiel:  
> Wenn der Kollektor **5 °C wärmer** ist als der Pool,  
> startet der Adapter die **Poolpumpe im Solarbetrieb**.  
>  
> Fällt die Differenz wieder unter **2 °C**,  
> wird die Pumpe automatisch ausgeschaltet.

---

## 🧠 Interne Logik

- `pump.mode = "solar"`  
- `pump.status_text = "EIN (Solarbetrieb)"`  
- `control.last_pump_reason = "Solar aktiv"`  

Der Adapter überwacht laufend die Temperaturdifferenz zwischen Kollektor und Pool.  
Sobald die Einschaltgrenze erreicht ist, wird die Pumpe aktiviert.  
Sinkt die Differenz unter die Ausschaltgrenze, schaltet sie sich wieder aus.  
Diese Steuerung wird vollständig durch den **`solarHelper.js`** umgesetzt.

---

## ❄️ Zusammenspiel mit Frostschutz

Wenn der Frostschutz aktiv ist, hat er **Vorrang** gegenüber der Solarsteuerung.  
Das bedeutet:
- Solarbetrieb läuft nur, wenn **kein Frostschutz aktiv** ist.  
- Bei Frostgefahr wird die Pumpe unabhängig von Solarwerten eingeschaltet.  

---

## ⚙️ Erweiterung (ab Version 0.4.x)

In zukünftigen Versionen werden hier zusätzliche Funktionen ergänzt:
- Heizungssteuerung / Wärmepumpe  
- Zieltemperaturregelung  
- Nachlaufsteuerung für Pumpe nach Heizbetrieb  

---

## 📘 Hinweise

- Temperaturwerte werden im Bereich `temperature.*` gespeichert.  
- Alle aktiven Sensoren werden automatisch überwacht.  
- Bei fehlerhaften oder fehlenden Sensorwerten erscheint eine Warnung im Log (`warn`).  

---

**Zuletzt aktualisiert:** 12. Oktober 2025  
**Adapter-Version:** 0.3.0
