# ⚙️ Konfiguration

> WPF-Dialog · JSON-Persistenz

---

## 🪟 Konfigurationsdialog

Der Konfigurationsdialog wird beim **ersten Start** automatisch geöffnet. Über den Button **Konfiguration** in der Hauptansicht kann er jederzeit erneut aufgerufen werden.

---

## 📂 Freigaben verwalten

| Bereich | Beschreibung |
|---------|-------------|
| **Profil-Freigaben (Primär)** | Primäre Profilfreigaben, auf denen die Benutzerprofile liegen |
| **Profilreplika-Freigaben (Sekundär)** | Replika-Freigaben falls vorhanden |

---

## 🖱️ Bedienung

| Schritt | Aktion |
|---------|--------|
| 1 | **Server** und **Freigabe** in die Textfelder eingeben |
| 2 | Auf **Hinzufügen** klicken – Eintrag erscheint in der Liste |
| 3 | Mit **Entfernen** wird ein selektierter Eintrag gelöscht |
| 4 | Mit **Ändern** Eintrag in Textfelder laden und bearbeiten |
| 5 | Mit **OK** bestätigen – Konfiguration wird als JSON gespeichert |

---

## 📝 Server / Freigabe Format

```
Server:   sv-fileserver01
Freigabe: profiles$
```

Daraus wird automatisch `\\sv-fileserver01\profiles$` generiert.

---

## 📄 Konfigurationsdatei

Die gespeicherte Konfiguration liegt als **`TS-Profile-Manager.config.json`** im selben Verzeichnis wie das Skript.

```json
{
  "ProfilePaths": ["\\\\server\\profiles$"],
  "ReplicaPaths": ["\\\\server\\replicas$"]
}
```

> 💡 Die Datei wird **automatisch geladen und geschrieben**.
