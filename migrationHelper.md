🧩 migrationHelper  
Der **migrationHelper** führt bei jedem Adapterstart einmalig Prüfungen und kleinere Korrekturen an bestehenden Objekten durch.  
Er sorgt dafür, dass ältere Installationen automatisch an neue Strukturen angepasst werden, ohne dass Benutzer manuell eingreifen müssen.

---

⚙️ Aufgabenübersicht  
Funktion | Beschreibung  
:-- | :--  
Prüfung vorhandener States | Liest Objektdefinitionen und erkennt veraltete Einstellungen  
Schreibrechte korrigieren | Setzt z. B. `speech.queue` auf `write:true`, um Warnungen zu vermeiden  
Persist-Flags ergänzen | Fügt fehlende `persist:true`-Einträge (z. B. bei `solar.warn_active`) hinzu  
Zukünftige Migrationen | Platz für weitere automatische Anpassungen (z. B. State-Cleanup oder Typänderungen)

---

💡 Funktionsweise  
- Wird **nur beim Adapterstart** ausgeführt.  
- Führt die Migrationsroutinen **nacheinander und sicher** aus.  
- Protokolliert Änderungen im Log (`info`/`debug`/`warn`).  
- Beendet sich selbstständig nach Abschluss aller Prüfungen.

---

📘 Besonderheiten  
- Keine Steuerungslogik – rein organisatorisches Hilfsmodul.  
- Verändert keine Werte, sondern nur State-Eigenschaften.  
- Stellt sicher, dass der Adapter auch nach Updates stabil bleibt.

---

Zuletzt aktualisiert: 12. Oktober 2025  
Adapter-Version: 0.3.0
