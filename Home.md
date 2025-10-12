# 🏊 ioBroker.PoolControl

**PoolControl** ist ein ioBroker-Adapter zur intelligenten Steuerung und Überwachung von Poolanlagen.  
Er vereint Pumpen-, Solar-, Wartungs- und Sprachfunktionen in einem einzigen System – vollständig automatisierbar und VIS-fähig.

---

## 🚀 Hauptfunktionen

- **Pumpensteuerung**  
  Automatik-, Zeit- oder manueller Betrieb mit Vorrangsteuerung.

- **Solarsteuerung**  
  Temperaturdifferenzregelung mit Warnschwelle, Sprachausgabe und Sicherheitsabschaltung.

- **Rückspül- und Wartungsfunktionen**  
  Manuelle oder automatische Rückspülung inkl. Erinnerung und Laufzeitüberwachung.

- **Saisonsteuerung & Frostschutz**  
  Automatische Aktivierung/Deaktivierung der Systeme je nach Saison.

- **Sprachausgaben & Benachrichtigungen**  
  Text-to-Speech-Ausgaben, Telegram- oder E-Mail-Meldungen mit Prioritätslogik.

- **Status- und Statistiksystem**  
  Zusammenfassung aller Betriebswerte, Pumpenstarts, Laufzeiten und Umwälzungen.

---

## 🧱 Aufbau

Der Adapter besteht aus mehreren Modulen (Helpern), die jeweils einen bestimmten Aufgabenbereich abdecken:

| Helper | Aufgabe |
|--------|----------|
| **pumpHelper** | Schaltet und überwacht die Poolpumpe |
| **solarHelper** | Steuert die Solarerwärmung basierend auf Temperaturdifferenzen |
| **controlHelper** | Handhabt manuelle Steuerungen, Rückspülung, Wartungsmodus |
| **statusHelper** | Erstellt Text- und JSON-Übersichten zum aktuellen Systemzustand |
| **speechHelper / speechTextHelper** | Kümmert sich um Sprach- und Textmeldungen |
| **runtimeHelper** | Berechnet Laufzeiten und Tagesumwälzungen |
| **frostHelper** | Aktiviert Frostschutz bei niedrigen Temperaturen |

---

## ⚙️ Weitere Dokumentation

Die detaillierte Beschreibung des Adapters findest du in den folgenden Kapiteln:

- 📦 [Installation & Update](Installation)  
  → Voraussetzungen, Installation aus GitHub, Unterschiede zwischen Update und Neuinstallation.

- 🧾 [Konfiguration](Konfiguration)  
  → Erklärung aller Adapter-Einstellungen aus der `jsonConfig.json`.

- 📊 [Datenpunkte & Logik](Datenpunkte)  
  → Vollständige Übersicht aller States – mit Typ, Rolle, Persistenz und Zweck.

- 🧩 [Helper-System](Helper-System)  
  → Technischer Überblick über alle Helper und wie sie zusammenarbeiten.

- 📆 [Roadmap & FAQ](Roadmap)  
  → Geplante Funktionen, häufige Fragen und bekannte Probleme.

---

---

## 📚 Inhaltsübersicht

Hier findest du eine Übersicht der wichtigsten Themen und Unterseiten des PoolControl-Wikis.

### ⚙️ Konfiguration
- [Instanz-Konfiguration](Instanz-Konfiguration)
- [Allgemeine Einstellungen](Allgemeine-Einstellungen)
- [Pumpen-Einstellungen](Pumpen-Einstellungen)
- [Temperatur- & Solarsteuerung](Temperatur-und-Solarsteuerung)

### 🧩 Helper-Module
- [temperatureHelper](temperatureHelper)
- [runtimeHelper](runtimeHelper)
- [pumpHelper – Basissteuerung](pumpHelper)
- [Pumpen-Live & Lernsystem (ab Version 0.3.0)](Pumpen%E2%80%90Live-&-Lernsystem-(ab-Version-0.3.0))
- [solarHelper](solarHelper)
- [frostHelper](frostHelper)
- [controlHelper](controlHelper)
- [speechHelper & speechTextHelper](speechHelper)
- [statusHelper](statusHelper)
- [migrationHelper](migrationHelper)

### 📊 Datenpunkte & States
- [Allgemeine States](generalStates)
- [Pumpen-States](pumpStates)
- [Temperatur-States](temperatureStates)
- [Solar-States](solarStates)
- [Runtime-States](runtimeStates)
- [Status-States](statusStates)

### 🧠 Erweiterte Systeme
- [Pumpen-Live & Lernsystem (ab Version 0.3.0)](Pumpen-Live-&-Lernsystem-(ab-Version-0.3.0))
- [Statistik- und Diagnose-Module (in Entwicklung)](Geplant-Statistik-und-Diagnose)

### 🕓 Versionen & Änderungen
- [Changelog & Versionsübersicht](Changelog)


## 💬 Mitwirken & Feedback

Fehler, Ideen oder Vorschläge sind jederzeit willkommen!  
→ Erstelle einfach ein [Issue im GitHub-Repository](https://github.com/DasBo1975/ioBroker.poolcontrol/issues).

---

**Autor:** [@DasBo1975](https://github.com/DasBo1975)  
**Lizenz:** MIT  
**Status:** Aktiv in Entwicklung (aktuell Version 0.2.x → 0.3.0 in Arbeit)

