# 🚀 TS Profile Manager

> **Version 1.0.1** · PowerShell 5.1+ · .NET 4.5+ · WPF-GUI · MIT-Lizenz

---

## 📖 Übersicht

Der **TS Profile Manager** ermöglicht die zentrale Verwaltung von Benutzerprofilen auf Terminalservern über mehrere Netzwerkfreigaben hinweg. Die Anwendung ist als moderne **WPF-GUI** realisiert und bietet eine sortierbare, filterbare Ansicht aller Profile mit detaillierten Grösseninformationen.

## ⭐ Features

| # | Feature | Beschreibung |
|---|---------|-------------|
| 1 | **Multi-Freigabe** | Beliebig viele Profil- und Replika-Freigaben gleichzeitig verwalten |
| 2 | **Sortierbares DataGrid** | Nach Name, Grösse oder Anzahl Freigaben sortieren |
| 3 | **Filter** | Profile nach einzelner Freigabe filtern |
| 4 | **Grössenberechnung** | Rekursive Ermittlung der tatsächlichen Profilgrösse |
| 5 | **Löschen** | Profile von allen Freigaben mit Bestätigungsdialog entfernen |
| 6 | **CSV-Export** | Übersicht als CSV-Datei exportieren |
| 7 | **Konfigurations-Persistenz** | Freigaben werden als JSON gespeichert und automatisch geladen |

## ⚡ Schnellstart

```powershell
.\TS-Profile-Manager.ps1
```

> 💡 Beim ersten Start öffnet sich der Konfigurationsdialog. Nach Eingabe der Freigaben wird die Konfiguration automatisch gespeichert.

## 📚 Weiterführende Seiten

| Seite | Beschreibung |
|-------|-------------|
| [Konfiguration](Konfiguration) | Server/Freigaben einrichten, JSON-Datei |
| [Verwendung](Verwendung) | Hauptansicht, löschen, filtern, exportieren |
| [Changelog](CHANGELOG) | Versionshistorie |
