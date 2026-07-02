# Verwendung

## Hauptansicht

Nach der Konfiguration öffnet sich die Hauptansicht mit folgenden Elementen:

| Bereich | Beschreibung |
|---------|-------------|
| **Kopfzeile** | Titel und Kurzbeschreibung |
| **Pfad-Info** | Listet alle konfigurierten Freigaben auf |
| **Share-Übersicht** | Zeigt die Gesamtgrösse pro Freigabe |
| **Toolbar** | Aktionen: Löschen, Aktualisieren, CSV-Export, Konfiguration, Beenden |
| **Filter** | Dropdown zur Auswahl einer einzelnen Freigabe |
| **DataGrid** | Tabellarische Ansicht aller Profile mit Name, Grösse und Fundort |
| **Statusleiste** | Unten: Anzahl Profile, Gesamtgrösse, aktiver Filter |

## Profile verwalten

### Ansicht sortieren
Ein Klick auf eine Spaltenüberschrift sortiert die Tabelle auf- oder absteigend.

### Nach Freigabe filtern
Über die Filter-ComboBox in der Toolbar kann die Ansicht auf Profile einer bestimmten Freigabe eingeschränkt werden.

### Profil löschen

Es gibt drei Wege:

1. **Button** – Profil in der Tabelle selektieren, dann auf **Profil löschen** klicken
2. **Doppelklick** – Auf ein Profil in der Tabelle doppelklicken
3. **Rechtsklick** – Mit der rechten Maustaste auf ein Profil klicken und **Profil löschen** im Kontextmenü wählen

Nach Bestätigung wird das Profil von **allen** konfigurierten Freigaben gelöscht.

### CSV-Export

Der Button **CSV exportieren** erstellt eine CSV-Datei mit allen aktuell angezeigten Profilen (Name, Grösse, Pfade). Der Speicherort kann im Dateidialog gewählt werden.

## Tastatur

| Taste | Aktion |
|-------|--------|
| `Löschen`-Taste | Selektiertes Profil löschen (via Kontextmenü) |
| `F5` | Ansicht aktualisieren |

## Verhalten

- Das Fenster startet mit **80% der Bildschirmgrösse** und ist frei skalierbar
- Die Mindestgrösse beträgt 700x500 Pixel
- Die Grössenberechnung kann bei vielen Profilen einige Minuten dauern – der Fortschritt wird in der Statusleiste angezeigt
