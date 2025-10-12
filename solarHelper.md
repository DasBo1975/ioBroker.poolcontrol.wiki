☀️ solarHelper
Der **solarHelper** ist verantwortlich für die Steuerung und Überwachung der Solarheizungsfunktion im PoolControl-Adapter.
Er arbeitet auf Basis der Kollektortemperatur, der Pooltemperatur und der in der Instanz gesetzten Schwellwerte.
Der Helper entscheidet automatisch, wann die Solarsteuerung aktiv ist und wann die Pumpe zur Erwärmung eingeschaltet werden soll.

---

⚙️ Aufgabenübersicht
Funktion	Beschreibung
Temperaturdifferenz prüfen	Vergleicht Kollektortemperatur und Pooltemperatur, um Heizbedarf zu erkennen
Solarsteuerung aktivieren/deaktivieren	Schaltet abhängig von `solar.solar_control_active` und `solar.hysteresis_active`
Einschaltgrenze prüfen	Aktiviert Heizung, wenn `temperature.collector` über `solar.temp_on` liegt
Ausschaltgrenze prüfen	Deaktiviert Heizung, wenn Differenz oder Temperatur unter `solar.temp_off` fällt
Pumpe ansteuern	Schaltet `pump.pump_switch` ein, wenn Solarheizbetrieb aktiv ist
Statusmeldung erzeugen	Aktualisiert Textstatus `solar.active` und ggf. Sprachmeldung (über `speechHelper`)
Fehler- und Warnsystem	Erkennt überhitzte Kollektoren und erzeugt Warnungen bei Überschreitung von `solar.warn_temp`

---

🔍 Arbeitsweise
Der solarHelper wird automatisch beim Adapterstart initialisiert.
Er überwacht fortlaufend die Temperatur-States:

* `temperature.collector.current`
* `temperature.surface.current`
* `temperature.outside.current`

Anhand der Differenz zwischen **Kollektor- und Pooltemperatur** wird entschieden, ob sich das Zuschalten der Pumpe lohnt.
Die Entscheidungslogik berücksichtigt:

* `solar.solar_control_active` → Grundaktivierung der Regelung
* `solar.hysteresis_active` → Ein/Aus-Verzögerung zur Vermeidung häufiger Schaltungen
* `solar.temp_on` / `solar.temp_off` → Ein- und Ausschaltgrenzen in °C

Wird die Einschaltbedingung erfüllt, übernimmt der solarHelper temporär die Vorrangsteuerung und aktiviert die Pumpe.
Beim Unterschreiten der Ausschaltbedingung wird die Steuerung automatisch zurückgegeben.

---

🌡️ Warnlogik
Zusätzlich überwacht der Helper die maximale Kollektortemperatur.
Wenn `solar.warn_active = true` gesetzt ist und `temperature.collector.current` > `solar.warn_temp`,
folgt eine Warnmeldung (Log + optional Sprachansage über `solar.warn_speech`).
Bei Rückkehr in den Normalbereich wird die Warnung automatisch aufgehoben.

---

💬 Status & Sprachausgabe
Der solarHelper aktualisiert laufend den State `solar.active`, um den Betriebsstatus anzuzeigen:

* `false` → Solar inaktiv oder Bedingungen nicht erfüllt
* `true` → Solar aktiv, Pumpe heizt über Kollektor

Zusätzlich können Sprachmeldungen über den `speechHelper` ausgelöst werden, z. B.:
„Solarsteuerung aktiviert“ oder „Solarbetrieb beendet – Kollektor zu kalt“.

---

⚠️ Fehlerbehandlung

* Fehlende oder ungültige Temperaturwerte werden ignoriert und im Log als Warnung ausgegeben.
* Wenn keine gültige Sensor- oder Steuerungs-Konfiguration vorhanden ist, bleibt der Helper inaktiv.
* Überhitzungswarnungen werden im Log (`warn`) dokumentiert und in `solar.collector_warning` gesetzt.

---

Zuletzt aktualisiert: 12. Oktober 2025
Adapter-Version: 0.3.0
