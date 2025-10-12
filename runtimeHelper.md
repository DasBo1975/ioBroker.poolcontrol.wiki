🕓 runtimeHelper
Der **runtimeHelper** ist für alle Laufzeit- und Umwälzungsberechnungen im PoolControl-Adapter verantwortlich.  
Er zählt die Pumpenlaufzeiten, Startvorgänge und Saisonwerte, berechnet die tägliche Umwälzmenge (Liter)  
und sorgt für eine automatische Wiederherstellung nach Neustart sowie für den täglichen Reset um Mitternacht.

⚙️ Aufgabenübersicht
Funktion	Beschreibung
Pumpenstatus überwachen	Reagiert auf Änderungen von pump.pump_switch (Start/Stopp)
Gesamt-, Tages- und Saisonlaufzeit zählen	Erfasst und speichert Laufzeiten formatiert (z. B. „3h 12m 5s“)
Aktuelle Laufzeit anzeigen	Zeigt aktuelle Session-Laufzeit während Betrieb in runtime.current_session
Pumpenstarts zählen	Erhöht runtime.start_count_today bei jedem Einschalten
Tägliche Umwälzung berechnen	Berechnet circulation.daily_total (Liter) anhand von pump.live.flow_current_lh
Soll-/Ist-Vergleich	Berechnet circulation.daily_required und circulation.daily_remaining
Mitternachts-Reset	Setzt Tageswerte (today/start_count_today) automatisch zurück

🧩 Verwendete States
Alle zugehörigen States werden in `runtimeStates.js` angelegt:

Bereich	State	Bedeutung
runtime	total	Gesamtlaufzeit der Pumpe (formatiert)
runtime	today	Tageslaufzeit (formatiert)
runtime	start_count_today	Anzahl der Pumpenstarts heute
runtime	current_session	Aktuelle Laufzeit seit Einschalten
runtime	season_total	Gesamtlaufzeit der aktuellen Saison
circulation	daily_total	Tägliche Umwälzmenge in Litern
circulation	daily_required	Erforderliche tägliche Umwälzmenge
circulation	daily_remaining	Verbleibende Umwälzmenge bis Sollwert

🔍 Berechnungslogik
Der Helper arbeitet vollständig **ereignisgesteuert**:  
Sobald sich der State `pump.pump_switch` ändert, wird automatisch gezählt oder gestoppt.  
Während der Laufzeit aktualisiert ein 60-Sekunden-Timer die Anzeige kontinuierlich.

Ablauf beim Pumpenstart:
1. State `pump.pump_switch` → `true`
2. Startzeit (`lastOn`) wird gespeichert  
3. Live-Timer startet und schreibt minütlich aktuelle Werte  
4. runtime.start_count_today + 1  

Ablauf beim Pumpenstopp:
1. Zeitdifferenz zu `lastOn` wird berechnet  
2. Laufzeiten für Tag, Gesamt und Saison werden erhöht  
3. Live-Timer stoppt  
4. States werden formatiert aktualisiert  

🕛 Tages-Reset um Mitternacht
Ein geplanter Timer setzt automatisch um 00:00 Uhr:
- `runtime.today = 0h 0m 0s`
- `runtime.start_count_today = 0`
- `runtime.current_session = 0h 0m 0s`  
Anschließend beginnt der Tageszähler neu.

🔁 Wiederherstellung nach Neustart
Beim Start liest der Helper die zuletzt gespeicherten Werte aus den States:
- Formate wie „3h 12m 5s“ werden in Sekunden umgerechnet  
- Falls die Pumpe beim Neustart lief, wird der Live-Timer automatisch fortgesetzt  
- Die aktuellen Laufzeiten werden anschließend synchronisiert

📊 Berechnung der Umwälzmenge
Die Umwälzleistung wird auf Basis des reellen Durchflusswertes berechnet:

Formel:

daily_total = (runtime_today_in_h) × (pump.live.flow_current_lh)

Zur Soll-Berechnung werden folgende Werte benötigt:
- `general.pool_size` (Liter)
- `general.min_circulation_per_day` (Faktor, z. B. 1,5)

Ergebnisse:
- `circulation.daily_total` → bisherige Tagesumwälzung (Liter)
- `circulation.daily_required` → Sollwert des Tages (Liter)
- `circulation.daily_remaining` → verbleibende Menge bis Sollwert

⚠️ Fehlerbehandlung
- Ungültige oder nicht numerische Werte (z. B. flow = 0) werden übersprungen  
- Alle Fehler werden sauber mit `warn` im Log vermerkt  
- Doppelte oder zu häufige Updates werden automatisch begrenzt (Throttle-Schutz)



Zuletzt aktualisiert: 12. Oktober 2025  
Adapter-Version: 0.3.0
