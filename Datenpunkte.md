# 📊 Datenpunkte & Logik

Diese Seite listet alle wichtigen Datenpunkte (States) des **ioBroker.PoolControl**-Adapters auf.  
Sie ist in Funktionsbereiche gegliedert und zeigt, welche States **benutzersteuerbar**, **intern** oder **persistent** sind.

---

## 🧱 Legende

| Symbol | Bedeutung |
|:--:|:--|
| 🔹 | vom Benutzer steuerbar |
| ⚙️ | intern (vom Adapter gesetzt oder berechnet) |
| 💾 | persistent (bleibt über Neustart/Update erhalten) |

---

## 💧 Pumpen-Bereich (`pump.*`)

| State | Typ | Beschreibung | Flags |
|--------|-----|--------------|--------|
| `pump.pump_switch` | boolean | Hauptschalter der Pumpe | 🔹 |
| `pump.mode` | string | Betriebsmodus (auto / manual / time / off) | 🔹💾 |
| `pump.manual_safety_enabled` | boolean | Sicherheitslogik im Modus „Manuell“ aktiv | 🔹💾 |
| `pump.pump_max_watt` | number | Max. Leistungsaufnahme der Pumpe (W) | ⚙️ |
| `pump.pump_power_lph` | number | Förderleistung der Pumpe (l/h) | ⚙️ |
| `pump.status` | string | Textstatus der Pumpe („EIN“, „AUS“ etc.) | ⚙️ |
| `pump.error` | boolean | Pumpenfehler (manuell quittierbar) | 🔹 |
| `pump.reason` | string | Grund für den aktuellen Pumpenstatus | ⚙️ |
| `pump.active_helper` | string | zeigt an, welcher Helper die Steuerung übernommen hat | ⚙️ |

---

## ☀️ Solar-Bereich (`solar.*`)

| State | Typ | Beschreibung | Flags |
|--------|-----|--------------|--------|
| `solar.solar_control_active` | boolean | Aktiviert die Solarsteuerung | 🔹💾 |
| `solar.hysteresis_active` | boolean | Verwendung der Hysterese-Regelung | 🔹💾 |
| `solar.temp_on` | number | Einschaltgrenze (ΔT) | 🔹💾 |
| `solar.temp_off` | number | Ausschaltgrenze (ΔT) | 🔹💾 |
| `solar.collector_warning` | boolean | Warnindikator (Kollektor zu heiß) | ⚙️ |
| `solar.warn_active` | boolean | Schaltet die Warnlogik ein/aus | 🔹💾 |
| `solar.warn_temp` | number | Warnschwelle Kollektortemperatur (°C) | 🔹💾 |
| `solar.warn_speech` | boolean | Sprachausgabe bei Warnung aktivieren | 🔹💾 |

---

## 🧩 Control-Bereich (`control.*`)

| State | Typ | Beschreibung | Flags |
|--------|-----|--------------|--------|
| `control.season.active` | boolean | Poolsaison aktivieren/deaktivieren | 🔹💾 |
| `control.pump.backwash_start` | boolean | Rückspülung manuell starten | 🔹 |
| `control.pump.backwash_active` | boolean | Zeigt aktive Rückspülung | ⚙️ |
| `control.pump.backwash_duration` | number | Rückspüldauer (Minuten) | 🔹💾 |
| `control.pump.backwash_reminder_active` | boolean | Rückspülerinnerung aktivieren | 🔹💾 |
| `control.pump.backwash_interval_days` | number | Intervall für Rückspülerinnerung (Tage) | 🔹💾 |
| `control.pump.backwash_required` | boolean | Rückspülung erforderlich (automatisch gesetzt) | ⚙️ |
| `control.pump.backwash_last_date` | string | Letzte Rückspülung (Datum) | ⚙️ |
| `control.pump.notifications_enabled` | boolean | Benachrichtigungen aktivieren/deaktivieren | 🔹💾 |
| `control.pump.maintenance_active` | boolean | Wartungsmodus aktivieren | 🔹 |
| `control.energy.reset` | boolean | Verbrauchs-/Kostenwerte zurücksetzen | 🔹 |
| `control.circulation.mode` | string | Modus der Umwälzungsprüfung | 🔹💾 |
| `control.circulation.check_time` | string | Uhrzeit der Umwälzungsprüfung | 🔹💾 |
| `control.circulation.last_report` | string | Zeitstempel des letzten Reports | ⚙️ |

---

## 🗓️ Status-Bereich (`status.*`)

| State | Typ | Beschreibung | Flags |
|--------|-----|--------------|--------|
| `status.summary` | string | Textzusammenfassung (aktuelle Systemwerte) | ⚙️ |
| `status.overview_json` | string | JSON-Übersicht (Pumpe, Temperaturen, Laufzeiten) | ⚙️ |
| `status.last_summary_update` | string | Zeitstempel letzter Update | ⚙️ |
| `status.pump_last_start` | string | Letzter Pumpenstart (ISO-Zeitstempel) | ⚙️💾 |
| `status.pump_last_stop` | string | Letzter Pumpenstopp | ⚙️💾 |
| `status.pump_was_on_today` | boolean | Pumpe war heute aktiv | ⚙️💾 |
| `status.pump_today_count` | number | Pumpenstarts heute | ⚙️💾 |
| `status.system_ok` | boolean | Systemstatus OK | ⚙️ |
| `status.system_warning` | boolean | Warnung aktiv | ⚙️ |
| `status.system_warning_text` | string | Beschreibung der Systemwarnung | ⚙️ |
| `status.season_active` | boolean | Saisonstatus (aktiv/inaktiv) | 🔹💾 |

---

## 🔊 Sprachausgabe (`speech.*`)

| State | Typ | Beschreibung | Flags |
|--------|-----|--------------|--------|
| `speech.active` | boolean | Sprachausgabe aktivieren/deaktivieren | 🔹💾 |
| `speech.start_text` | string | Text bei Pumpenstart | 🔹 |
| `speech.end_text` | string | Text bei Pumpenstopp | 🔹 |
| `speech.queue` | string | interne Sprachwarteschlange | ⚙️ |
| `speech.last_text` | string | zuletzt gesprochener Text | ⚙️💾 |
| `speech.solar_active` | boolean | interne Kennung Solarsteuerung aktiv | ⚙️ |
| `speech.time_active` | boolean | interne Kennung Zeitsteuerung aktiv | ⚙️ |
| `speech.frost_active` | boolean | interne Kennung Frostschutz aktiv | ⚙️ |

---

## ⏱️ Laufzeit & Umwälzung (`runtime.*` / `circulation.*`)

| State | Typ | Beschreibung | Flags |
|--------|-----|--------------|--------|
| `runtime.total` | string | Gesamtlaufzeit (formatiert) | ⚙️💾 |
| `runtime.today` | string | Tageslaufzeit | ⚙️💾 |
| `runtime.start_count_today` | number | Pumpenstarts heute | ⚙️💾 |
| `runtime.current_session` | string | aktuelle Laufzeit seit Einschalten | ⚙️💾 |
| `runtime.season_total` | string | Laufzeit der aktuellen Saison | ⚙️💾 |
| `circulation.daily_total` | number | umgewälzte Menge heute (l) | ⚙️💾 |
| `circulation.daily_required` | number | erforderliche Tagesmenge (l) | ⚙️💾 |
| `circulation.daily_remaining` | number | verbleibende Tagesmenge (l) | ⚙️💾 |

---

## 🧠 Zusammenfassung

- **Benutzersteuerbare States** können in VIS, Blockly oder Skripten verwendet werden.  
- **Persistente States** behalten ihre Werte über Neustarts und Updates hinweg.  
- **Interne States** werden vom Adapter selbst gepflegt – Änderungen durch Benutzer führen zu Warnungen oder werden ignoriert.

---

➡️ **Weiter:** [Helper-System](Helper-System)
