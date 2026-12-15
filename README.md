# Strata

A fast, cross-platform file manager. Tauri v2 (Rust) backend, React 19 + TypeScript + Tailwind CSS 4 frontend.

**Status: steps 1-3 of the plan** (project + config, Rust core, desktop UI shell). Wi-Fi transfer, archive browsing,
batch rename, storage analyzer, duplicate finder, inspector and the transfer-queue UI come next. The Rust side already
exposes the copy/move/delete engine (conflicts, pause, resume, cancel, progress) that the queue UI will drive.

## Run it

Prerequisites: Node 20+, Rust (stable), and the [Tauri system dependencies](https://v2.tauri.app/start/prerequisites/)
for your OS (on Linux: WebKitGTK 4.1 and GTK 3 dev packages).

```bash
npm install
npm run tauri dev        # desktop app with hot reload
npm run tauri build      # installer for your OS (src-tauri/target/release/bundle)
```

No Rust toolchain? `npm run dev` serves the UI in a normal browser against an in-memory mock file system
(includes a 100,000-file folder to try virtualisation). `.github/workflows/build-desktop.yml` builds Windows, macOS and
Linux installers on GitHub if you'd rather not build locally.

Tests: `cd src-tauri && cargo test` (37 tests: listing, streaming, conflicts, move/merge, cancel/pause, hashing, ...).

## Layout

```
src-tauri/src/
  lib.rs, main.rs   app setup, command registration
  commands.rs       the only Tauri-aware file: thin wrappers that run on worker threads and stream via Channels
  ops.rs            copy / move / delete / rename / create (conflict policies, atomic writes, pause/cancel, progress)
  listing.rs        chunked parallel folder listing (first chunk after 400 entries, then 2000 at a time)
  drives.rs         drives with free space, quick places     paths.rs   path cleaning, breadcrumbs, name rules
  metadata.rs       size, times, permissions, MIME, image dimensions     hash.rs   streaming SHA-256
  scan.rs           parallel folder size (jwalk)     tasks.rs  cancel / pause / conflict-answer registry
src/
  lib/              api.ts (typed commands), mock.ts (browser mock), sort.ts, format.ts, icons.tsx
  store/            workspace.ts (tabs, panes, streaming navigation, selection), settings.ts (persisted)
  components/       TabBar, Sidebar, Pane, PaneHeader, FileList, FileGrid, StatusBar, ThemeMenu
```

## Keyboard

| Keys | Action |
|---|---|
| Arrows, Home, End, PageUp/Down | move (Shift extends the selection) |
| Enter / Backspace | open / go up |
| Alt+Left / Right / Up | back / forward / up |
| Ctrl+A | select all |
| letters | type-ahead jump |
| Ctrl+L / Ctrl+F | edit address / filter (supports `*.png`) |
| F5 | refresh |
| Ctrl+T / Ctrl+W / Ctrl+Tab | new / close / next tab |
| Ctrl+\ / F6 | split view / switch pane |
| Ctrl+B | toggle sidebar |

## Design notes

- Filesystem access goes through Strata's own Rust commands. `tauri-plugin-fs` is registered but granted no permissions on
  purpose, so the webview can't read arbitrary paths itself. Opening a file or revealing it uses the opener plugin from Rust.
- `dragDropEnabled` is `false` in `tauri.conf.json` so in-app drag and drop between panes works on Windows.
- Listings stream in chunks and sort off the already-loaded entries, so a 100,000-file folder shows rows in a fraction of a second.
- Network locations, cloud drives and colour tags in the sidebar are not shown yet: they arrive with their backends.

## Verified so far

Rust core unit tests pass on Linux; the full Tauri crate compiles (`cargo check`); the UI type-checks, builds, and passes a
browser test suite (navigation, keyboard, tabs, split view, themes, persistence, error handling, 100k-file folder).
Not yet run: the packaged desktop window on Windows/macOS, and real-file operations through the UI (the queue UI is the next step).
