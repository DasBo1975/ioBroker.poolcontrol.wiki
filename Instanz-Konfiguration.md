# ⚙️ Instanz-Konfiguration

Die Instanz-Konfiguration ist das zentrale Einstellungsmenü des **PoolControl**-Adapters.  
Hier werden alle grundlegenden Parameter für den Betrieb definiert – von der Poolgröße bis hin zu den angeschlossenen Sensoren und Schaltaktoren.

---

## 🧩 Allgemeine Einstellungen

Im Tab **„Allgemein“** werden die globalen Werte definiert, die für sämtliche Berechnungen im Adapter notwendig sind:

| Feld | Beschreibung | Beispiel |
|------|---------------|----------|
| **Poolname** | Name des Pools (wird in Logs und Ausgaben verwendet) | *Gartenpool* |
| **Poolgröße (Liter)** | Gesamtvolumen des Pools – wichtig für Umwälzberechnung | *22000* |
| **Min. tägliche Umwälzung (x-fach)** | Wie oft pro Tag das Poolvolumen umgewälzt werden soll | *1,0* |
| **Max. Pumpenleistung (Watt)** | Nennleistung laut Pumpenhersteller | *400* |
| **Max. Pumpenleistung (L/h)** | Maximale Förderleistung laut Hersteller | *8000* |
| **Objekt-ID Strommessung** | Datenpunkt, aus dem die reale Leistungsaufnahme gelesen wird | `shelly.0.Poolpumpe.Power` |

> **Hinweis:** Die Werte für Leistung und Durchfluss sind Basis für alle Berechnungen unter `pump.live.*` und `pump.learning.*`.  
> Ohne diese Angaben kann die Pumpe keine reellen Betriebswerte ermitteln.

---

## 💧 Pumpen-Tab

Im Tab **„Pumpe“** werden die Parameter für das Pumpenverhalten festgelegt:

| Feld | Beschreibung |
|------|---------------|
| **Steckdose der Pumpe (Objekt-ID)** | Schaltobjekt, mit dem die Poolpumpe gesteuert wird |
| **Frostschutz aktivieren** | Wenn aktiviert, schaltet die Pumpe automatisch bei niedrigen Temperaturen ein |
| **Frostschutz-Temperatur (°C)** | Grenzwert, bei dem der Frostschutz aktiv wird |
| **Maximale Leistung (W)** | Wiederholung des Nennwertes zur Absicherung (Backup) |
| **Förderleistung (L/h)** | Wiederholung des Nennwertes – Basis für automatische Umwälzsteuerung |

---

## 🌡️ Temperatur-Tab

Hier werden bis zu **6 Temperatursensoren** konfiguriert:

| Feld | Beschreibung |
|------|---------------|
| **Aktivieren** | Ob der jeweilige Sensor genutzt werden soll |
| **Objekt-ID** | Pfad zum Temperatursensor (z. B. `hm-rpc.0.MEQ123456.1.TEMPERATURE`) |
| **Beschreibung** | Freitext (z. B. *Kollektor*, *Pool*, *Solar-Vorlauf*) |

> Die Temperaturwerte sind Grundlage für die **Solarsteuerung**, den **Frostschutz**  
> und für die spätere **Heizungslogik (Wärmepumpe)**.

---

## ☀️ Solar-Tab

Hier werden die Parameter für die Solarsteuerung festgelegt:

| Feld | Beschreibung |
|------|---------------|
| **Solarsteuerung aktivieren** | Schaltet die Regelung der Solarpumpe ein oder aus |
| **Einschaltgrenze (ΔT)** | Temperaturdifferenz Kollektor → Pool zum Einschalten |
| **Ausschaltgrenze (ΔT)** | Temperaturdifferenz Kollektor → Pool zum Ausschalten |
| **Hysterese aktivieren** | Verhindert häufiges Schalten bei kleinen Temperaturschwankungen |

---

## 📊 Weitere Tabs (in Vorbereitung)

Folgende Tabs sind bereits vorgesehen, werden aber mit zukünftigen Versionen aktiviert:

- **Heizungssteuerung (Wärmepumpe)** – geplant ab Version 0.4.x  
- **Weitere Sensoren (Druck, pH, Redox, Leitfähigkeit)** – geplant ab Version 0.4.x  
- **Statistik & Diagnose** – geplant ab Version 0.4.x  

---

## 📘 Hinweise

- Änderungen an der Instanz-Konfiguration werden erst nach **Speichern** und **Adapter-Neustart** aktiv.  
- Ungültige oder fehlende Objekt-IDs führen zu Warnungen im Log, verhindern aber nicht den Start des Adapters.  
- Alle Einstellungen werden im State-Bereich `system.adapter.poolcontrol.X.config` gespeichert und beim Start automatisch eingelesen.

---

**Zuletzt aktualisiert:** 12. Oktober 2025  
**Adapter-Version:** 0.3.0  
