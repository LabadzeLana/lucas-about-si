---
name: si-book
description: Context and working rules for "Si's Book" (სის წიგნი), the bilingual (Georgian/English) flip-book that 8-year-old Lucas wrote about Si the poodle. Use for any task in this folder: editing or translating the book's text, changing its design, adding photos or pages, icons, or previewing the book.
---

# Si's Book (სის წიგნი): project guide

## What it is
A digital copy of a handwritten, hand-drawn, thread-bound book by **Lucas (ლუკასი), age 8**, about **Si (სი)**, a red toy poodle. It's a web page you flip through like a real book: two-page spreads with a 3D page turn on wide screens, one page at a time on phones. It's in **Georgian (the main language) and English**. A viewer also shows photos of the original handwritten pages.

## Files
- **`index.html`**: THE book. It's a single self-contained file (~4 MB): every image is built in as a base64 `data:` URI, so it can be shared on its own.
- `index.before-*.html` / `index.backup.html`: backups made before each big change. Don't edit these.
- `favicon.jpeg`: the round pink Si poodle badge. It's built into index.html as the favicon (64px round PNG), the apple-touch-icon (180px) and the logo in the top bar.
- `IMG_*.jpeg`, `Si.JPG`: source photos.
- `si-book/`: an **OLD** version split into several files (`index.html` + `content.js` + `images/` + `original/`). It has none of the English text, the redesign or the favicon. Don't update it unless the user asks; use it only to find the source images.
- `.claude/launch.json`: preview server config `si-book` (python http.server on port 8765).

## How to edit index.html safely
- **Never Read the whole file.** The base64 images flood the context. To look at code, strip the data URIs first:
  `sed -E 's/data:[^"]{200,}/DATA/g' index.html | sed -n 'X,Yp'`
  and use `grep -n` to find line landmarks.
- Change the file with **Edit** using short, unique strings that contain no data URIs, or with a small `python3` script that does `s.replace(old, new)` after `assert s.count(old)==1`.
- **Before any big change, make a backup:** `cp index.html index.before-<change>.html`.

## Structure inside index.html
- `<style>` sections, in order: the base book styles, then `/* ===== redesign: flat controls ===== */`, which comes last and wins.
- GitHub: https://github.com/LabadzeLana/lucas-about-si (public, branch `main`). Backups and full-size photos are left out by `.gitignore`. Commit and push only when the user asks. GitHub Pages isn't turned on.
- `<header>`: the logo img, `#brand`, the `.lang` toggle (`.lang-pill` + `button[data-lang=ka|en]`), `#btnOrig` (contains `#btnOrigLbl`).
- `<footer>`: `.navbar` with `#prev`, `.meta` (`#count` + `.progress > #progressBar`), `#next`. Prev/next use SVG chevrons.
- `#orig`: the viewer for the original handwritten pages (`#origTitle`, `#origClose` > `#origCloseLbl`, `#origPrev/#origNext`, `#origThumbs`).
- Script 1: **`window.BOOK`**, the Georgian content plus all the image data URIs. Page types: `cover, photo, toc, text, drawing, characters, original-invite, back`. Text pages can have `chapter`, `title`, `body[]`, `img`, `drawing:true` and `continued:true`.
- Script 2:
  - **`window.BOOK_EN`**, the English text only, with `pages[i]` lined up by index with `BOOK.pages` and merged over it with `Object.assign`.
  - `original[]` labels.
  - **`window.UI_TEXT.ka / .en`**, every piece of interface text: buttons, "Chapter N", Cover/Back cover, the invite text, alt texts and so on.
- Script 3 (the app): it builds `BOOKS = {ka, en}`. The language comes from `?lang=en` or else localStorage `si-book-lang`; the default is `ka`. `renderPage(i)`, `build()`, `update()` (count text and progress bar), `sizeFor()` (top 72px, bottom 84px) and `applyStatic()` / `setLang()`. `setLang` rebuilds and keeps the current page.
- **Adding or changing text = change it in BOTH `BOOK` and `BOOK_EN` (and `UI_TEXT` for interface strings).** Never hard-code Georgian text in the render code; use `UI.*`.

## Content and translation conventions
- Characters: Si (სი), Bobby (ბობი, Lucas's dog, his "dog-brother"), Lucas (ლუკასი, the author), Lasha Labadze (ლაშა ლაბაძე, Lucas's dad and Si's uncle), Keta Pantskhava (ქეთა ფანცხავა, Bobby's mom), Lana (ლანა, Si's mom), Nino, Gocha, Izo.
- Si is referred to as **she/her** in the English text. This was Claude's choice and the user didn't object; change it if they say otherwise.
- Keep Lucas's childlike voice in translations ("so to speak", "will probably be in the next chapter"). Don't polish it into adult prose.
- Chapters in the TOC: 1 Bringing Si Home, 2 Meet Si, 3 Who Bobby Is, or Where He Came From, 4 Bobby's and Si's Parents. The TOC `page` numbers point to pages counted from 1.

## Design system (keep it)
- Warm, simple and childlike, with **flat** controls: no shadows, gradients or blur on buttons; hover only changes the colour.
- Colours: page background `#efe6da`, paper `#fffdf8`, ink `#2f2a26`, muted `#7a6f66`, pink `#f4a9c4`, deep pink `#e98fb0`, red `#d9473f`, thread `#1f2a44`. The flat button tile is `#f5ece0` (hover `#efe2d1`), the border line `#e6d9c8`, and the bars `#fffaf3`.
- Fonts: Noto Serif Georgian for body text and Noto Sans Georgian for interface text (Google Fonts). English pages use Georgia first.
- Photos: only the "This is Si." page (page 2) is a polaroid with pink tape. Photos on text pages (pages 7, 9 and 11) are **plain rounded pictures** (`.pic`). The user tried taped snapshot frames for these and chose to keep them plain, so don't add frames back. Lucas's drawings stay unframed (`mix-blend-mode:multiply`).
- Chapter 1 is split over two pages: page 4 has the first two paragraphs and Lucas's drawing of the hands and the tree, and page 5 has the New Year paragraph and Si by the golden tree (`Si-tree.jpeg`). There's no separate drawing page any more.
- Page 2 ("This is Si.") has a pink "Listen to Si's voice" / „მოუსმინე სის ხმას" button that plays Si barking, sound only (`window.SI_VOICE`, AAC base64, ~17 s, taken from `Si barking.mov` with `afconvert`; ffmpeg isn't installed). It switches to "Stop" while playing. The code is `toggleVoice()` / `syncVoice()`.
- Page 9's photo is Bobby in a bow tie (`bobbie.jpeg`). A text page can set `imgPos` (CSS object-position, e.g. "50% 40%") to choose which part of a cropped photo stays in view. To swap a photo, replace the base64 `img` of that page in `window.BOOK` (find it by a nearby unique Georgian sentence).
- The cover and back cover are pink with dark thread stitches on the spine.

## How the user likes to work
- **For design changes: build a preview first and wait for approval.** Copy to `index.redesign.html` (or similar), make the changes there, and show it in the built-in browser pane (preview server `si-book`, then go to `http://localhost:8765/<file>`). Apply it to `index.html` only after the user confirms. Back up before applying and delete the preview file afterwards.
- Small, clearly specified changes (for example "use the favicon there") can go straight into `index.html`, with a backup.
- Phones: portrait shows one page at a time. A phone on its side (height < 500px) gets a slim top bar, side arrows and a two-page spread (`shortLandscape()`, CSS `/* ---------- phones ---------- */`). `fitText()` shrinks body text by up to 20% on text-only pages that would overflow. Swipe needs more than 40px of horizontal movement. To test touch, dispatch `TouchEvent`s on `#stage` in the browser pane with `resize_window` presets (375x812, 360x640, 320x568, 812x375).
- Always check in the browser pane after a change: turn pages with the ArrowRight key, check both languages and look at the console for errors.
- The user writes in English, and the book content is in Georgian plus English.
