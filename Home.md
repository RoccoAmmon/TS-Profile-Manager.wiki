<div align="center">
  <h1> <img src="https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?logo=powershell&logoColor=white" alt="PS"> TS Profile Manager <img src="https://img.shields.io/badge/Version-1.0.1-FF6F00" alt="Version"></h1>
  <p><b>Moderne WPF-GUI zur Verwaltung von Terminalserver-Profilen auf mehreren Freigaben</b></p>
  <p>
    <img src="https://img.shields.io/badge/.NET-Framework%204.5%2B-512BD4?logo=dotnet&logoColor=white" alt=".NET">
    <img src="https://img.shields.io/badge/WPF-GUI-00C853?logo=windows&logoColor=white" alt="WPF">
    <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
  </p>
</div>

---

## <img src="https://img.shields.io/badge/-%C3%9Cbersicht-2D3E50?color=2D3E50" alt="Übersicht">

Der **TS Profile Manager** ermöglicht die zentrale Verwaltung von Benutzerprofilen auf Terminalservern über mehrere Netzwerkfreigaben hinweg. Die Anwendung ist als moderne **WPF-GUI** realisiert und bietet eine sortierbare, filterbare Ansicht aller Profile mit detaillierten Grösseninformationen.

## <img src="https://img.shields.io/badge/-Features-2980B9?color=2980B9" alt="Features">

|  | Feature | Beschreibung |
|--|---------|-------------|
| <img src="https://img.shields.io/badge/-1-27AE60" alt="1"> | **Multi-Freigabe** | Beliebig viele Profil- und Replika-Freigaben gleichzeitig verwalten |
| <img src="https://img.shields.io/badge/-2-2980B9" alt="2"> | **Sortierbare DataGrid** | Nach Name, Grösse oder Anzahl Freigaben sortieren |
| <img src="https://img.shields.io/badge/-3-8E44AD" alt="3"> | **Filter** | Profile nach einzelner Freigabe filtern |
| <img src="https://img.shields.io/badge/-4-E67E22" alt="4"> | **Grössenberechnung** | Rekursive Ermittlung der tatsächlichen Profilgrösse |
| <img src="https://img.shields.io/badge/-5-C0392B" alt="5"> | **Löschen** | Profile von allen Freigaben mit Bestätigungsdialog entfernen |
| <img src="https://img.shields.io/badge/-6-16A085" alt="6"> | **CSV-Export** | Übersicht als CSV-Datei exportieren |
| <img src="https://img.shields.io/badge/-7-2C3E50" alt="7"> | **Konfigurations-Persistenz** | Freigaben werden als JSON gespeichert und automatisch geladen |

## <img src="https://img.shields.io/badge/-Schnellstart-E67E22?color=E67E22" alt="Schnellstart">

```powershell
.\TS-Profile-Manager.ps1
```

> <img src="https://img.shields.io/badge/-Info-3498DB?color=3498DB" alt="i"> Beim ersten Start öffnet sich der Konfigurationsdialog. Nach Eingabe der Freigaben wird die Konfiguration automatisch gespeichert.

## <img src="https://img.shields.io/badge/-Weiterf%C3%BChrende%20Seiten-95A5A6?color=95A5A6" alt="Pages">

| Seite | Beschreibung |
|-------|-------------|
| <img src="https://img.shields.io/badge/-Konfiguration-34495E?color=34495E" alt="Config"> [Konfiguration](Konfiguration) | Server/Freigaben einrichten, JSON-Datei |
| <img src="https://img.shields.io/badge/-Verwendung-2980B9?color=2980B9" alt="Usage"> [Verwendung](Verwendung) | Hauptansicht, löschen, filtern, exportieren |
| <img src="https://img.shields.io/badge/-Changelog-27AE60?color=27AE60" alt="Changelog"> [Changelog](CHANGELOG) | Versionshistorie |
