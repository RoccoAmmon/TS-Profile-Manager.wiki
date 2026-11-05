# ⚡ Performance

> Paralleles Laden · Threads · Tipps für grosse Freigaben

---

## 🚀 Paralleles Laden

Grösse und Zugriffsdatum aller Profile werden **parallel** über einen RunspacePool abgerufen. Statt nacheinander wartet das Skript auf mehrere SMB-Abrufe gleichzeitig – das ist bei Netzwerkfreigaben der grösste Gewinn, weil die Wartezeit aus **Latenz** besteht, nicht aus CPU-Auslastung.

**Ablauf pro Profil:**

1. `Get-Item` für Server 1 und Server 2 (Zugriffsdatum **zuerst** lesen – `Get-ChildItem` würde das LastAccessTime auf manchen Systemen aktualisieren)
2. Falls der Ordnername kein `Profile_*` ist: Suche nach `*.VHDX` im Ordner-Root für den [Alias](Alias)
3. Rekursive Grössenberechnung (falls `ShowSizes` aktiv)

## 🔢 Thread-Anzahl konfigurieren

Ganz oben im Skript (Zeile ~244) steht die Variable:

```powershell
$script:MaxLoadThreads = 10
```

| Wert | Empfehlung |
|------|-----------|
| `4` | Kleine Freigaben, langsames Netz |
| `10` | **Standard** – guter Kompromiss |
| `16–32` | Sehr grosse Freigaben (1000+ Profile) mit hoher Latenz |

Der Wert wird auf **2–32** begrenzt. Die effektive Thread-Anzahl steht im Log:

```
[Info] Profil-Details abgerufen: 1200/1200 (parallel, 10 Threads)
```

## 📊 Richtwerte (1200 Profile)

| Vorgang | Dauer (Richtwert) |
|---------|-------------------|
| Laden (10 Threads) | ~15–18 s |
| Auswahl 20 Zeilen | ~0,9 s |
| Voll-Repaint | ~1 s |
| Neubefüllung/Sortierung | ~0,3 s |

> ⚠️ Lokale Messungen ohne SMB zeigen einen **geringeren** Parallel-Gewinn als echte Netzwerkfreigaben – dort ist die Latenz pro Abruf deutlich höher.

## 💡 Tipps

- **Grössen-Schalter:** `Grössen: AN/AUS` – wenn Grössen nicht benötigt werden, spart das AUS den grössten Teil der Ladetime (nur Namen/Status werden gelesen).
- **Letzter Zugriff:** `Letzter Zugriff: AN/AUS` – ebenfalls abschaltbar, wenn die Spalte nicht gebraucht wird.
- **Logging:** Unter `C:\ExchangeMigrationLog` liegen die Dauerangaben pro Lauf.
