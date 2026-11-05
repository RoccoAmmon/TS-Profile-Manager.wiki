# 🚀 TS Profile Manager

> **Version 2.6** · PowerShell 5.1+ · .NET 4.5+ · WinForms-GUI · MIT-Lizenz

---

## 📖 Übersicht

Der **TS Profile Manager** ermöglicht die zentrale Verwaltung von Benutzerprofilen auf Terminalservern über mehrere Netzwerkfreigaben hinweg. Die Version 2.6 ist als performante **WinForms-GUI** mit dem Design der früheren WPF-Version realisiert und bietet eine sortierbare, filterbare Ansicht aller Profile mit **Alias-Spalte**, **Mehrfachauswahl** und **parallelelem Laden** von Grösse und Zugriffsdatum.

## ⭐ Features

| # | Feature | Beschreibung |
|---|---------|-------------|
| 1 | **Alias-Spalte** | Benutzername direkt aus dem Profilnamen abgeleitet (z.B. `Profile_Mustermann.VHDX` → `Mustermann`) |
| 2 | **Multi-Freigabe** | Beliebig viele Profil- und Replika-Freigaben (ServerPairs) gleichzeitig verwalten |
| 3 | **Mehrfachauswahl** | Mehrere Profile per Strg-/Shift-Klick markieren; Statusleiste zeigt Anzahl, Gesamtgrösse und Namen |
| 4 | **Paralleles Laden** | Grösse und Zugriffsdatum aller Profile werden parallel abgerufen (Standard: 10 Threads) |
| 5 | **Sortierbare Spalten** | Nach Alias, Name, Grösse, Serverstatus oder letztem Zugriff sortieren |
| 6 | **Echtzeit-Suchfilter** | Suche in Name und Alias, Live-Filterung bei der Eingabe |
| 7 | **Grössenberechnung** | Ermittlung der tatsächlichen Profilgrösse (Schalter AN/AUS) |
| 8 | **Letzter Zugriff** | Spalte mit Zugriffsdatum (Schalter AN/AUS) |
| 9 | **Löschen** | Einzelne oder mehrere Profile von allen Freigaben mit Bestätigungsdialog entfernen |
| 10 | **CSV-Export** | Übersicht inkl. Alias als CSV-Datei exportieren |
| 11 | **Konfigurations-Persistenz** | Freigaben werden als JSON gespeichert und automatisch geladen |
| 12 | **Dynamisches Design** | Fenster frei skalierbar (Minimum 1150 × 620, Standard 1300 × 740) |
| 13 | **Schriftart** | Schriftart und -grösse der Liste per Dialog änderbar |

## ⚡ Schnellstart

```powershell
.\TS-Profile-Manager.ps1
```

> 💡 Beim ersten Start öffnet sich der Konfigurationsdialog. Nach Eingabe der Freigaben wird die Konfiguration automatisch gespeichert.

**Optional mit Parametern:**

```powershell
.\TS-Profile-Manager.ps1 -ListViewFontName "Courier New" -ListViewFontSize 12
```

## 📚 Weiterführende Seiten

| Seite | Beschreibung |
|-------|-------------|
| [Installation](Installation) | Voraussetzungen, Start, Parameter |
| [Konfiguration](Konfiguration) | Server/Freigaben einrichten, JSON-Datei |
| [Verwendung](Verwendung) | Hauptansicht, Sortierung, Suche, Löschen, Export |
| [Alias-Spalte](Alias) | Wie der Benutzername aus dem Profilnamen abgeleitet wird |
| [Performance](Performance) | Paralleles Laden, Threads, Tipps für grosse Freigaben |
| [FAQ](FAQ) | Häufige Fragen und Fehlerbehebung |
| [Changelog](Changelog) | Versionshistorie |
