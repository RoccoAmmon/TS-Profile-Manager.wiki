# 📋 Changelog

---

## 2.6 (2026-11-04)

Kompletter Relaunch: Die WPF-Version wird durch eine schnellere WinForms-Version
mit gleichem Design ersetzt (Datei weiterhin `TS-Profile-Manager.ps1`).

- **WinForms-Neubau** mit OwnerDraw-ListView, dunklem Header und alternierenden Zeilenfarben – optisch gleich zur WPF-Version, aber deutlich performanter
- **NEU: Alias-Spalte** (ganz links) – Benutzername aus dem Profilnamen abgeleitet: hinter `Profile_` und ohne Dateiendung (`Profile_Mustermann.VHDX` → `Mustermann`); falls der Ordner keine VHDX enthält, wird der Ordnernamen verwendet
- **NEU: Mehrfachauswahl** per Strg-/Shift-Klick; Statusleiste zeigt Anzahl, Gesamtgrösse und Namen; `Entf` löscht die Auswahl, Doppelklick öffnet den Explorer
- **NEU: Paralleles Laden** von Grösse/Zugriffsdatum über einen RunspacePool; Thread-Anzahl konfigurierbar über `$script:MaxLoadThreads` im Skriptanfang (Standard 10)
- **NEU: Dynamisch resizable Fenster** (Standard 1300×740, Minimum 1150×620) statt fester Grösse
- **Sortierung** nach Alias (Standard), Name, Grösse, Serverstatus oder letztem Zugriff
- **Suchfilter** prüft jetzt Name und Alias
- **CSV-Export** enthält die Alias-Spalte
- Performance-Optimierungen: Spaltenbreiten-Cache, gecachte Zeichenobjekte, DoubleBuffered-Liste, Debounce-Timer für die Statusleiste
- Konfigurationsdatei: `TSProfileManagerConfig.json` (ServerPairs, ShowSizes, ShowLastAccess)

## 1.0.1 (2026-07-02)

- Beispiel-Shares aus Konfigurationsdialog entfernt
- Konfiguration via „Konfiguration"-Button öffnet jetzt immer den Dialog
- „Ändern"-Button im Konfigurationsdialog zum Bearbeiten von Einträgen
- Fenster startet mit 80% Bildschirmgrösse
- Rechtsklick-Kontextmenü zum Löschen
- Pfad-Spalte zeigt jetzt tatsächliche UNC-Pfade statt Anzahl
- Filter-ComboBox in der Toolbar (alle/einzelne Freigabe)
- Konfigurations-Persistenz als JSON-Datei
- Datei umbenannt von `TS-Profile-Manager_2.0.ps1` zu `TS-Profile-Manager.ps1`

## 1.0.0 (2026-07-02)

- Kompletter Rewrite als WPF-Anwendung mit XAML
- Multi-Freigabe-Unterstützung (Profil + Replika, beliebig viele)
- Sortierbare DataGrid (Name, Grösse, Freigaben)
- Grössenberechnung rekursiv pro Profil
- Löschen mit Bestätigungsdialog von allen Freigaben
- CSV-Export
- Modernes, resizebares WPF-Design mit dunklem Header
- Gesamtgrösse pro Freigabe in der Übersicht
