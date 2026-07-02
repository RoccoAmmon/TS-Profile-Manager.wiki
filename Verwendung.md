# 🖥️ Verwendung

---

## 🖥️ Hauptansicht

Nach der Konfiguration öffnet sich die Hauptansicht mit folgenden Elementen:

| Bereich | Beschreibung |
|---------|-------------|
| **Kopfzeile** | Titel und Kurzbeschreibung |
| **Pfad-Info** | Listet alle konfigurierten Freigaben auf |
| **Share-Übersicht** | Zeigt die Gesamtgrösse pro Freigabe |
| **Toolbar** | Aktionen: Löschen, Aktualisieren, CSV-Export, Konfiguration, Beenden |
| **Filter** | Dropdown zur Auswahl einer einzelnen Freigabe |
| **DataGrid** | Tabellarische Ansicht aller Profile mit Name, Grösse und Fundort |
| **Statusleiste** | Anzahl Profile, Gesamtgrösse, aktiver Filter |

---

## 👤 Profile verwalten

### 🔀 Ansicht sortieren

Ein Klick auf eine **Spaltenüberschrift** sortiert die Tabelle auf- oder absteigend.

### 🔍 Nach Freigabe filtern

Über die **Filter-ComboBox** in der Toolbar kann die Ansicht auf Profile einer bestimmten Freigabe eingeschränkt werden.

### 🗑️ Profil löschen

Es gibt **drei Wege**, ein Profil zu löschen:

| Methode | Aktion |
|---------|--------|
| **Button** | Profil selektieren, dann auf **Profil löschen** klicken |
| **Doppelklick** | Auf ein Profil doppelklicken |
| **Rechtsklick** | Kontextmenü > **Profil löschen** |

> ⚠️ **Wichtig:** Nach Bestätigung wird das Profil von **allen** konfigurierten Freigaben gelöscht – **nicht rückgängig machbar**!

### 📤 CSV Export

Der Button **CSV exportieren** erstellt eine CSV-Datei mit allen aktuell angezeigten Profilen (Name, Grösse, Pfade). Der Speicherort kann im Dateidialog gewählt werden.

---

## ⌨️ Tastatur

| Taste | Aktion |
|-------|--------|
| `Löschen` | Selektiertes Profil löschen (via Kontextmenü) |
| `F5` | Ansicht aktualisieren |

---

## ⚙️ Verhalten

| Eigenschaft | Details |
|------------|---------|
| **Fenstergrösse** | Startet mit **80% Bildschirmgrösse**, frei skalierbar |
| **Mindestgrösse** | 700 × 500 Pixel |
| **Leistung** | Grössenberechnung kann bei vielen Profilen einige Minuten dauern – Fortschritt in Statusleiste |
