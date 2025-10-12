🗣️ SpeechHelper & SpeechTextHelper
Die beiden Module `speechHelper` und `speechTextHelper` bilden das Sprachsystem des PoolControl-Adapters.  
Sie erzeugen automatische Sprachausgaben, verwalten den Nachrichtenpuffer (`speech.queue`)  
und kombinieren Meldungen aus anderen Modulen zu natürlich klingenden Ansagen.

---

## ⚙️ Aufgabenübersicht

Funktion | Beschreibung
:-- | :--
Globale Sprachsteuerung | Aktivierung über `speech.active`
Sprach-Queue | Übergabepunkt für Textmeldungen aus anderen Modulen
Start-/Endtexte | Ansagen beim Pumpenstart / -stopp
Automatische Ereignistexte | Zentrale Ausgaben bei Solar, Frost, Zeitsteuerung usw.
Kombinierte Textbildung | Zusammenfassung mehrerer Ereignisse in einer Ansage
Sprach-Throttle | Schutz vor zu häufiger Ausgabe (z. B. bei Timer-Loops)
Persistente Texte | Zuletzt gesprochener Text (`speech.last_text`) bleibt erhalten
Logische Filterung | Nur sinnvolle Meldungen gelangen in die Queue

---

## 🔊 SpeechHelper – Steuer- und Queue-Modul

Der `speechHelper` ist die Basiskomponente für alle Sprachausgaben.  
Er nimmt Textmeldungen entgegen (z. B. von `controlHelper`, `solarHelper`, `runtimeHelper`)  
und schreibt sie in den State `speech.queue`.  
Dieser State wird von VIS- oder Dritt-Adaptern (z. B. Alexa, SayIt, Telegram) ausgelesen.

### Aufgaben
- Überwacht `speech.queue` auf neue Einträge.  
- Sendet die Texte an das gewünschte Ausgabemedium (SayIt / Alexa / Text2Speech).  
- Speichert den letzten gesprochenen Text in `speech.last_text`.  
- Berücksichtigt `speech.active` (globale Aktivierung).  
- Steuert Standardansagen:
  - **Starttext:** „Die Poolpumpe wurde gestartet.“
  - **Endtext:** „Die Poolpumpe wurde gestoppt.“

### Datenpunkte
State | Beschreibung
:-- | :--
`speech.active` | Hauptschalter für Sprachfunktionen
`speech.last_text` | Zuletzt gesprochener Text
`speech.queue` | Interne Nachrichtenwarteschlange
`speech.start_text` | Individuell anpassbarer Starttext
`speech.end_text` | Individuell anpassbarer Endtext

### Verhalten
- Interne Meldungen werden mit `ack:false` in `speech.queue` geschrieben.  
- Nur wenn `speech.active == true`, wird eine Sprachausgabe ausgeführt.  
- Nach Ausgabe wird der Text aus `speech.queue` wieder geleert.

---

## 🧠 SpeechTextHelper – intelligente Textbildung

Der `speechTextHelper` erweitert das Sprachsystem um **dynamische Textzusammenfassungen**.  
Er beobachtet Zustände aus Control-, Solar-, Frost- und Runtime-Modulen  
und erstellt daraus **vollständige Sätze** oder **kombinierte Statusmeldungen**.

### Aufgaben
- Erzeugt dynamische Texte wie  
  „Rückspülung abgeschlossen – Tagesumwälzung erfüllt.“  
- Kombiniert Ereignisse aus `control`, `runtime`, `solar`, `frost`, `time`.  
- Verwaltet eigene Textvariablen (z. B. `speech.last_combined`).  
- Unterdrückt doppelte oder widersprüchliche Ausgaben.  
- Steuert Prioritäten (z. B. Rückspülung > Frost > Solar).  
- Arbeitet ereignisgesteuert, ohne Schleifen.

### Quellen (Zustände)
- `control.pump.backwash_active`
- `control.pump.backwash_required`
- `status.system_warning`
- `runtime.today`
- `solar.solar_control_active`
- `frost.frost_active`
- `pump.status`

### Beispielausgaben
- „Rückspülung abgeschlossen – System OK – Pumpe gestoppt.“
- „Solarbetrieb aktiv – Pooltemperatur steigt um 0,6 °C pro Stunde.“
- „Frostschutz aktiv – Außentemperatur 1,2 °C.“

### Interaktion mit SpeechHelper
Alle vom `speechTextHelper` erzeugten Texte werden intern an `speech.queue` weitergeleitet.  
Die Ausgabe erfolgt also weiterhin ausschließlich über das `speechHelper`-System.

---

## 🧩 Interne Verknüpfungen

| Modul | Aufgabe |
|:--|:--|
| `controlHelper` | Sendet Rückspül- oder Wartungsmeldungen |
| `solarHelper` | Liefert Informationen zu Solaraktivität |
| `frostHelper` | Meldet Frostschutzstatus |
| `runtimeHelper` | Fügt Laufzeit- oder Umwälzmeldungen hinzu |
| `speechHelper` | Gibt die finalen Texte akustisch aus |

---

## ⚠️ Fehler- und Logverhalten

- Warnungen und Fehler erscheinen im Log nur als `warn` oder `error`.  
- Routinemeldungen laufen im `debug`-Level.  
- Schreibrechte für `speech.queue` werden beim Start automatisch korrigiert (MigrationHelper).  
- Fehlende Sprach-States werden automatisch nachgezogen.

---

## 💾 Persistente States

Alle Text- und Steuer-States sind dauerhaft gespeichert (`persist:true`),  
damit beim Neustart keine Meldungen verloren gehen.

---

Zuletzt aktualisiert: 12. Oktober 2025  
Adapter-Version: 0.3.0


