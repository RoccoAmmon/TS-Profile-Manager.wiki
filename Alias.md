# 🏷️ Alias-Spalte

> Benutzername aus dem Profilnamen ableiten – ganz links in der Tabelle

---

## 📖 Regel

Die Alias-Spalte leitet den **Benutzernamen** direkt aus dem Profilnamen ab:

1. **Dateiendung entfernen** – `.VHDX` bzw. `.VHD` wird abgetrennt
2. **Präfix entfernen** – ein führendes `Profile_` wird entfernt

## 📝 Beispiele

| Profilname | Alias |
|------------|-------|
| `Profile_Mustermann.VHDX` | `Mustermann` |
| `profile_muller.VHD` | `muller` |
| `Profile_max.mustermann.VHDX` | `max.mustermann` |
| `Mustermann` | `Mustermann` |
| `perf.user0001` | `perf.user0001` |

## 📁 VHDX-Datei im Profilordner

Hinter dem Ordnername kann eine VHDX-Datei mit anderem Namen stecken. Beispiel:

```
Ordner:  vhdx.user\
Datei:   Profile_Mustermann.VHDX   →   Alias: Mustermann
```

Wenn der Eintragsname **nicht** `Profile_*` lautet, sucht das Skript eine `*.VHDX`-Datei im **Root** des Profilordners (zuerst Server 1, dann Server 2) und verwendet deren Namen als Quelle für die Alias-Regel. Wird keine VHDX-Datei gefunden, bleibt der Ordnernamen als Alias stehen.

> 💡 Der Alias wird **nicht** aus Active Directory oder ACLs gelesen – nur aus dem Dateinamen. Es sind **keine** zusätzlichen Netzwerk-Abrufe pro Profil nötig (ausser der eine VHDX-Root-Suchabruf, und nur wenn der Ordnername kein `Profile_*` ist).

## 🔍 Suche

Der Echtzeit-Filter in der Toolbar durchsucht **Name und Alias** – die Eingabe `Mustermann` findet also sowohl den Ordner `vhdx.user` als auch `Profile_Mustermann`-Profile.

## ↕️ Sortierung

Standard-Sortierung: **Alias aufsteigend**. Ein Klick auf die Spaltenüberschrift ändert Richtung oder Spalte.

## 📤 CSV

Der CSV-Export enthält den Alias als erste Spalte.
