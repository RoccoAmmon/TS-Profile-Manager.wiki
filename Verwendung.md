# 🖥️ Verwendung

---

## 🖥️ Hauptansicht

| Bereich | Beschreibung |
|---------|-------------|
| **Kopfzeile** | Titel und Kurzbeschreibung |
| **Pfad-Info** | Die beiden aktuell konfigurierten UNC-Pfade (Monospace) |
| **Freigabe-Buttons** | Ein Button pro ServerPair – Klick wechselt das Paar (aktiv = blau) |
| **Schalter** | `Grössen: AN/AUS`, `Letzter Zugriff: AN/AUS`, `Aa Schriftart` |
| **Toolbar** | Aktionen: Profil löschen, Aktualisieren, CSV exportieren, Im Explorer öffnen, Konfiguration, Beenden |
| **Filter** | Echtzeit-Suche in Name und Alias + `X Löschen`-Button |
| **Tabelle** | 6 Spalten: **Alias**, **Name**, **Grösse**, **Server 1**, **Server 2**, **Letzter Zugriff** |
| **Statusleiste** | Anzahl der geladenen Profile, Gesamtgrösse bzw. Details der Auswahl |

## 🏷️ Spalten

| Spalte | Inhalt | Ausrichtung |
|--------|--------|-------------|
| **Alias** | Aus dem Profilnamen abgeleiteter Benutzername, siehe [Alias-Spalte](Alias) | links |
| **Name** | Profilordner (Ordnername) | links |
| **Grösse** | Gesamtgrösse = Maximum beider Server | rechts |
| **Server 1** | `[OK] Vorhanden` (grün) / `[X] Fehlt` (rot) | zentriert |
| **Server 2** | `[OK] Vorhanden` (grün) / `[X] Fehlt` (rot) | zentriert |
| **Letzter Zugriff** | Neuester Zugriff beider Server | zentriert |

## 🔀 Sortieren

Ein Klick auf eine **Spaltenüberschrift** sortiert die Tabelle auf-/absteigend (Pfeil als Indikator). Standard: **Alias aufsteigend**. Sortierbar nach Alias, Name, Grösse, Serverstatus und letztem Zugriff.

## 🔍 Suchen

Eingabe im **Filter**-Feld filtert die Liste **live** – gesucht wird sowohl im **Namen** als auch im **Alias**. `X Löschen` setzt den Filter zurück.

## 👤 Mehrfachauswahl

| Aktion | Ergebnis |
|--------|----------|
| **Klick** | Einzelne Zeile markieren |
| **Strg + Klick** | Zeile zur Auswahl hinzufügen/entfernen |
| **Shift + Klick** | Bereich auswählen |
| **Statusleiste** | Zeigt Anzahl, Gesamtgrösse und Namen der Auswahl |
| **Entf** | Markierte Profile löschen |
| **Doppelklick** | Explorer für das Profil öffnen |

> Bei vielen Profilen wird die Statusleiste per Debounce-Timer (200 ms) aktualisiert – die Auswahl bleibt auch bei 1200+ Profilen flüssig.

## 🗑️ Profil(e) löschen

1. Profil(e) markieren (siehe Mehrfachauswahl)
2. Button **Profil löschen** oder Taste `Entf`
3. Bestätigungsdialog bestätigen

> ⚠️ **Wichtig:** Das Profil wird von **beiden** Servern des aktiven Paares gelöscht – **nicht rückgängig machbar**!

## 📤 CSV-Export

Der Button **CSV exportieren** speichert alle Profile als CSV (Trennzeichen `;`, UTF-8) mit den Spalten: **Alias**, Name, Grösse, Server1, Server2, Bytes, LetzterZugriff.

## 📂 Explorer öffnen

Button **Im Explorer öffnen** (oder Doppelklick) öffnet den Profilordner auf Server 1, falls vorhanden, sonst auf Server 2.

## 🔤 Schriftart

Button **Aa Schriftart** öffnet einen Schriftart-Dialog für die Profilliste (Schriftart und Grösse). Die Einstellung gilt bis zum nächsten Start.

## ⌨️ Tastatur

| Taste | Aktion |
|-------|--------|
| `Entf` | Markierte Profile löschen |
| Doppelklick | Explorer öffnen |

## ⚙️ Fenster

| Eigenschaft | Details |
|-------------|---------|
| **Startgrösse** | 1300 × 740 Pixel |
| **Mindestgrösse** | 1150 × 620 Pixel |
| **Skalierung** | Frei resizable, Spalten und Buttons passen sich dynamisch an |
