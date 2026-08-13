# MD Viewer

Lokal nettleser-viewer for `.md`-filer på disk. Serveres av en lokal HTTP-server som starter automatisk ved login.

## Bruk

Åpne i nettleser:

```
http://localhost:8000/mdviewer/
```

Serveren kjører fra `~/Dev/`, så alle prosjektmapper under `~/Dev` kan vises i viewer-en.

Tre kilder vises i sidefeltet:

- **Mapper** — fra `folders.json` (se under)
- **Drag-droppede** — dra `.md`-filer inn i hovedfeltet, cachet i localStorage

Sidefeltet kan kollapses via den smale stripa mellom sidebar og hovedview.

Hver fil får en **"Åpne i VS Code"**-lenke (via `vscode://`-protokollen), forutsatt at `absPath` er satt i `folders.json`.

## Konfigurere mapper

`folders.json` er lokal, personlig config og er gitignored — den skal aldri
committes (den peker på dine egne mapper/prosjekter). Første gang:

```sh
cp folders.example.json folders.json
```

Rediger deretter `folders.json` i denne mappen:

```json
{
  "folders": [
    {
      "label": "myproject/notes",
      "url": "/myproject/notes",
      "absPath": "/Users/me/Dev/myproject/notes"
    }
  ]
}
```

- `label` — visningsnavn i sidefeltet
- `url` — sti relativt til serveren (`~/Dev/`)
- `absPath` — full disk-sti, valgfri (kun for "Åpne i VS Code"-knappen)

Etter endring: trykk `↻ Oppdater` i viewer-en. Ingen restart av tjenesten nødvendig.

### Legge til mapper raskt — `mdv-add`

Serveren er rotet i `~/Dev/`, så alle mapper under `~/Dev` er tilgjengelige. For å registrere en mappe i sidefeltet:

```sh
cd ~/Dev/<en-mappe>
mdv-add                 # legger til gjeldende mappe
mdv-add ~/Dev/foo ~/Dev/bar   # eller én/flere mapper eksplisitt
```

- Alias definert i `~/.zshrc` → `~/Dev/mdviewer/bin/mdv-add`
- De-dupliserer på `url`, hopper over mapper utenfor `~/Dev`
- Etterpå: trykk `↻ Oppdater` i viewer-en

## Tjenesten

`com.tkjelsrud.mdviewer` — LaunchAgent som kjører Python's `http.server` på port 8000.

| Egenskap | Verdi |
|---|---|
| Plist | `~/Library/LaunchAgents/com.tkjelsrud.mdviewer.plist` |
| Kommando | `/usr/bin/python3 -m http.server 8000 --bind 127.0.0.1` |
| Arbeidsmappe | `~/Dev` |
| Starter ved login | Ja (`RunAtLoad`) |
| Restarter ved krasj | Ja (`KeepAlive`) |
| Binding | Kun localhost (ikke eksponert på nettverket) |
| Logger | `~/Library/Logs/mdviewer.{out,err}.log` |

### Kommandoer

```sh
# Status
launchctl list | grep mdviewer

# Stoppe og avregistrere
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.tkjelsrud.mdviewer.plist

# Starte og registrere
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.tkjelsrud.mdviewer.plist

# Restart (etter endring av plist)
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.tkjelsrud.mdviewer.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.tkjelsrud.mdviewer.plist

# Se feillogg
tail -f ~/Library/Logs/mdviewer.err.log
```

## Begrensninger

- Lister kun `.md`-filer på toppnivå i hver mappe (ikke rekursivt)
- Drag-droppede filer cacher *innholdet* — oppdateringer på disk reflekteres ikke. Drop fila på nytt for å oppdatere
- Trenger Safari, Chrome eller annen moderne nettleser med `fetch`, `localStorage` og DOMParser
- `folders.json` må peke på mapper uten `index.html` — ellers serverer HTTP-serveren `index.html` istedenfor en filliste

## Filer

```
~/Dev/mdviewer/
├── index.html       # viewer (single-file app, CDN-avhengigheter)
├── folders.json     # mappe-konfig
├── bin/mdv-add      # CLI for å registrere mapper i folders.json
└── README.md        # denne fila
```
