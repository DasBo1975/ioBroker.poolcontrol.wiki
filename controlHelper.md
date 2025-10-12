🧠 controlHelper
Der **controlHelper** und **controlHelper2** steuern gemeinsam die zentralen Automatik- und Wartungsfunktionen des PoolControl-Adapters.
Sie sind für Rückspülung, Wartungsmodus, Energie-Reset, Nachpumpen und tägliche Umwälzprüfungen zuständig.
Während der erste Helper (`controlHelper`) aktiv in Steuerlogiken eingreift, verwaltet der zweite (`controlHelper2`) Erinnerungen und Meldungen.

---

⚙️ Aufgabenübersicht
Funktion	Beschreibung
Rückspülung starten	Startet eine automatische Rückspülsequenz mit Timersteuerung
Rückspülerinnerung (controlHelper2)	Erzeugt tägliche Erinnerung an Rückspülung um 12:00 Uhr
Wartungsmodus	Ermöglicht gezieltes Abschalten der Automatikfunktionen
Tägliche Umwälzprüfung	Überprüft, ob das Tagesziel der Umwälzung erreicht wurde
Nachpumpen	Schaltet Pumpe automatisch ein, wenn Tagesziel nicht erreicht wurde
Saisonverwaltung	Aktiviert/deaktiviert Funktionen abhängig von `status.season_active`
Energiezähler-Reset	Setzt Verbrauchs- und Kostenzähler zurück
Sprachmeldungen	Sendet Hinweise über `speech.queue` (z. B. „Rückspülung gestartet“)
Pumpenstatus setzen	Übergibt Vorrangsteuerung an `pumpHelper` mit Grundangabe (z. B. „EIN (controlHelper: Rückspülen)“)

---

🔍 Arbeitsweise
Der **controlHelper** arbeitet vollständig **ereignisgesteuert**.
Er überwacht States wie:

* `control.pump.backwash_start`
* `control.pump.maintenance_active`
* `control.circulation.check_time`
* `runtime.today` / `circulation.daily_total`
* `status.season_active`

Wenn einer dieser States geändert wird, reagiert der Helper unmittelbar.
Beispiele:

* **Rückspülung:** Pumpe wird gestartet, Timer läuft ab, danach automatisches Abschalten mit Sprachmeldung.
* **Nachpumpen:** Wird am Abend gestartet, falls das Tagesumwälzungsziel nicht erreicht wurde.
* **Wartungsmodus:** Während Wartung keine Automatikaktivität.
* **Saison:** Wenn Saison beendet, werden alle Automatiken deaktiviert.

---

🕓 Zeitplanung & Tagesablauf

* Umwälzprüfung: Standardmäßig **18:00 Uhr** (Host-Zeitzone)
* Rückspülerinnerung: Täglich **12:00 Uhr** (über controlHelper2)

Die Uhrzeiten werden aus der Systemzeit des Hosts berechnet.
Im Log erscheinen dazu Einträge wie:

> `[controlHelper] Tägliche Umwälzprüfung gestartet`

> `[controlHelper2] Rückspülerinnerung ausgeführt`

---

💬 Sprachmeldungen
Beide Helper erzeugen Sprachtexte für wichtige Ereignisse über `speech.queue`.
Diese werden durch `speechHelper` oder `speechTextHelper` ausgegeben.

Beispiele:

* „Rückspülung gestartet“
* „Rückspülung abgeschlossen“
* „Tägliche Umwälzung abgeschlossen“
* „Nachpumpen gestartet – Tagesziel nicht erreicht“
* „Saison beendet – Automatik deaktiviert“

---

🔁 Rückspülung & Erinnerung

* Rückspülung wird über `control.pump.backwash_start` manuell oder automatisch gestartet.
* Die Laufzeit ist in den Konfigurationseinstellungen definiert.
* Während der Rückspülung zeigt `pump.status` den Text **„EIN (controlHelper: Rückspülen)“**.
* Der Helper setzt nach Ablauf die Pumpe automatisch auf AUS und gibt Sprach- sowie Logmeldungen aus.
* controlHelper2 prüft täglich, wann die letzte Rückspülung stattgefunden hat (`control.pump.backwash_last_date`) und erzeugt eine Erinnerung, falls das Intervall (`control.pump.backwash_interval_days`) überschritten ist.

---

🧭 Status- & Saisonlogik

* Während Rückspülung oder Wartung: `pump.active_helper = controlHelper`
* Nach Abschluss wird der Vorrang wieder freigegeben.
* Bei inaktiver Saison (`status.season_active = false`) bleiben alle Funktionen abgeschaltet.

---

⚠️ Fehlerbehandlung

* Fehlende States oder ungültige Konfigurationswerte werden im Log (`warn`) protokolliert.
* Doppelte Rückspülstarts werden blockiert, solange ein Timer läuft.
* Ungültige Uhrzeiten oder falsche Werte für Intervalltage werden erkannt und ignoriert.
* Es existiert derzeit **kein Loop-Check** – die Logik ist vollständig event- und timerbasiert.

---

📘 Besonderheiten

* Eng verknüpft mit `pumpHelper`, `runtimeHelper`, `speechHelper` und `speechTextHelper`.
* Rückspülerinnerung ist vollständig unabhängig von der eigentlichen Rückspülsteuerung.
* Alle Funktionen arbeiten eventbasiert, ohne zyklische Schleifen.
* Der Helper bildet die logische Schnittstelle zwischen Automatikfunktionen und Benutzereingriffen.

---

Zuletzt aktualisiert: 12. Oktober 2025
Adapter-Version: 0.3.0
