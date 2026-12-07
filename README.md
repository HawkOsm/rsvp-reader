# RSVP Reader

> **Archived.** This project is no longer maintained. RSVP turned out to be a poor fit for
> reading whole books, and free open-source readers such as
> [Readest](https://github.com/readest/readest) cover day-to-day reading better. The code stays
> here as a finished engineering project and reference. It is read-only and will not receive
> updates. The last release is 0.3.3.

**A local speed reader.** Words from a document are flashed one at a time at
a fixed screen position, so your eyes never move across the page. When you
want to read normally instead, it reflows into a page or shows the real PDF
page.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![CI](https://github.com/HawkOsm/rsvp-reader/actions/workflows/ci.yml/badge.svg)](https://github.com/HawkOsm/rsvp-reader/actions/workflows/ci.yml)

Each word is aligned by its **Optimal Recognition Point** — one letter,
slightly left of centre, is highlighted and pinned to the exact same pixel for
every word, so there is no horizontal drift to track.

One TypeScript codebase, built for four targets: the web (installable PWA),
desktop (Linux/Windows/macOS, via [Tauri](https://tauri.app)), and Android
(via [Capacitor](https://capacitorjs.com)). This replaced three separate
codebases — a PyQt6 desktop app, a vanilla-JS PWA, and a native Kotlin
Android app — kept around, untouched, on the [`legacy`
branch](https://github.com/HawkOsm/rsvp-reader/tree/legacy) and the
`v-legacy` tag. `docs/architecture/decisions.md` in this repo is the running log of _why_ the
new codebase is built the way it is, including where it still falls short of
the old one and exactly what's unverified.

### What it does

- **RSVP playback** at 50–1500 WPM, live-adjustable, with pacing that slows
  for long words, punctuation and paragraph breaks
- **ORP alignment** computed from real font metrics (canvas
  `measureText`), so the focus letter lands on the same pixel for every word
- **Book mode** — PDFs render their real pages; text and EPUB files reflow
  into one scrolling page, current word highlighted; select a word to read on from it, or
  several to make a note on them
- **Library with resume** — IndexedDB-backed, remembers your place in every
  document and prompts to continue
- **Local first.** No account, no telemetry. Your files and reading
  positions stay on the device, unless you connect Google Drive in Settings
  to sync them between your own devices. The folder it keeps there
  ("RSVP Reader") is yours to read: your books under their titles, and each
  book's notes as a Markdown file you can also edit. What the app does with your
  data is set out in its [privacy page](https://hawkosm.github.io/rsvp-reader/privacy.html).

## Where to get it

- **Web (PWA)** — **[hawkosm.github.io/rsvp-reader](https://hawkosm.github.io/rsvp-reader/)**
  once deployed (see `docs/architecture/decisions.md`'s Phase 6 log for the current, deliberately-not-yet-live
  state of that cutover). Installable to the home screen on iOS/Android,
  and to the dock/taskbar on desktop; works offline after first load.
- **Desktop (Linux/Windows/macOS)** — `.deb`/`.rpm`/AppImage/`.msi`/`.dmg`
  installers, attached to each [release](https://github.com/HawkOsm/rsvp-reader/releases)
  once one is cut. Built with Tauri: a few MB, not the ~100 MB the old PyQt6
  build was, since it uses the OS's own webview instead of bundling one.
- **Android** — an APK attached to each release, same sideloading caveats
  as before (not on the Play Store; Android will ask you to allow installs
  from the source). Declares no permissions at all, like the old Kotlin app.
- **Browser/webview floor** — PDFs need a WebView or browser from 2021 or later
  (Chrome and Android WebView 95, Safari 15.2, Firefox 100): MuPDF's
  WebAssembly uses exception handling older engines cannot compile. The APK
  refuses to install on an older WebView; a PWA in an older browser says so
  when you add a PDF. Text and EPUB files work everywhere.
- **iPhone** — the PWA is the only option, same as before: Apple doesn't
  allow sideloading, and native iOS needs a Mac, Xcode, and a $99/year
  developer account just to try.

## Building it yourself

```bash
git clone https://github.com/HawkOsm/rsvp-reader.git
cd rsvp-reader
pnpm install
pnpm dev          # web dev server
pnpm build        # production web build, in dist/
pnpm test         # full test suite
```

Desktop, via [Tauri](https://tauri.app/start/prerequisites/) (needs Rust +
your OS's webview dev packages):

```bash
pnpm tauri build
```

Android, via [Capacitor](https://capacitorjs.com/docs/getting-started/environment-setup)
(needs the Android SDK and a JDK Gradle actually supports — see
`docs/architecture/decisions.md`'s Phase 8 log for a real gotcha there):

```bash
pnpm build && npx cap sync android
cd android && ./gradlew assembleDebug
```

## Keyboard shortcuts

Unchanged from the previous version — same keys, same behavior, ported
directly.

| Key               | Action                     |
| ----------------- | -------------------------- |
| `Space`           | Play / pause               |
| `←` / `→`         | Back / forward one word    |
| `Shift`+`←` / `→` | Back / forward ten words   |
| `↑` / `↓`         | Speed up / down by 25 WPM  |
| `Home` / `End`    | Jump to start / end        |
| `P`               | Show / hide the page panel |
| `B`               | Book mode / back to RSVP   |
| `Esc`             | Back to the library        |
| `Ctrl+L`          | Library                    |
| `Ctrl+O`          | Add book                   |
| `F11`             | Full screen                |

In book mode:

| Key                 | Action                   |
| ------------------- | ------------------------ |
| `Space` / `→` / `↓` | Onward a word/page       |
| `←` / `↑`           | Back the same way        |
| `PgUp` / `PgDn`     | Turn the page regardless |
| `Home` / `End`      | First / last page        |
| `G`                 | Go to a page, a chapter… |
| `Alt`+`←` / `→`     | Back / forward a jump    |
| `Enter`             | Show / hide the top bar  |
| `+` / `-`, `F`, `D` | Size, fit, one/two pages |

In a book without pages (an EPUB, a text file), book mode scrolls: `Space`
and `PgDn` / `PgUp` move a screen, the arrows a word, and your place follows
the scrolling.

Book mode gives the page the whole window: the top bar goes away once you
start reading, and comes back when the mouse reaches the top edge (or with
`Enter`). Under the page there is one line saying where you are; press it
for the jump panel: go to a page, drag along the book, step by chapter, go
back to where you jumped from. The mouse wheel turns a page that is all in
view; `Ctrl`+wheel (or a trackpad pinch) zooms.

In RSVP the progress bar is clickable and draggable — scrub it to jump
anywhere in the document. WPM is live-adjustable while playing; the new rate
takes effect on the next word. Touch: tap the middle to play/pause, tap the
left and right edges to step a word.

Touch in book mode: tap the right or left edge of the page, or swipe, to
turn it; tap the middle to show or hide the top bar; pinch to zoom;
double-tap the middle to switch between the whole page and its full width.
Turning a page hides the top bar, so the page has the whole screen.

## Resuming

Your position is written every 20 words, and again whenever you pause, go
back to the library, hide the tab, or close the app. Hiding the app also
pauses playback, so no words go by unseen. Re-opening a book
you're partway through asks whether to **Resume**, **Start over**, or
**Cancel**.

## Pacing

Base delay is `60000 / WPM` milliseconds per word, adjusted by:

| Condition                     | Effect                       |
| ----------------------------- | ---------------------------- |
| Word longer than 6 characters | `+30 ms` per extra character |
| Ends in `,` `;` `:` `—`       | × 1.5                        |
| Ends in `.` `!` `?` `…`       | × 2.5                        |
| Last word of a paragraph      | `+350 ms` flat               |

Trailing quotes and brackets are looked past, so `said."` still counts as a
sentence end. The constants live in `src/core/pacing.ts`.

## Where your data lives

IndexedDB, in the browser/webview's own per-origin storage — no server, no
account. Mirrors the old SQLite schema's shape (`docs/architecture/decisions.md`'s Phase 2 log
has the exact differences and why): a `books` table, a `tokens` table (the
whole word list per book, so a large PDF never re-parses), a `progress`
table (word index, WPM, mode — separate so frequent saves don't touch the
book list), a `settings` table, and a `files` table (the original bytes, for
offline PDF rendering — there's no file path to reopen later on the web, so
this is new since the desktop version).

If you already used the previous web version at this same URL: opening the
new app upgrades your existing library in place, automatically — no export
step needed. See `docs/architecture/decisions.md`'s Phase 10 log for exactly how, and how
it's tested.

## Layout

See [ARCHITECTURE.md](ARCHITECTURE.md) for the code map, the layers and the rules that hold
them, and [docs/architecture/](docs/architecture/README.md) for the subsystems in depth.

| Path                  | Purpose                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------ |
| `src/`                | The app: `app/` shell, `features/` (library, reader, settings), `core/` engine, backend    |
| `src-tauri/`          | The desktop shell (Rust)                                                                   |
| `android/`            | The Android shell (generated by Capacitor; don't hand-edit, re-run `npx cap sync android`) |
| `tests/`              | Mirrors `src/`; sample books in `tests/fixtures/`                                          |
| `docs/`               | Architecture deep dives and the decision log                                               |
| `docs/THIRD_PARTY.md` | Dependency licence audit                                                                   |

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, the
checks a change must pass, and a two-minute smoke test. AI agents: see [AGENTS.md](AGENTS.md).

## Licence

**GNU General Public License v3.0 or later** — see [LICENSE](LICENSE).

PDFs are read by MuPDF (the engine PyMuPDF wrapped), which is
AGPL-3.0-or-later. The two licences are compatible, so the app is distributed
under GPL-3.0-or-later, with MuPDF's AGPL terms applying to the combination
as GPLv3 section 13 says. In practice: every build you distribute (the
installers, the APK, a hosted PWA) conveys MuPDF, so its source must be
available to whoever receives it — this repository, and MuPDF's own, are that
source. This project's _own_ code could still be licensed more permissively;
the _distributed app_ could not be without Artifex's commercial MuPDF licence
or a different PDF engine. Every other dependency is permissive — see
`docs/THIRD_PARTY.md` for the audit and `docs/architecture/decisions.md` for how this came about.

You may use, study, share and modify this program freely. If you distribute
a modified version, you must release your source under the same licence, so
that whoever receives it keeps the same freedoms.

Copyright © 2026 Osman Sahin Guler.
