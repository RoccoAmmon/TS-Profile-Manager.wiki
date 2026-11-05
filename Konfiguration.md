# ⚙️ Konfiguration

> Freigaben verwalten · JSON-Persistenz · Schalter

---

## 🪟 Konfigurationsdialog

Der Konfigurationsdialog wird beim **ersten Start** automatisch geöffnet. Über den Button **Konfiguration** in der Hauptansicht kann er jederzeit erneut aufgerufen werden.

Er besteht aus zwei Bereichen:

| Bereich | Beschreibung |
|---------|-------------|
| **Profil-Freigaben (Primär)** | Primäre Profilfreigaben, auf denen die Benutzerprofile liegen |
| **Profilreplika-Freigaben (Sekundär)** | Replika-Freigaben, falls vorhanden |

## 🖱️ Bedienung

| Schritt | Aktion |
|---------|--------|
| 1 | **Server** und **Freigabe** in die Textfelder eingeben |
| 2 | Auf **Hinzufügen** klicken – Eintrag erscheint in der Liste |
| 3 | Mit **Ändern** einen Eintrag in die Textfelder laden und bearbeiten |
| 4 | Mit **Entfernen** einen selektierten Eintrag löschen |
| 5 | Mit **OK** bestätigen – Konfiguration wird als JSON gespeichert |

## 📝 Server / Freigabe Format

```
Server:    sv-fileserver01
Freigabe:  profiles$
```

Daraus wird automatisch `\\sv-fileserver01\profiles$` generiert.

## 📄 Konfigurationsdatei

Die gespeicherte Konfiguration liegt als **`TSProfileManagerConfig.json`** im selben Verzeichnis wie das Skript. Die Datei wird beim Start automatisch geladen; fehlt sie, wird sie mit Standardwerten neu angelegt.

```json
{
    "ServerPairs": [
        {
            "Name": "Produktion",
            "ProfilePath1": "\\\\srv-prod01\\profiles$",
            "ProfilePath2": "\\\\srv-prod02\\profilesreplica$"
        },
        {
            "Name": "Test",
            "ProfilePath1": "\\\\srv-test01\\testprofiles$",
            "ProfilePath2": "\\\\srv-test02\\testprofilesreplica$"
        }
    ],
    "ShowSizes": true,
    "ShowLastAccess": true
}
```

| Feld | Typ | Beschreibung |
|------|-----|-------------|
| `ServerPairs[].Name` | String | Beschriftung des Buttons in der GUI (z.B. „Produktion") |
| `ServerPairs[].ProfilePath1` | String | UNC-Pfad der Primärfreigabe |
| `ServerPairs[].ProfilePath2` | String | UNC-Pfad der Replikatfreigabe |
| `ShowSizes` | Boolean | Grössenberechnung ein-/ausschalten (entspricht Schalter „Grössen: AN/AUS") |
| `ShowLastAccess` | Boolean | Spalte „Letzter Zugriff" ein-/ausschalten (entspricht Schalter „Letzter Zugriff: AN/AUS") |

> 💡 **Mehrere Freigabepaare:** Einträge in `ServerPairs` erzeugen je einen Button in der GUI. Der Klick wechselt zum jeweiligen Paar, das aktive Paar ist blau markiert.

> ⚠️ Die Konfigurationsdatei wird bei jeder Änderung im Dialog **überschrieben** – eigene manuelle Änderungen bitte vorher sichern.

## 🔀 Altes Format

Das ältere Format mit einzelnen `ProfilePath1`/`ProfilePath2`-Einträgen wird weiterhin unterstützt und beim Laden automatisch migriert.
