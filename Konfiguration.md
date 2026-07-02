<p align="center">
  <img src="https://img.shields.io/badge/Konfiguration-34495E?style=for-the-badge" alt="Konfiguration">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/WPF-Dialog-00C853?logo=windows&logoColor=white" alt="WPF">
  <img src="https://img.shields.io/badge/JSON-Persistenz-512BD4?logo=json&logoColor=white" alt="JSON">
</p>

---

## <img src="https://img.shields.io/badge/Konfigurationsdialog-2980B9" alt="Dialog">

Der Konfigurationsdialog wird beim **ersten Start** automatisch geöffnet. Über den Button **Konfiguration** in der Hauptansicht kann er jederzeit erneut aufgerufen werden.

---

## <img src="https://img.shields.io/badge/Freigaben%20verwalten-27AE60" alt="Shares">

| Bereich | Beschreibung |
|---------|-------------|
| **Profil-Freigaben (Primär)** | Primäre Profilfreigaben, auf denen die Benutzerprofile liegen |
| **Profilreplika-Freigaben (Sekundär)** | Replika-Freigaben falls vorhanden |

---

## <img src="https://img.shields.io/badge/Bedienung-E67E22" alt="Usage">

| Schritt | Aktion |
|---------|--------|
| 1 | **Server** und **Freigabe** in die Textfelder eingeben |
| 2 | Auf **Hinzufügen** klicken – Eintrag erscheint in der Liste |
| 3 | Mit **Entfernen** wird ein selektierter Eintrag gelöscht |
| 4 | Mit **Ändern** Eintrag in Textfelder laden und bearbeiten |
| 5 | Mit **OK** bestätigen – Konfiguration wird als JSON gespeichert |

---

## <img src="https://img.shields.io/badge/Server%20%2F%20Freigabe%20Format-8E44AD" alt="Format">

```
Server:   sv-fileserver01
Freigabe: profiles$
```

Daraus wird automatisch `\\sv-fileserver01\profiles$` generiert.

---

## <img src="https://img.shields.io/badge/Konfigurationsdatei-2C3E50" alt="ConfigFile">

Die gespeicherte Konfiguration liegt als **`TS-Profile-Manager.config.json`** im selben Verzeichnis wie das Skript.

```json
{
  "ProfilePaths": ["\\\\server\\profiles$"],
  "ReplicaPaths": ["\\\\server\\replicas$"]
}
```

> <img src="https://img.shields.io/badge/Info-3498DB" alt="i"> Die Datei wird **automatisch geladen und geschrieben**.
