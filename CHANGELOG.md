# Changelog

## 0.1.2 (2026-12-04)

- Fix every request failing with a 500 (`TypeError: get_logger() takes 1 positional argument`)
  on fresh installs. opentelemetry-api 1.46 changed `get_logger()`'s signature, and FastAPI's
  built-in telemetry still calls the old form. margin-notes now requires `opentelemetry-api<1.46`.

## 0.1.1 (2026-11-20)

- The notes panel shows the notes file's full path, with **Copy path** and **Copy JSON**
  buttons. Copying also works over plain http on a LAN address (`--host 0.0.0.0`).
- On a machine running Tailscale, startup also prints its tailnet names. With `--host 0.0.0.0`
  they're printed as URLs; otherwise as a hint. This uses the `tailscale` CLI, no new dependency.
- The notes API now also returns `notes_path` (absolute) and `notes_json` (the file's contents).

## 0.1.0 (2026-11-18)

First release.

- Browse a folder or open a single document; Markdown and HTML get a review overlay.
- Highlight passages and comment on them, or add general notes. Notes save immediately to
  `<document>.notes.json` beside each document, in document order, with a plain-language
  `about` field describing the format.
- Markdown rendering: GitHub-flavoured tables, task lists, footnotes, definition lists, alerts,
  heading anchors, front-matter titles, Pygments highlighting, light and dark themes, MathJax
  math and mermaid diagrams.
- `--host` to bind beyond localhost (with a warning), `--port` with automatic fallback.
- Dotfiles and paths outside the served folder are never served.
