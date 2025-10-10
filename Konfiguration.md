# 🧾 Konfiguration

Diese Seite beschreibt alle Adaptereinstellungen des **ioBroker.PoolControl**-Adapters,  
die du im Admin unter der Instanzkonfiguration findest.

---

## ⚙️ Allgemeine Einstellungen

| Einstellung | Beschreibung |
|--------------|---------------|
| **Adaptername / Instanz** | Automatisch vergeben, z. B. `poolcontrol.0`. |
| **Aktive Poolsaison** (`season_active`) | Steuert, ob die automatische Poolsteuerung aktiv ist. Wenn deaktiviert, werden Solar, Rückspülung und Automatikfunktionen pausiert. |
| **Sprachausgaben aktiv** (`speech_active`) | Aktiviert oder deaktiviert die Sprachausgabe über Telegram, Alexa oder andere Kanäle. |
| **Pumpen-Status-ID** (`pump_switch`) | Datenpunkt-ID des Schalters, der deine Poolpumpe steuert (z. B. ein Shelly-Schalter oder Homematic-Aktor). |
| **Pumpenleistung (l/h)** (`pump_power_lph`) | Förderleistung deiner Pumpe in Litern pro Stunde. Wird für Laufzeit- und Umwälzberechnungen verwendet. |
| **Pumpenleistung (W)** (`pump_max_watt`) | Maximale Leistungsaufnahme deiner Pumpe (Watt). Dient zur Verbrauchs- und Kostenberechnung. |

---

## 🌡️ Temperatur-Sensoren

| Einstellung | Beschreibung |
|--------------|---------------|
| **Oberflächentemperatur (Pool)** | Datenpunkt-ID deines Temperaturfühlers im Pool. |
| **Kollektortemperatur (Solar)** | Datenpunkt-ID deines Solarkollektor-Sensors. |
| **Außentemperatur** | Optional – Datenpunkt-ID eines Außentemperatursensors (z. B. Wetterstation). |

Diese Werte werden im Bereich `temperature.*` im Adapter gespiegelt.

---

## ☀️ Solarsteuerung

| Einstellung | Beschreibung |
|--------------|---------------|
| **Solarsteuerung aktivieren** (`solar_control_active`) | Schaltet die automatische Solarregelung ein oder aus. |
| **Hysterese aktivieren** (`solar_hysteresis_active`) | Aktiviert die Temperaturschwelle mit Hysterese für stabileres Schaltverhalten. |
| **Einschaltgrenze (°C)** (`solar_temp_on`) | Differenztemperatur, ab der Solarheizung aktiviert wird (Kollektor > Pool). |
| **Ausschaltgrenze (°C)** (`solar_temp_off`) | Differenztemperatur, unter der Solarheizung deaktiviert wird. |
| **Warnschwelle Kollektortemperatur (°C)** (`solar_warn_temp`) | Temperaturgrenze, ab der eine Warnung erzeugt wird. |
| **Sprachausgabe bei Warnung aktivieren** (`solar_warn_speech`) | Wenn aktiv, erfolgt eine Sprachausgabe bei Überschreitung der Warnschwelle. |

---

## 💧 Pumpensteuerung

| Einstellung | Beschreibung |
|--------------|---------------|
| **Pumpenmodus** (`pump.mode`) | Betriebsmodus: Automatik / Manuell / Zeit / Aus. |
| **Sicherheitsfunktionen im manuellen Modus aktiv** (`manual_safety_enabled`) | Verhindert unbeabsichtigtes Dauerlaufen der Pumpe im Modus „Manuell“. |
| **Frostschutz aktivieren** (`frost_protection_active`) | Wenn aktiv, wird die Pumpe bei niedrigen Temperaturen automatisch gestartet. |
| **Frostschutz-Temperatur (°C)** (`frost_protection_temp`) | Schwellenwert, unterhalb dessen der Frostschutz aktiviert wird. |

---

## 🔄 Umwälzung & Laufzeiten

| Einstellung | Beschreibung |
|--------------|---------------|
| **Tägliche Umwälzmenge** (`circulation.daily_required`) | Soll-Volumen, das pro Tag umgewälzt werden soll (in Litern). |
| **Prüfzeitpunkt** (`control.circulation.check_time`) | Uhrzeit, zu der die tägliche Umwälzprüfung erfolgt (Standard: 18:00 Uhr). |
| **Modus der Umwälzungsprüfung** (`control.circulation.mode`) | Verhalten: „Automatik“, „Manuell“, „Nur benachrichtigen“ oder „Aus“. |

---

## 🧹 Rückspülung & Wartung

| Einstellung | Beschreibung |
|--------------|---------------|
| **Dauer der Rückspülung (Minuten)** (`control.pump.backwash_duration`) | Gibt an, wie lange die Rückspülung läuft (Standard: 1 Minute). |
| **Rückspülerinnerung aktiv** (`control.pump.backwash_reminder_active`) | Wenn aktiv, erinnert der Adapter automatisch nach Ablauf des Intervalls. |
| **Rückspülerinnerung: Intervall (Tage)** (`control.pump.backwash_interval_days`) | Zeitintervall für die Erinnerung (Standard: 7 Tage). |
| **Benachrichtigungen aktivieren** (`control.pump.notifications_enabled`) | Aktiviert oder deaktiviert Sprachausgaben und Benachrichtigungen bei Rückspülung. |

---

## 🔊 Sprachausgaben & Benachrichtigungen

| Einstellung | Beschreibung |
|--------------|---------------|
| **Sprachausgabe aktivieren** (`speech.active`) | Hauptschalter für alle Sprachmeldungen. |
| **Starttext** (`speech.start_text`) | Text, der beim Start der Pumpe gesprochen wird. |
| **Endtext** (`speech.end_text`) | Text, der beim Stoppen der Pumpe gesprochen wird. |

Weitere Texte und Kombinationen werden über den `speechTextHelper` automatisch erzeugt.

---

## 🧱 Systemstatus & Saison

| Einstellung | Beschreibung |
|--------------|---------------|
| **Poolsaison aktiv** (`status.season_active`) | Aktiviert oder deaktiviert alle saisonabhängigen Funktionen (Solar, Automatik etc.). |
| **Systemwarnungen anzeigen** (`status.system_warning`) | Interner Indikator – zeigt an, ob ein Fehler oder eine Warnung aktiv ist. |

---

## 💡 Hinweise

- Alle **persistenten States** behalten ihren Wert nach Neustarts und Updates.  
- Änderungen im Admin werden erst nach Klick auf **Speichern & Schließen** übernommen.  
- Viele States lassen sich auch direkt über **VIS**, **Blockly** oder **Skriptlogik** steuern.

---

➡️ **Weiter:** [Datenpunkte & Logik](Datenpunkte)
