🧩 pumpHelper
Der **pumpHelper** ist das zentrale Modul für die Steuerung und Überwachung der Poolpumpe.
Er spiegelt externe Zustände (z. B. Steckdose, Leistungs-Messwert) in interne States, erkennt Fehlerbedingungen
und leitet daraus den angezeigten Pumpenstatus ab.

---

⚙️ Aufgabenübersicht
Funktion	Beschreibung
Pumpenleistung überwachen	Liest und spiegelt den aktuellen Leistungswert (`current_power_id`) in `pump.current_power`
Steckdose überwachen	Spiegelt den Zustand der echten Pumpen-Steckdose in `pump.pump_switch`
Synchronisation sicherstellen	Schreibt Änderungen in ioBroker bei Bedarf zurück zur echten Steckdose (mit Schleifenschutz)
Pumpenmodus auswerten	Berücksichtigt `pump.mode` (auto, manual, time, controlHelper, frostHelper usw.)
Status anzeigen	Erzeugt Texte wie "AUS", "EIN (Automatik)", "EIN (Frostschutz)" oder "EIN (controlHelper: Rückspülen)"
Fehler erkennen	Ermittelt Zustände wie "Pumpe EIN, aber keine Leistung" oder "Leistung vorhanden, aber Pumpe AUS"
Fehler melden	Setzt `pump.error` und aktualisiert den Status-Text

---

🔍 Arbeitsweise
Beim Start liest der Helper aus der Instanz-Konfiguration:

* `pump_switch` → Objekt-ID der Steckdose
* `pump_current_power_id` → Objekt-ID der Leistungs-Messung

Beide Datenpunkte werden **abonniert** (`subscribeForeignStates`) und bei jeder Änderung in Echtzeit gespiegelt.
Sind keine gültigen Objekt-IDs gesetzt, wird die Logik übersprungen, um Endlosschleifen zu vermeiden.

Sobald sich einer der überwachten States ändert, führt der Helper folgende Schritte aus:

1. Spiegelung der aktuellen Leistungsaufnahme in `pump.current_power`
2. Synchronisation zwischen realer Steckdose und internem Schalter `pump.pump_switch`
3. Aktualisierung des Pumpenstatus → `_updateStatus()`
4. Prüfung auf Fehlerbedingungen → `_checkErrorConditions()`

---

🧮 Fehlerlogik
Der Helper erkennt automatisch typische Fehlerzustände:

* **Pumpe EIN**, aber **Leistung < 5 W** → Fehler *"Keine Leistung erkannt"*
* **Pumpe AUS**, aber **Leistung > 5 W** → Fehler *"Leistung bei ausgeschalteter Pumpe"*
* **Überlast** (Leistung > Maximalwert aus Config) → Fehler *"Leistung zu hoch"*

Tritt ein Fehler auf, wird `pump.error = true` gesetzt und im Log (`warn`) ausgegeben.
Sobald der Zustand wieder normal ist, wird der Fehler automatisch zurückgesetzt.

---

🧭 Statusanzeige
Der sichtbare State `pump.status` zeigt den aktuellen Betriebszustand der Pumpe an.
Er kombiniert Schaltzustand und Quelle (Modus oder Helper).

Beispiele:

* `AUS`
* `EIN (Automatik)`
* `EIN (Manuell)`
* `EIN (Zeitsteuerung)`
* `EIN (Frostschutz)`
* `EIN (controlHelper: Rückspülen)`

---

⚠️ Fehlerbehandlung

* Fehlende oder ungültige Objekt-IDs werden im Log als Warnung ausgegeben.
* Alle Fremd-States werden auf Schleifen geprüft (um Endlosschaltungen zu verhindern).
* Fehlerhafte Werte oder Kommunikationsprobleme werden im Log (`warn`) dokumentiert.

---

Zuletzt aktualisiert: 12. Oktober 2025
Adapter-Version: 0.3.0
