# NoteFreeze — Architecture

A high-level map of how NoteFreeze is put together. For the exhaustive, implementation-level
contract see [SPEC.md](SPEC.md); for user-facing instructions see [README.md](README.md).

NoteFreeze is a **Manifest V3 Chrome extension**, 100% local, vanilla JS/CSS/HTML — no build
step, no frameworks, no network calls except fetching a page's own resources during capture.

## Components

| Component | Files | Responsibility |
|-----------|-------|----------------|
| **Popup** | `popup/popup.html · .css · .js` | Entry UI: capture button, Compact toggle, theme picker, and the **Recent captures** list with per-row open/delete **and bulk select → delete selected / delete all**. |
| **Service worker** | `background.js` | MV3 background: keyboard command, capture orchestration (injects the content script), cross-origin resource fetch on behalf of the capture/annotator, chunked capture persistence, opening the annotator tab. |
| **Capture engine** | `content/capture.js` | Injected on demand. Serializes the live DOM into **one self-contained HTML string**: CSS inlined (incl. CSSOM-injected rules), images → base64 `data:` URIs, fonts optionally inlined, scripts stripped, form/scroll state preserved. Ships the result to the worker in ≤16 MiB chunks. |
| **Annotator** | `annotator/annotator.html · .css · .js` | Loads a stored capture into a sandboxed `<iframe>`; wires selection → highlight → editor; **Hide-distracting-items (Remove) mode** + **Restore**; persistence; triggers export. |
| **Rich-text editor** | `annotator/editor.js · editor.css` | Word-style editor used to author each annotation's rich text. |
| **Exporter + viewer** | `annotator/exporter.js` | `serializeDoc()` (re-serializes the edited iframe, dropping UI/removed nodes) and `buildHTML()` (emits the standalone `*.annotated.html` with an embedded offline viewer runtime). |
| **Shared** | `shared/themes.css` | Theme tokens (light / dark / special). |

## Storage model (`chrome.storage.local`)

- `sfp_capture_<id>` — one full record: `{ id, title, url, capturedAt, scrollX/Y, html, annotations }`.
- `sfp_captures_index` — lightweight list (`{ id, title, url, capturedAt, annotationCount }`) powering the popup; capped at the most recent 20.
- `sfp_theme`, `sfp_autodownload`, `sfp_compact` — preferences.

## Message protocol

```
popup ──SFP_CAPTURE_TAB──▶ background
background ──(inject capture.js, then)──▶ SFP_START_CAPTURE ──▶ content
content ──SFP_FETCH_RESOURCE──▶ background        (cross-origin resources during capture)
content ──SFP_CAPTURE_CHUNK × N──▶ background     (document shipped in ≤16 MiB slices)
content ──SFP_CAPTURE_COMPLETE / SFP_CAPTURE_ERROR──▶ background
background ──opens──▶ annotator.html?id=<id>
```

## End-to-end flow

1. **Capture** — user clicks 📸 (or `Ctrl+Shift+Y`). The worker injects `content/capture.js`
   and sends `SFP_START_CAPTURE`. The engine serializes the page and streams it back; the worker
   stores `sfp_capture_<id>` + updates the index, then opens the annotator.
2. **Annotate** — the annotator renders the capture in an iframe. Selecting text shows a floating
   button → wraps the selection in a `.sfp-hl` highlight → opens the rich-text editor; the note is
   stored in the record's `annotations` map.
3. **Hide distracting items (optional)** — Remove mode lets the user click elements to delete them
   (Undo / Cancel / Save). Removals are recorded reversibly so **Restore** can bring them back even
   after a save.
4. **Export** — `exporter.buildHTML()` serializes the current iframe (minus `[data-sfp-ui]` and
   removed nodes) and injects a small self-contained viewer script, producing a single
   `*.annotated.html` that works fully offline (click a highlight → themed note popup).

## Design invariants

- **Self-contained output** — an exported file has zero external dependencies.
- **No scripts from the captured page** survive (`<script>` is stripped at capture).
- **Everything local** — captures live in `chrome.storage.local`; exports are plain files.
- **Vanilla only** — no bundler, no dependencies; load-unpacked is the install path.
