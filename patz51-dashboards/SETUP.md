# patz51-dashboards — Setup auf GitHub Pages + Handy (S24)

Ziel: Beide Dashboards laufen auf deinem Samsung Galaxy S24 als installierte App-Icons und funktionieren auch offline.

## Inhalt dieses Ordners

```
patz51-dashboards/
├─ index.html               Landing-Hub mit 2 Kacheln
├─ manifest.json            PWA-Manifest (Hub)
├─ sw.js                    Service-Worker (Offline-Cache)
├─ icon.svg                 Hub-Icon (🐾)
├─ SETUP.md                 diese Datei
├─ life/
│  ├─ index.html            dein Life-Dashboard (PWA-Version)
│  ├─ manifest.json
│  └─ icon.svg              📊
└─ skill-tree/
   ├─ index.html            dein Skill-Tree-Dashboard (PWA-Version)
   ├─ manifest.json
   └─ icon.svg              🌳
```

## Schritt 1 – Repo auf GitHub anlegen (2 Min)

1. Öffne https://github.com/new
2. Repository name: **`patz51-dashboards`**
3. Sichtbarkeit: **Public** (GitHub Pages ist auf gratis Accounts nur für Public-Repos ohne Extra-Konfig kostenlos)
4. Nichts weiter ankreuzen. Klick auf **"Create repository"**.

> [!TIP]
> Wenn du das Repo lieber privat willst, brauchst du GitHub Pro (kostenpflichtig)
> oder du nutzt Cloudflare Pages / Netlify — sag Bescheid, dann helf ich.

## Schritt 2 – Dateien hochladen (3 Min)

**Variante A – ohne Git-Kenntnisse (empfohlen für den Start):**

1. Auf der neuen Repo-Seite: **"uploading an existing file"** anklicken.
2. Öffne im Datei-Explorer `C:\Users\pgrei\Desktop\OpenClaw-Projekte\Tools-und-Dashboards\patz51-dashboards\`.
3. **Alle Dateien und Ordner** aus diesem Verzeichnis in das Browser-Fenster ziehen (drag & drop).
4. Warten, bis alles hochgeladen ist.
5. Unten: Commit-Nachricht z. B. `Initial deploy` eingeben → **"Commit changes"**.

**Variante B – mit Git (falls du magst):**

```bash
git clone https://github.com/<DEIN-USERNAME>/patz51-dashboards.git
# alle Dateien aus diesem Ordner reinkopieren
git add .
git commit -m "Initial deploy"
git push
```

## Schritt 3 – GitHub Pages aktivieren (1 Min)

1. Im Repo auf **Settings** (oben rechts) → linke Sidebar: **Pages**.
2. Unter **"Build and deployment"**:
   - Source: **"Deploy from a branch"**
   - Branch: **`main`** · Folder: **`/ (root)`** → **Save**
3. Warte 1–2 Minuten. GitHub sagt dir dann oben:
   > **"Your site is live at `https://<DEIN-USERNAME>.github.io/patz51-dashboards/`"**

Fertig – deine URL ist da. Speichere sie.

## Schritt 4 – Aufs S24 packen (2 Min)

1. Auf dem S24 im **Chrome** (oder Samsung Internet) die URL öffnen:
   `https://<DEIN-USERNAME>.github.io/patz51-dashboards/`
2. Menü (⋮ oben rechts) → **"Zum Startbildschirm hinzufügen"** oder **"App installieren"**.
3. Der Hub landet als Icon auf deinem Homescreen.
4. Öffne dann jedes Dashboard einmal (Kachel "Life Dashboard" / "Skill-Tree") und wiederhole "Zum Startbildschirm hinzufügen" — dann hast du **drei App-Icons**:
   - 🐾 patz51 (Hub)
   - 📊 Life
   - 🌳 Skill Tree

Alle drei laufen wie native Apps, ohne Adressleiste, mit Splash-Screen und **auch offline** (Service-Worker cached alles beim ersten Besuch).

## Schritt 5 – Sync zwischen Handy & PC

Beide Dashboards speichern Fortschritt im **localStorage des jeweiligen Browsers**. Das heißt: der Fortschritt auf Handy und PC ist **getrennt**.

**Empfohlener Sync-Workflow:**

1. Am PC einen Nachmittag „Level pflegen" → **Export** (Button oben rechts) → JSON runterladen.
2. Die JSON per Google Drive / OneDrive / Signal an dich selbst schicken.
3. Am Handy JSON öffnen → **Import** im Dashboard-Header.

> [!TIP]
> Wenn dir das zu manuell wird, sag Bescheid — dann bau ich dir einen echten
> Cloud-Sync über Cloudflare Workers (kostenlos). Aber probier's erstmal so,
> vielleicht reicht das schon.

## Updates einspielen

Wenn wir später Änderungen an einem Dashboard machen:

1. Neue HTML-Datei ins passende Unterverzeichnis (`life/` oder `skill-tree/`) hochladen (überschreiben).
2. In `sw.js` die Zeile `const CACHE = 'patz51-dashboards-v1';` auf `v2`, `v3`, ... hochzählen — sonst hält der Handy-Cache die alte Version fest.
3. Commit → Push. Innerhalb von 1–2 Min ist die neue Version live.
4. Auf dem Handy einmal Dashboard öffnen → beim nächsten Öffnen ist die neue Version aktiv (Service-Worker aktualisiert im Hintergrund).

## Häufige Stolperstellen

| Symptom                            | Lösung                                                                 |
| ---------------------------------- | ---------------------------------------------------------------------- |
| 404 nach dem Aktivieren            | 1–2 Min warten, dann Cache leeren (Chrome-Menü → "Neu laden")          |
| „Zum Startbildschirm" fehlt        | Dashboard muss über https laufen — GitHub Pages macht das automatisch  |
| Offline nichts sichtbar            | Erstes Öffnen muss online passieren, damit der Service-Worker cached   |
| Icon ist ein weißer Kreis          | S24 mag manchmal SVG-Icons — kommt beim zweiten Reload meist korrekt   |
| Alte Version bleibt hartnäckig     | In sw.js Cache-Version hochzählen, Repo neu deployen, Handy neu laden  |

## Persönliche Notizen

`[Deine Notiz hier]`

- Meine Live-URL: `https://[TODO]-.github.io/patz51-dashboards/`
- Backup-Rhythmus: `[TODO]` (z. B. jeden Sonntag Export)
