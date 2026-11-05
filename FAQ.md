# ❓ FAQ

> Häufige Fragen und Fehlerbehebung

---

## 🚀 Start

### Das Skript startet nicht / Fenster erscheint nicht

- PowerShell **Desktop** (5.1) startet standardmässig mit STA. Unter **PowerShell 7** den Parameter `-STA` verwenden:

```powershell
pwsh -STA -File .\TS-Profile-Manager.ps1
```

### Konfigurationsdialog erscheint bei jedem Start

Die `TSProfileManagerConfig.json` ist beschädigt oder fehlt. Das Skript legt sie bei Bedarf neu an – im Dialog die Freigaben eingeben und mit **OK** speichern.

## 🌐 Freigaben

### „Status: Sammle Profilliste..." bleibt stehen / keine Profile

- Prüfen, ob die UNC-Pfade erreichbar sind (`\\server\profiles$`)
- Netzlaufwerk-Zugriff und Berechtigungen testen
- Prüfen, ob ein Server pausiert ist – das Log (`C:\ExchangeMigrationLog`) nennt die Details

### Kein Fortschritt beim Laden

Die Grössenberechnung liest jedes Profil rekursiv. Bei sehr vielen Profilen dauert das – siehe [Performance](Performance). Mit `Grössen: AN/AUS` auf **AUS** startet die Liste sofort (ohne Grössen).

## 🏷️ Alias

### Alias zeigt den Ordnernamen statt des Benutzernamens

Das Skript findet im Profilordner keine `*.VHDX`-Datei. Die Regel `Profile_` + Endung entfernen greift nur, wenn:

- der Ordnername `Profile_*` lautet, **oder**
- eine `*.VHDX`-Datei im **Root** des Ordners liegt (nicht in Unterverzeichnissen)

### Alias ist „-"

Der Profilname war leer – sollte nicht vorkommen; bitte im Log nachsehen.

## 🖱️ Bedienung

### Auswahl in der Liste ist langsam (viele Profile)

Die Statusleiste wird per Debounce-Timer (200 ms) aktualisiert – die Auswahl selbst ist sofort da. Die Anzeige „X Profile ausgewaehlt" erscheint kurz verzögert.

### Doppelte Namen in der Anzeige

Grössen-/Zugriffsangaben werden aus **beiden** Servern zusammengeführt: Grösse = Maximum, Zugriff = neuester Zeitstempel. Unterschiede siehst du in den Spalten **Server 1** / **Server 2**.

## 📝 Git / Wiki

### Commits zeigen den Namen doppelt („authored and committed")

Author und Committer sind in Git zwei Felder. GitHub kann sie nur zusammenfassen, wenn die E-Mail-Adresse mit dem GitHub-Konto verknüpft ist – die GitLab-Noreply-Adresse (`…@users.noreply.gitlab.com`) ist auf GitHub nicht verknüpft. Lösung: `git config user.email` auf die GitHub-Noreply-Adresse setzen (`288754227+RoccoAmmon@users.noreply.github.com`).

## 📜 Logs

Laufprotokolle liegen unter:

```
C:\ExchangeMigrationLog\TSProfileManager_yyyyMMdd.log
```

Meldungen mit `[Warning]` oder `[Error]` bei Problemen zuerst prüfen.
