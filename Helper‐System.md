# Helper-System

Der ioBroker.PoolControl-Adapter besteht aus mehreren spezialisierten Helper-Dateien, die gemeinsam alle Automatik- und Steuerfunktionen abdecken. Jeder Helper ist für einen klaren Aufgabenbereich verantwortlich und arbeitet eng mit den anderen zusammen. So bleibt die Logik modular, stabil und gut wartbar.

## Grundprinzip

Beim Start des Adapters (main.js) werden die Helper in definierter Reihenfolge initialisiert:

```js
temperatureHelper.init(this);
timeHelper.init(this);
runtimeHelper.init(this);
pumpHelper.init(this);
speechHelper.init(this);
solarHelper.init(this);
frostHelper.init(this);
statusHelper.init(this);
controlHelper.init(this);
controlHelper2.init(this);
speechTextHelper.init(this);
migrationHelper.init(this);
```

Jeder Helper
- abonniert relevante States (subscribeStates),
- berechnet/aktualisiert Werte,
- meldet Status an statusHelper und Texte an speechTextHelper/speechHelper.

## Uebersicht der Helper-Module

| Helper             | Aufgabe                                                                                              | Besonderheiten                                                        |
|--------------------|------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| temperatureHelper  | Liest/aktualisiert Temperaturwerte (surface, collector, outside).                                   | Basis fuer Solarsteuerung, Status und Sprache.                        |
| timeHelper         | Prueft Zeitfenster (z. B. time1/2/3) und schaltet im Modus time.                                    | Wochentage/Zeitraeume, direkte Schaltung von pump.pump_switch.        |
| runtimeHelper      | Erfasst Laufzeiten und Umwaelzung (Tages-/Saison-/Gesamtwerte).                                      | Mitternachts-Reset, aktualisiert runtime.* und circulation.*.         |
| pumpHelper         | Zentrale Pumpenlogik inkl. Vorrang (Solar/Time/Frost/Manuell).                                       | Setzt pump.active_helper, haelt pump.status und pump.reason aktuell.  |
| solarHelper        | Schaltet Solar nach Temperaturdifferenz, inkl. Warnlogik.                                            | Nutzt solar.*, kann an speech.queue melden.                           |
| frostHelper        | Frostschutzsteuerung abhaengig von Aussentemperatur.                                                 | Greift nur, wenn Frostschutz aktiv ist.                               |
| statusHelper       | Text-/JSON-Uebersichten, Start/Stop-Zeitpunkte, Warnflags.                                           | Pflegt status.summary, status.overview_json, status.system_*.         |
| controlHelper      | Manuelle Steuerungen, Rueckspuelung, Wartung, Umwaelz-Pruefung.                                      | Nutzt control.*, kann Pumpe gezielt schalten.                         |
| controlHelper2     | Erweiterte Ablaeufe (ergaenzt controlHelper).                                                        | Fuer komplexere Sequenzen vorgesehen.                                 |
| speechHelper       | Gibt Nachrichten/Sprachtexte aus (TTS/Telegram/...), leert Queue.                                    | Arbeitet eng mit speechTextHelper zusammen.                           |
| speechTextHelper   | Baut verstaendliche Meldungen aus Einzelereignissen.                                                 | Verhindert Dopplungen/Spam.                                           |
| migrationHelper    | Nachtraegliche Korrekturen (z. B. persist, Schreibrechte).                                           | Einmalig beim Start.                                                  |

## Zusammenspiel

1. pumpHelper entscheidet ueber den Pumpenlauf auf Basis von solarHelper, timeHelper, frostHelper und controlHelper.
2. statusHelper konsolidiert Werte/Flags und erzeugt Text-/JSON-Uebersichten.
3. speechTextHelper formuliert Meldungen, speechHelper gibt sie aus.
4. controlHelper fuehrt zeit-/ereignisgesteuerte Aktionen (Rueckspuelung, Umwaelz-Check) aus.
5. runtimeHelper liefert Laufzeit-/Umwaelzwerte, die u. a. in status.* einfliessen.
6. migrationHelper setzt fehlende Flags/Attribute und beendet sich.

## Ablauf beim Start

1. create*States legt/ergaenzt States.
2. migrationHelper traegt z. B. persist:true nach.
3. Alle Helper initialisieren und abonnieren States.
4. Erfolgreicher Start im Log, z. B.:
```
[poolcontrol.0] Adapter gestartet
```

## Entwicklerhinweis

Neue Logik bleibt modular, wenn sie als eigener Helper in /lib/helpers mit den Methoden init, handleStateChange, cleanup umgesetzt und anschliessend in main.js registriert wird. So bleibt der Code klar getrennt und gut testbar.

---

Weiter: [[Roadmap & FAQ]]
