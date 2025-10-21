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

## ⚙️ Pumpenmodi & Steuerlogik

Die PoolControl-Pumpe kennt vier Betriebsarten: **Automatik**, **Manuell**, **Aus** und **Zeit**.  
Jeder Modus hat eine eigene Logik und Priorität, um ein sicheres und energieeffizientes Verhalten zu gewährleisten.

### **Automatikmodus**
Standardbetrieb des Adapters.  
Die Pumpe wird automatisch von den aktiven Helfern (z. B. Solar, Frost) gesteuert.  
Temperaturdifferenzen und Schutzbedingungen werden berücksichtigt.  
Ziel: normaler, vollautomatischer Poolbetrieb.

### **Manueller Modus**
Dient nicht zum Dauerbetrieb, sondern als Vorbereitung für Wartung oder Rückspülung.  
Wird die Pumpe nur manuell eingeschaltet, ohne dass eine Wartung aktiv ist,  
schaltet sie sich nach kurzer Zeit automatisch wieder ab – ein Schutzmechanismus gegen unbeabsichtigten Dauerlauf.

**Richtige Reihenfolge:**
1. Pumpenmodus auf *Manuell* stellen (`pump.mode = manual`)  
2. Wartungsmodus aktivieren (`control.pump.maintenance_active = true`)  
3. Pumpe manuell einschalten (`pump.pump_switch = true`)  
   → Die Pumpe läuft nun stabil weiter, bis sie wieder manuell ausgeschaltet wird (`pump.pump_switch = false`).  
   → Im Status erscheint: `EIN (controlHelper: Wartung)`.

### **Wartungsmodus**
Deaktiviert die Automatikfunktionen, damit die Pumpe gezielt für Tests, Inspektionen oder Reinigungen laufen kann.  
Solar-, Frost- und Zeithelfer sind in diesem Zustand inaktiv.  
Der Pumpenschalter (`pump.pump_switch`) wird **von Hand** ein- und ausgeschaltet.

### **Zeitmodus (Time Helper)**
Dieser Modus nutzt ausschließlich die in der **Zeitsteuerung** hinterlegten Zeitfenster  
(`time1_*`, `time2_*`, `time3_*` inkl. Wochentage).  
Er ist **nur aktiv**, wenn `pump.mode = time` gesetzt ist.  
Innerhalb der aktiven Zeitfenster schaltet der **Time Helper** die Pumpe **ein**, außerhalb **aus**.  
Wenn der Wartungsmodus aktiv ist, hat dieser stets Vorrang.

### **Rückspülung**
Kann unabhängig vom Wartungsmodus gestartet werden, empfohlen jedoch im *Manuell-Modus*.  
Beim Drücken des Buttons **„Rückspülung starten“** (`control.pump.backwash_start = true`)  
wird die Pumpe automatisch in den passenden Modus versetzt, führt die Rückspülung aus  
und schaltet sich nach Ablauf der eingestellten Dauer selbstständig wieder ab.

### **Analyse & Lernsystem**
Erfasst während des Betriebs Leistungs- und Durchflusswerte,  
lernt daraus den Normalbereich und bewertet aktuelle Abweichungen.  
Die Analyse beeinflusst die Pumpensteuerung nicht direkt,  
liefert aber Statusmeldungen wie „Pumpe läuft im Normalbereich“ oder „Pumpe außerhalb des Normalbereichs“.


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

- [Statistik- und Diagnose-Module (in Entwicklung)](Geplant-Statistik-und-Diagnose)

### 🕓 Versionen & Änderungen
- 📦 **[Changelog & Versionsübersicht](https://github.com/DasBo1975/ioBroker.poolcontrol/blob/main/CHANGELOG.md)**



## 💬 Mitwirken & Feedback

Fehler, Ideen oder Vorschläge sind jederzeit willkommen!  
→ Erstelle einfach ein [Issue im GitHub-Repository](https://github.com/DasBo1975/ioBroker.poolcontrol/issues).

---

**Autor:** [@DasBo1975](https://github.com/DasBo1975)  
**Lizenz:** MIT  
**Status:** Aktiv in Entwicklung (aktuell Version 0.2.x → 0.3.0 in Arbeit)

