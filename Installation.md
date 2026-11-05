# 📦 Installation

---

## 🪟 Voraussetzungen

| Voraussetzung | Details |
|---------------|---------|
| **Betriebsschnittstelle** | Windows PowerShell **5.1** oder PowerShell **7+** |
| **.NET** | .NET Framework **4.5+** (für WinForms) |
| **Zugriff** | Lese-/Schreibzugriff auf die konfigurierten Netzwerkfreigaben |
| **Thread-Modell** | STA-Thread (Single-Threaded Apartment) |

> ⚠️ **PowerShell 7:** Desktop-PowerShell startet standardmässig mit STA. Unter PowerShell 7 ggf. den Parameter `-STA` verwenden.

## 🚀 Start

```powershell
.\TS-Profile-Manager.ps1
```

Beim **ersten Start** öffnet sich automatisch der [Konfigurationsdialog](Konfiguration). Nach dem Speichern werden die Freigaben bei jedem weiteren Start automatisch geladen.

## ⚙️ Parameter (optional)

| Parameter | Beschreibung | Standard |
|-----------|-------------|----------|
| `-ListViewFontName` | Schriftart der Profilliste | `Consolas` |
| `-ListViewFontSize` | Schriftgrösse in Punkt (7–20) | `10` |
| `-Server1` / `-Server2` | Hostnamen *(nur ohne Konfigurationsdatei)* | `servername` |
| `-ProfilesShare` / `-ReplicaShare` | Freigabenamen *(nur ohne Konfigurationsdatei)* | `profiles$` / `profilesreplica$` |

Beispiel:

```powershell
.\TS-Profile-Manager.ps1 -ListViewFontSize 12
```

## 📁 Dateien

| Datei | Zweck |
|-------|-------|
| `TS-Profile-Manager.ps1` | Das Skript selbst |
| `TSProfileManagerConfig.json` | Konfiguration (Freigaben, Schalter) – wird automatisch angelegt |
| `C:\ExchangeMigrationLog\TSProfileManager_yyyyMMdd.log` | Laufprotokoll |

## 🔄 Update

1. Neues Skript `TS-Profile-Manager.ps1` über das alte kopieren
2. `TSProfileManagerConfig.json` bleibt unverändert erhalten
3. Skript neu starten
