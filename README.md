# Lexical Vanilla Quick Start — prototype

A small, self-contained vanilla HTML + JavaScript rich-text editor,
built for [meta/lexical#5840](https://github.com/meta/lexical/issues/5840):
a quick start that needs no TypeScript, no Node, no npm, and no bundler.

Lexical version: **0.54.0** (latest stable, published 2026-12-02).
The code follows the official Vanilla JS quick start at
https://lexical.dev/docs/getting-started/quick-start
(extension API: `buildEditorFromExtensions`, `defineExtension`,
`RichTextExtension`, `HistoryExtension`, `ClipboardDOMImportExtension`).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The main quick start. Loads Lexical from the esm.sh CDN. |
| `file.html` | The file:// variant. Same editor; double-click it to open it with no server. |
| `github-pages/index.html` | Same editor, self-hosted: loads Lexical from `vendor/` instead of a CDN. For GitHub Pages. |
| `github-pages/vendor/` | 42 production ESM files (Lexical 0.54.0, ~410 KB total). Lexical's own MIT-licensed builds, not new code. |

The editor has a minimal toolbar — Bold, Italic, Underline, Undo, Redo —
starts with "Hello world", shows the placeholder "Start typing…"
when empty (delete all text to see it), and shows its state as JSON
under the editor. Keyboard shortcuts (Ctrl/Cmd+Z and so on) work too.

## How to run it

### 1. Local server (works for all three files)

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/index.html
(or `github-pages/index.html`).

### 2. GitHub Pages (the live demo)

Publish this folder as a GitHub Pages site and open the
`github-pages/` page. That page needs no CDN — everything it loads
is in `vendor/`.

### 3. Double-click (file://)

Double-click `file.html`. No server needed — but it still needs
internet access, because it loads Lexical from esm.sh.

Do **not** double-click `github-pages/index.html`: it fails from
file:// (see "What works from file://" below).

## Hosting: esm.sh vs GitHub Pages

Two options, both included:

- **esm.sh (`index.html`)** — simplest. The import map points at
  `https://esm.sh/lexical@0.54.0` and the four `@lexical/*`
  packages, all pinned to 0.54.0. No files to manage. Downside: the
  demo depends on a third-party CDN being up.
- **GitHub Pages (`github-pages/`)** — self-hosted. The Lexical
  files live in `vendor/`, so the page has no CDN dependency.
  Downside: 42 files (~410 KB) to keep in the repo, and the page
  needs http(s) — it does not work from file://.

To rebuild `vendor/` for a new Lexical version:

```bash
npm install lexical@<version> @lexical/extension@<version> \
  @lexical/rich-text@<version> @lexical/history@<version> \
  @lexical/clipboard@<version>
```

Then copy the production ESM builds (`dist/*.prod.js`) for those
five packages **plus every package they import** into `vendor/`,
and point the import map at them. The full import list is 42
entries — the five packages import each other and transitive
packages (`@lexical/selection`, `@lexical/utils`, `@lexical/html`,
`@lexical/a11y`, `@lexical/dragon`, `@lexical/extension/*`
subpaths, `@preact/signals-core`). Use the `.prod.js` files, not
the package entry points (`dist/Lexical.js` etc.): those entries
switch on `process.env.NODE_ENV`, which does not exist in a browser.
The `.prod.js` files are the minified production builds, so error
messages are short; swap in the matching `.dev.js` files if you
want readable errors while debugging.

## What works from file://

Tested in Chromium (see "Testing" below):

| File opened from file:// | Result |
| --- | --- |
| `index.html` / `file.html` | Works. Editor starts, typing and formatting work. |
| `github-pages/index.html` | Does **not** work. Chrome blocks every `vendor/` file with a CORS error: "Cross origin requests are only supported for protocol schemes: chrome, chrome-untrusted, data, http, https." |

Why: a page opened from file:// has origin `null`. ES module
imports from `https://` are allowed when the server sends
`Access-Control-Allow-Origin: *` — esm.sh does — but relative
imports (`./vendor/...`) are treated as cross-origin file
requests and blocked. So the rule is: **from file://, every
module import must be an absolute https:// URL**. That is why
`index.html` / `file.html` work and the self-hosted copy does not.
There is no way to make the vendored copy work from file://
without a build step (bundling everything into one file) — that
was not attempted, because it would stop being a simple quick
start.

## How the editor is built

`index.html` is one file: an import map, some CSS, the toolbar,
and a `<script type="module">`. The script defines one root
extension with `defineExtension`, using `RichTextExtension`
(typing and formatting), `HistoryExtension` (undo/redo, typing
grouped in 300 ms steps), and `ClipboardDOMImportExtension`
(pasting HTML). The toolbar sends commands:
`FORMAT_TEXT_COMMAND` (`'bold'` / `'italic'` / `'underline'`),
`UNDO_COMMAND`, `REDO_COMMAND`. The placeholder and the JSON
state view are updated by an update listener.

## Testing

Tested 2 December 2026 in headless Chromium, with a script that
loads the page, types, bolds, undoes, redoes, and deletes all text:

- `index.html` over a local server: passes. Editor ready, "Hello
  world" present, typing works, Bold adds a bold span and
  `"format": 1` in the state, Undo removes the bold, Redo restores
  the typed text, deleting everything shows the placeholder.
- `file.html` opened from file://: passes, same results, no
  console errors.
- `github-pages/index.html` over a local server: passes, same
  results, no console errors, no failed requests.
- `github-pages/index.html` opened from file://: fails as
  described above (CORS on every vendor file). The page shows its
  "did not load" message instead of a blank page.

Two honest caveats:

1. This VM's network proxy blocks Chromium's own connection to
   esm.sh, so for the esm.sh tests the CDN files were relayed
   through Node (which can reach esm.sh) into the browser. The
   editor code, the module graph, and every interaction were still
   tested in a real Chromium. Separately verified by direct
   request: every esm.sh URL used returns 200 with
   `Content-Type: application/javascript` and
   `Access-Control-Allow-Origin: *`, which is what file:// module
   loading needs. On a normal connection the page loads esm.sh
   directly; please re-check it once in your own browser.
2. Undo steps follow Lexical's history grouping, not whole
   sentences: after typing "Test typing", one Undo removed the
   bold and a second Undo left "T" instead of restoring
   "Hello world". That is Lexical's grouping, not a bug in this
   code.

## Next steps (for Khushal)

1. Put this folder in his own GitHub repo (he will host it
   himself) and turn on GitHub Pages for a live demo.
2. Check the demo in a normal browser: open `index.html` from
   the Pages URL and double-click `file.html` from a download.
3. Open a small docs PR in Lexical linking to the demo, per
   maintainer guidance: do **not** add the example inside
   Lexical itself — build it in his own repo with a live demo,
   then a small docs PR in Lexical linking to it.
4. The PR should link the live demo and say it covers both
   hosting options (esm.sh and GitHub Pages) and the file://
   variant, as promised to Vadim Kantorov in
   [comment 7350252925](https://github.com/meta/lexical/issues/5840#issuecomment-7350252925).
   Vadim replied "go ahead" — there is no formal assignment or
   reservation.
