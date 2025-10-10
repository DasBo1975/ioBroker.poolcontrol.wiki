# ⚙️ Installation & Update

Diese Anleitung beschreibt die Installation, das Update und die Aktualisierung des **ioBroker.PoolControl**-Adapters.

---

## 🧩 Voraussetzungen

Bevor du den Adapter installierst, stelle bitte sicher, dass dein System folgende Anforderungen erfüllt:

| Voraussetzung | Beschreibung |
|----------------|---------------|
| **ioBroker-Version** | mind. v5.0 |
| **Node.js-Version** | mind. v20 |
| **Betriebssystem** | Linux, Windows oder Proxmox-Container (empfohlen: Ubuntu 22.04+ oder Debian 12) |
| **Adapter-Core** | `@iobroker/adapter-core` >= 3.3.2 |

---

## 🚀 Installation

1. Öffne den ioBroker-Admin.
2. Wechsle in den Reiter **„Adapter“**.
3. Klicke oben auf das **GitHub-Symbol (Erweiterter Modus)**.
4. Füge in das Feld die Repository-URL ein:

https://github.com/DasBo1975/ioBroker.poolcontrol


5. Klicke auf **„Installieren“**.  
ioBroker lädt nun die aktuelle Version direkt aus GitHub.

6. Nach der Installation erscheint der Adapter in der Liste.  
Lege eine neue Instanz an (z. B. `poolcontrol.0`).

---

## 🔁 Update aus GitHub

Wenn du bereits eine Instanz hast und nur die Dateien aktualisieren möchtest:

1. **Nicht löschen!**  
Lösche **keine bestehende Instanz**, sonst gehen alle States verloren.

2. Öffne wieder den Adapter-Bereich → GitHub-Symbol → gleiche URL einfügen.

3. Klicke auf **„Installieren“** → ioBroker erkennt automatisch ein Update.

4. Der Adaptercode wird ersetzt, deine Konfiguration und alle **persistenten States** bleiben erhalten.

💡 *Beispiel:*  
- `pump.mode`  
- `solar.warn_active`  
- `status.season_active`  
- `control.*`-Einstellungen  
bleiben nach Updates erhalten.

---

## ⚠️ Neuinstallation (kompletter Reset)

Wenn du den Adapter komplett neu installierst (z. B. weil du die Instanz löschst):

- ioBroker löscht den gesamten Objektbaum (`poolcontrol.0.*`)  
- Alle States und gespeicherten Werte gehen verloren.  
- Persistenz greift erst wieder **nach der Neuerstellung** der States.

**Empfehlung:**  
Wenn du neu installieren musst, sichere vorher deine wichtigsten Werte über **Objekt-Export** oder **VIS-Backup**.

---

## 🧱 Nach der Installation

Nach dem ersten Start:
1. Öffne die Instanzkonfiguration.  
2. Prüfe die Pfade zu deinen Sensoren (Temperatur, Pumpen-ID etc.).  
3. Stelle sicher, dass die Werte ausgelesen werden.  
4. Prüfe im Log, ob alle Helper erfolgreich gestartet wurden.  
→ Meldung: `[poolcontrol] Adapter gestartet`  

---

## 🧰 Nützliche Hinweise

- Du kannst jederzeit zwischen GitHub-Versionen wechseln (z. B. Branches oder ältere Releases).
- Nach großen Updates empfiehlt es sich, einmal `npm rebuild` oder `iobroker rebuild poolcontrol` auszuführen.
- Wenn du eine Fehlermeldung wie  
`Read-only state ... written without ack` siehst, bitte Update aus GitHub durchführen – der MigrationHelper korrigiert Schreibrechte automatisch.

---

➡️ **Weiter:** [Konfiguration](Konfiguration)
