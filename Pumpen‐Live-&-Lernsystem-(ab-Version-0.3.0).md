# 🧠 Pumpen-Live & Lernsystem (ab Version 0.3.0)

Seit Version 0.3.0 verfügt der PoolControl-Adapter über ein erweitertes Pumpen-Monitoring.  
Neben der eigentlichen Steuerlogik (`pumpHelper`) sind jetzt zwei zusätzliche Module aktiv:

- **`pumpHelper2.js`** – berechnet die reellen Live-Werte der Pumpe  
- **`pumpHelper3.js`** – analysiert diese Werte, lernt Durchschnitts- und Normalbereiche und bewertet das Pumpenverhalten

---

## ⚙️ pumpHelper2 – Live-Werte der Pumpe

Dieses Modul liest während des laufenden Betriebs die reale Leistungsaufnahme der Pumpe  
und berechnet daraus den tatsächlichen Durchfluss (L/h) sowie den prozentualen Leistungsanteil.  
Alle Werte werden im neuen Ordner **`pump.live`** gespeichert.

### States unter `pump.live.*`

| Datenpunkt | Beschreibung | Einheit | Schreibbar |
|-------------|---------------|----------|-------------|
| `current_power_w` | Aktuell gemessene Leistungsaufnahme | W | ❌ |
| `flow_current_lh` | Berechneter realer Durchfluss auf Basis der aktuellen Leistung | L/h | ❌ |
| `flow_percent` | Aktuelle Auslastung der Pumpe bezogen auf die Nennleistung | % | ❌ |
| `last_flow_lh` | Letzter gemessener Durchfluss beim Ausschalten der Pumpe | L/h | ❌ |

> Diese Werte werden alle paar Sekunden aktualisiert, solange die Pumpe läuft.  
> Beim Ausschalten wird der letzte Durchflusswert in `last_flow_lh` geschrieben.

---

## 🧩 pumpHelper3 – Lern- und Analyse-System

Das Lernsystem wertet die Live-Daten aus und erkennt automatisch,  
welche Leistungs- und Durchflusswerte für die Pumpe „normal“ sind.

Beim ersten Ausschalten der Pumpe wird aus dem letzten Lauf ein Durchschnitt gebildet.  
Ab dann werden bei jedem weiteren Pumpenstopp die neuen Werte in den bisherigen Durchschnitt integriert.  
Daraus entstehen die **Normalbereiche** (± 15 %) und textbasierte Statusmeldungen.

### States unter `pump.learning.*`

| Datenpunkt | Beschreibung | Einheit | Schreibbar |
|-------------|---------------|----------|-------------|
| `learned_avg_power_w` | Durchschnittliche Leistungsaufnahme aus allen Lernzyklen | W | ❌ |
| `learned_avg_flow_lh` | Durchschnittlicher reeller Durchfluss | L/h | ❌ |
| `normal_range_power_low` / `high` | Untere / obere Grenze des normalen Leistungsbereichs (± 15 %) | W | ❌ |
| `normal_range_flow_low` / `high` | Untere / obere Grenze des normalen Durchflussbereichs (± 15 %) | L/h | ❌ |
| `deviation_power_percent` | Aktuelle Abweichung der Leistung vom Durchschnitt | % | ❌ |
| `deviation_flow_percent` | Aktuelle Abweichung des Durchflusses vom Durchschnitt | % | ❌ |
| `status_text` | Textbewertung des aktuellen Pumpenverhaltens („im Normalbereich“, „unterhalb“, „oberhalb“) | Text | ❌ |
| `learning_cycles_total` | Anzahl der Pumpenläufe, die in die Lernberechnung eingeflossen sind | Zahl | ❌ |

---

## 🔄 Funktionsweise des Lernens

1. **Während die Pumpe läuft**  
   – `pumpHelper3` sammelt kontinuierlich die Werte aus `pump.live.*`.  
2. **Beim Ausschalten**  
   – Der Durchschnitt des letzten Laufs wird berechnet.  
   – Der Adapter aktualisiert daraus die Lernwerte und den Normalbereich.  
3. **Bei jedem weiteren Stopp**  
   – Der neue Lauf fließt gleitend in den Durchschnitt ein.  
   – Normalbereiche werden automatisch neu gesetzt.  
4. **Während die Pumpe aktiv ist**  
   – `deviation_*` und `status_text` ändern sich laufend entsprechend der aktuellen Abweichungen.

Beispiel:
| Ereignis | Ø Leistung (W) | Ø Durchfluss (L/h) | Lernzyklen |
|-----------|----------------|--------------------|-------------|
| Nach 1. Stop | 275 | 5500 | 1 |
| Nach 2. Stop | 282 | 5600 | 2 |
| Nach 3. Stop | 278 | 5520 | 3 |

---

## 💬 Hinweise

- Alle Werte unter `pump.learning.*` sind **persistent** und bleiben nach einem Neustart erhalten.  
- Sprach- oder Queue-Ausgaben werden hier **nicht** erzeugt – die Daten dienen ausschließlich der Analyse.  
- Diese Funktion bildet die Grundlage für zukünftige Diagnose- und Statistik-Module (z. B. COP-Berechnung oder Wetteranalyse).

---

## 📘 Zusammenfassung

| Modul | Aufgabe | Speicherort |
|--------|----------|--------------|
| `pumpHelper2.js` | Berechnung der Live-Werte (Leistung / Durchfluss) | `pump.live.*` |
| `pumpHelper3.js` | Lern- und Analysefunktionen, Normalbereich, Textbewertung | `pump.learning.*` |
