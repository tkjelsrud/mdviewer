# mdviewer — Context for future development

Self-contained single-file local Markdown viewer with Marp slide support. Designed to be served via `python3 -m http.server` from `~/Dev/` so it can access every project folder under `~/Dev`.

## What this is

- **Single-file SPA**: `index.html` contains all HTML, CSS, JS inline. No build step.
- **Static config**: `folders.json` lists which folders to show in the sidebar.
- **CDN dependencies** (loaded at runtime, no local install):
  - `marked@4` for regular markdown
  - `highlight.js@11` for code blocks
  - `github-markdown-css@5` for layout
  - `@marp-team/marp-core@4` via `esm.sh` (lazy-loaded only when a marp-tagged file is opened)
- **Persistence**: localStorage for drag-dropped files (content cache), last opened file, expanded folder state, and sidebar collapse state. IndexedDB is NOT used (removed when File System Access API was dropped due to Safari incompatibility).

## Files

```
~/Dev/mdviewer/
├── index.html          # The viewer (everything is here)
├── folders.example.json  # Template — copy to folders.json to configure
├── folders.json        # Local, personal config (gitignored, never committed)
├── bin/mdv-add         # CLI helper to register folders into folders.json
├── README.md           # User-facing docs
└── CONTEXT.md          # This file
```

## How it runs

LaunchAgent `com.tkjelsrud.mdviewer` (at `~/Library/LaunchAgents/`) starts `python3 -m http.server 8000 --bind 127.0.0.1` from `~/Dev/` at login. Rooting at `~/Dev` means any folder under `~/Dev` is served — `folders.json` just selects which to show in the sidebar. The `mdv-add` helper (`bin/mdv-add`, aliased in `~/.zshrc`) appends folders to `folders.json` from the command line. Logs to `~/Library/Logs/mdviewer.{out,err}.log`. See `README.md` for the launchctl commands.

URL: `http://localhost:8000/mdviewer/`

## folders.json schema

```json
{
  "folders": [
    {
      "label": "fagledelse-test/talks",
      "url": "/fagledelse-test/talks",
      "absPath": "/Users/tkjelsrud/Public/fagledelse-test/talks"
    }
  ]
}
```

- `label`: display name in sidebar
- `url`: path relative to http.server root (`~/Dev/`). Must NOT contain an `index.html` — Python's http.server serves index.html in preference to directory listing, breaking enumeration.
- `absPath`: optional. Full disk path for "Åpne i VS Code"-link.

The viewer enumerates files by fetching `url + '/'` and parsing the directory listing HTML that Python http.server returns.

## Architecture decisions

- **Why http.server + folders.json instead of dynamic folder picker?** Safari does not support the File System Access API (`showDirectoryPicker`). Static config is universal across browsers.

- **Why iframe with srcdoc for Marp rendering?** Marp Core injects opinionated CSS (body sizing, fonts) that would collide with the viewer's own stylesheet. Iframe gives complete CSS isolation. `<base href="...">` is injected into srcdoc so relative image paths in slide markdown resolve against the slide file's folder URL.

- **Why esm.sh and not jsdelivr `+esm`?** jsdelivr's `+esm` converter doesn't bundle nested deps like `nanoid` correctly. esm.sh does. Fallback chain to `@marp-team/marpit@3` is in place if Marp Core fails.

- **Slide sizing in presenter mode: target the SVG, not the section.** This was a multi-hour debug session — record it carefully. Marp Core wraps each slide in `<svg data-marpit-svg viewBox="0 0 1280 720"><foreignObject><section>...</section></foreignObject></svg>`. The `<section>` lives inside SVG coordinate space, **not pixel space**. Any CSS/JS that styles `section { width, height, transform }` operates within SVG coords — so `width: 1280px` on the section is 1280 SVG units, not 1280 CSS pixels. The SVG element itself is what gets rendered at CSS-pixel dimensions, and it auto-scales its viewBox content via `preserveAspectRatio="xMidYMid meet"` (the default). The fix: style the SVG to `width: 100vw; height: 100vh` and let SVG handle aspect-ratio-preserving centering. Never try to scale the section directly. Navigation (show/hide one slide at a time) must also target SVGs, not sections.

  Debug signature for this bug: section's `offsetWidth/offsetHeight` reports 1280×720, `cs.transform` reports the intended scale (e.g. `matrix(1.076, 0, 0, 1.076, 0, 0)`), but `getBoundingClientRect()` returns tiny dimensions (e.g. 55×31). The discrepancy is because the rect is in *pixel space* but the offset/transform are in *SVG space*. The giveaway: check `active.parentElement.tagName` — if it's `foreignObject`, you're in SVG world.

  CSS selector to target Marp's SVG slides:
  ```css
  svg[data-marpit-svg] { width: 100vw; height: 100vh; display: block; }
  ```

  **Gotcha: don't use `!important` on `display`** in the SVG CSS rule. The navScript toggles `style.display = 'none'` on inactive SVGs to show one at a time. An `!important` CSS rule would override the inline style and all slides would remain visible — and slide navigation appears broken. Keep `!important` on width/height/margin (we want those locked) but use plain `display: block` so JS can override per-slide.

## Current state — presenter mode

**Inline rendering works.** Marp-tagged files (with `marp: true` in frontmatter) render as a stacked slide view in the main area. Images load correctly via injected `<base>` tag.

**Presenter mode (`?present=1&key=...`) works** as of 2026-05-20.

Presenter mode navigation architecture:
- Iframe is `position: fixed` at full viewport with `z-index: 100`
- Inside iframe (navScript): each slide toggled via `style.display = 'block' | 'none'`. Keydown + click listeners attached to document AND window.
- Navigation functions exposed on iframe's window: `__mdvAdvance`, `__mdvBack`, `__mdvFirst`, `__mdvLast`, `__mdvFullscreen`. This is **more reliable than dispatching synthetic `KeyboardEvent`s across frames** — the outer mdviewer simply calls these functions directly on `iframe.contentWindow`.
- Outer mdviewer also adds keydown + click listeners that call the exposed functions. Belt-and-suspenders: handles the case where the iframe doesn't have focus.
- Keys: `ArrowRight / PageDown / Space` → next, `ArrowLeft / PageUp` → prev, `Home / End` → first / last, `F` → fullscreen, `Esc` → close window.
- Click anywhere → advance to next.

Three subtle bugs were caught during the build:
1. **SVG/foreignObject layout space** (see above) — section width: 1280px was in SVG units, not pixels.
2. **`display: block !important` on `svg[data-marpit-svg]` blocked JS toggling.** The CSS `!important` overrode inline `style.display = 'none'`, so all slides stayed visible. Symptom: title bar updates ("Slide 2/28") on keypress, but the same slide stays on screen. Fix: use plain `display: block` (no !important) and keep !important only on width/height/margin.
3. **iframe focus stealing.** Iframe loses focus when outer mdviewer or browser chrome gets clicked. Without belt-and-suspenders (outer + inner keydown listeners) navigation feels flaky.

## Key code regions in index.html

| Region | Lines (approx) | Purpose |
|---|---|---|
| Frontmatter `style` | top of `<style>` | Default viewer chrome |
| `body.present-mode` rules | ~165-200 | Present-mode layout overrides |
| `parseFrontmatter()`, `isMarpDoc()` | ~530-545 | YAML frontmatter detection |
| `loadMarp()` | ~550-580 | Lazy ESM import with fallback |
| `getActiveBaseUrl()` | ~582-593 | Builds base URL for iframe |
| `renderMarp()` | ~595-660 | Marp rendering into iframe |
| `render()` | ~665-680 | Main render dispatcher |
| `updateDocHeader()` | ~695-755 | Doc title + VS Code/Presenter buttons |
| `init()` | ~835-880 | Bootstrap, including present-mode URL handling |

(Line numbers drift; use `grep -n` to find current positions.)

## Browser compatibility

- **Safari**: primary target. The user prefers Safari.
- **Chrome/Edge**: should work identically (no Chromium-only APIs).
- **Firefox**: should work (no Mozilla-only APIs).

Avoid adding: File System Access API, `showDirectoryPicker`, IndexedDB-based persistence requiring user gestures across sessions, anything that requires re-granting permissions.

## Known browser-extension noise

Safari userscript extensions (e.g., "Timestamp Converter" / `json-timestamps.js`) inject into the page and throw `addButtonToMenu` errors when the page doesn't match expected DOM structure. These errors are NOT from mdviewer and can be ignored. They appear in console as:
```
TypeError: null is not an object (evaluating 'menu.appendChild')
    addButtonToMenu (json-timestamps.js:...)
```

Also: `ResizeObserver loop completed with undelivered notifications` from `about:srcdoc` is Marp Core's internal text-fitting logic. Benign.

## Open ideas / future work

- Recursive folder listing (currently only top-level `.md` in each configured folder)
- Marp speaker notes view (parse HTML comments, show in a second window)
- Export Marp to PDF/PPTX from the viewer (would require server-side Marp CLI — not single-file friendly)
- Search across folders
- Recent files list (separate from "last opened")
- Theme toggle (light/dark)
- Better error UX for missing files / failed CDN loads

## Pattern for adding a new feature

1. Edit `index.html` directly. Single-file philosophy.
2. Test in browser. No build step, just reload (cmd-shift-R to bypass cache).
3. If adding a CSS class that should only activate conditionally, prefer `body.STATE-mode` ancestor rules over JS-toggled classes — keeps the markup clean.
4. If adding a feature that needs persistence, use localStorage with a `mdViewer.NAME.v1` key prefix.
5. Document new `folders.json` fields in `README.md` if applicable.
