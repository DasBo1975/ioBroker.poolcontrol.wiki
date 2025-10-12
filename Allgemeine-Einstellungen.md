# ⚙️ Allgemeine Einstellungen

Der Tab **„Allgemein“** enthält die zentralen Basisparameter des PoolControl-Adapters.  
Alle Berechnungen – ob Umwälzung, Durchfluss, Frostschutz oder Solarsteuerung – hängen direkt von diesen Angaben ab.

---

## 🧩 Einstellungsübersicht

| Feld | Beschreibung | Beispiel |
|------|---------------|----------|
| **Poolname** | Frei wählbarer Name des Pools, erscheint in Logs und Textmeldungen | *Gartenpool* |
| **Poolgröße (Liter)** | Gesamtes Wasservolumen des Beckens, dient zur Berechnung der täglichen Umwälzmenge | *22000* |
| **Minimale tägliche Umwälzung (x-fach)** | Gibt an, wie oft das Poolvolumen pro Tag umgewälzt werden soll | *1,0* |
| **Maximale Pumpenleistung (Watt)** | Elektrische Nennleistung laut Hersteller; Basis für Prozent- und Durchflussberechnung | *400* |
| **Maximale Förderleistung (L/h)** | Mechanische Nennleistung (Liter pro Stunde) laut Herstellerangabe | *8000* |
| **Objekt-ID der Strommessung** | Datenpunkt, aus dem die aktuelle Leistungsaufnahme gelesen wird | `shelly.0.Poolpumpe.Power` |

> 💡 **Tipp:**  
> Diese Werte bilden die Grundlage für alle automatischen Berechnungen im Bereich  
> `pump.live.*` (reeller Durchfluss) und `pump.learning.*` (Lernsystem).  
> Wenn einer dieser Werte fehlt oder falsch ist, kann der Adapter keine korrekten Betriebswerte berechnen.

---

## 📊 Funktionsweise

Beim Start des Adapters werden die hier definierten Parameter automatisch eingelesen und in interne Variablen übernommen.  
Anschließend nutzt der Adapter diese Angaben für:

- Berechnung des **aktuellen Durchflusses** in L/h  
- Bestimmung des **Pumpenauslastungsprozents**  
- Ermittlung der **täglichen Umwälzmenge** in Verbindung mit der Laufzeit  
- Vergleich mit den Lern- und Statistikwerten aus `pump.learning.*`  

Alle Änderungen an diesen Werten werden erst nach **Speichern** und **Adapter-Neustart** aktiv.

---

## ⚠️ Hinweise

- Die Einheit „Liter“ darf **nicht** in m³ eingegeben werden – der Adapter erwartet absolute Literwerte.  
- Dezimalwerte (z. B. 1,5 x Umwälzung) werden mit Punkt statt Komma eingegeben.  
- Die Objekt-ID der Strommessung sollte auf einen Datenpunkt zeigen,  
  der den aktuellen **Watt-Verbrauch** der Pumpe liefert (kein Summen-Zähler).

---

**Beispielhafte Berechnung:**

| Parameter | Wert |
|------------|------|
| Max. Leistung | 400 W |
| Aktuell gemessen | 275 W |
| Prozentleistung | 68,8 % |
| Max. Förderleistung | 8000 L/h |
| Berechneter Durchfluss | 5506 L/h |

Damit kann der Adapter alle Laufzeiten, Umwälzungen und Effizienzwerte exakt berechnen.

---

**Zuletzt aktualisiert:** 12. Oktober 2025  
**Adapter-Version:** 0.3.0
