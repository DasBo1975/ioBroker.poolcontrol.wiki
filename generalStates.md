⚙️ generalStates  
Der **generalStates**-Bereich enthält alle allgemeinen und systemweiten Datenpunkte des PoolControl-Adapters.  
Diese States werden beim Start automatisch angelegt und dienen als zentrale Informationsquelle  
für Adapterstatus, Pooldaten und allgemeine Konfiguration.

---

## Aufgabenübersicht

Funktion | Beschreibung
:-- | :--
Allgemeine Metadaten | Erstellt allgemeine States wie `general.adapter_version`, `general.host_time`, `general.timezone`
Poolbezeichnung | Speichert den in der Instanzkonfiguration gesetzten Poolnamen (`general.pool_name`)
Systeminformationen | Hält Adapter- und Hostinformationen fest (z. B. Startzeit, letzte Initialisierung)
Steuerflags | Beinhaltet Schalter und boolesche Zustände für übergreifende Systemlogik
Persistenz | Alle States werden dauerhaft (`persist:true`) angelegt

---

## Angelegte States

State | Beschreibung
:-- | :--
`general.pool_name` | Anzeigename des Pools (aus Admin-Konfiguration)
`general.adapter_version` | Aktuell installierte Adapterversion
`general.host_time` | Hostzeit beim letzten Adapterstart
`general.timezone` | Zeitzone des ioBroker-Hosts
`general.start_time` | Zeitpunkt des letzten Adapterstarts
`general.system_message` | Kurze Statusmeldung über Adapterzustand
`general.initialized` | Zeigt an, ob die Initialisierung erfolgreich abgeschlossen wurde

---

## Funktionsweise
- Die States werden zu Beginn im Adapterstartprozess durch `createGeneralStates()` angelegt.  
- Falls ein State bereits vorhanden ist, wird er nicht überschrieben, sondern nur geprüft.  
- Alle Werte werden automatisch mit aktuellen Systemdaten gefüllt (z. B. aktuelle Uhrzeit, Version).  
- Die States sind **read-only** (keine manuelle Beschreibbarkeit über VIS oder Blockly).

---

## Besonderheiten
- Grundlage für alle weiteren Module (z. B. Statistik, Textausgabe, Diagnose).  
- Keine Steuerlogik, rein informativ.  
- Sämtliche Daten werden im Objektbaum unter `poolcontrol.0.general.*` abgelegt.

---

Zuletzt aktualisiert: 12. Oktober 2025  
Adapter-Version: 0.3.0
