❄️ frostHelper
Der **frostHelper** schützt das Pool-System automatisch vor Frostschäden.
Er überwacht die Außentemperatur und sorgt bei Bedarf dafür, dass die Poolpumpe rechtzeitig aktiviert wird, um ein Einfrieren von Wasserleitungen oder Komponenten zu verhindern.

---

⚙️ Aufgabenübersicht
Funktion	Beschreibung
Außentemperatur überwachen	Liest kontinuierlich `temperature.outside.current`
Frostschutz aktivieren	Schaltet `pump.pump_switch` ein, sobald die Temperatur unter den eingestellten Schwellenwert fällt
Frostschutz deaktivieren	Beendet den Schutzmodus, wenn die Temperatur wieder über die Grenze steigt
Status anzeigen	Aktualisiert `pump.status` auf „EIN (Frostschutz)“
Saisonabhängigkeit prüfen	Arbeitet nur, wenn `status.season_active = true`
Log-Ausgaben erzeugen	Erstellt Debug- und Infoeinträge beim Start und bei Temperaturänderungen

---

🌡️ Temperaturgrenzen
Die Frostschutztemperatur wird aus der Instanzkonfiguration übernommen (`pump.frost_protection_temp`).
Zusätzlich kann der Frostschutz über `pump.frost_protection_active` komplett deaktiviert werden.

Beispielwerte:

* Frostschutz aktiv bei < **3 °C**
* Deaktivierung erst bei > **5 °C** (Hysterese zur Vermeidung häufiger Schaltungen)

---

🔍 Arbeitsweise

1. Der Helper wird beim Adapterstart initialisiert und abonniert `temperature.outside.current`.
2. Sinkt die Außentemperatur unter den Grenzwert, wird `pump.pump_switch` automatisch eingeschaltet.
3. Gleichzeitig wird `pump.active_helper = frostHelper` gesetzt, um die Vorrangsteuerung anzuzeigen.
4. Steigt die Temperatur wieder über den oberen Schwellenwert, wird der Frostschutz automatisch beendet.
5. Die Zustandsänderungen werden im Log dokumentiert (`info`/`debug`).

---

🧭 Statusanzeige
Während der Frostschutz aktiv ist, zeigt der Pumpenstatus:
**„EIN (Frostschutz)“**
Nach Ende der Schutzphase wird der Status automatisch zurückgesetzt.

---

⚠️ Fehlerbehandlung

* Wenn kein gültiger Außensensor vorhanden ist, bleibt der Helper inaktiv und schreibt eine Warnung ins Log.
* Ungültige oder nicht numerische Temperaturwerte werden ignoriert.
* Alle Zustandsänderungen erfolgen eventbasiert, es gibt keine Timer-Schleifen.

---

Zuletzt aktualisiert: 12. Oktober 2025
Adapter-Version: 0.3.0
