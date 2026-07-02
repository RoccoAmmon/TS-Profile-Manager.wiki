# Konfiguration

## Konfigurationsdialog

Der Konfigurationsdialog wird beim ersten Start automatisch geöffnet. Über den Button **Konfiguration** in der Hauptansicht kann er jederzeit erneut aufgerufen werden.

### Freigaben verwalten

**Profil-Freigaben (Primär)** – Hier werden die primären Profilfreigaben eingetragen, auf denen die Benutzerprofile liegen.

**Profilreplika-Freigaben (Sekundär)** – Falls Replika-Freigaben vorhanden sind, werden diese hier konfiguriert.

### Bedienung

1. **Server** und **Freigabe** in die Textfelder eingeben
2. Auf **Hinzufügen** klicken – der Eintrag erscheint in der Liste
3. Mit **Entfernen** wird ein selektierter Eintrag gelöscht
4. Mit **Ändern** kann ein selektierter Eintrag in die Textfelder geladen und bearbeitet werden
5. Mit **OK** bestätigen – die Konfiguration wird als JSON gespeichert

### Server-/Freigabe-Format

```
Server:   sv-fileserver01
Freigabe: profiles$
```

Daraus wird automatisch `\\sv-fileserver01\profiles$` generiert.

## Konfigurationsdatei

Die gespeicherte Konfiguration liegt als `TS-Profile-Manager.config.json` im selben Verzeichnis wie das Skript.

```json
{
  "ProfilePaths": ["\\\\server\\profiles$"],
  "ReplicaPaths": ["\\\\server\\replicas$"]
}
```

Die Datei wird automatisch geladen und geschrieben. Ein manuelles Bearbeiten ist möglich, aber nicht erforderlich.
