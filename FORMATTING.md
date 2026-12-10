# Formatting instructions for article TEX files

Article source files live in `<issue>/original/*.docx.tex`. They are
auto-generated from `.docx` sources and need manual formatting fixes before
the issue compiles cleanly. The reference for correct formatting is the
previous issue's `original/` folder — compare when in doubt.

Build instructions are in `AGENTS.md`.

---

## 0. New issue skeleton and conversion

### Skeleton

- Folder name `YY-N` (e.g. `26-4` = 4th issue of 2026), main file
  `zpravy-YY-qN.tex`.
- Copy `.latexmkrc` and the main `.tex` from the previous issue, create an
  empty `original/`.
- Update the title page (`ročník … · číslo … · měsíc rok`) and the back-cover
  colophon line (`Zprávy Sokola Libeň, ročník …, měsíc rok, číslo ….`).
- Until articles arrive, comment out the `\input`s (otherwise the build fails).

### Unpacking and converting

The articles arrive as one zip in `original/`. Unpack it **flat** (the zip has
a top-level folder) and convert with pandoc:

```bash
cd <issue>/original
unzip -j -n -q *.zip
find . -name '*.docx' -exec pandoc -f docx -t latex -o {}.tex {} \;
```

Keep the zip in `original/`.

**Embedded images:** pandoc does not extract images from the docx, it only
writes `\includegraphics{media/imageN.png}`. Find them with
`grep -n includegraphics *.tex` and pull them out of the docx:

```bash
unzip -j -n -q "Article.docx" 'word/media/*' -d media
```

Every docx numbers its images from `image1`, so if more than one docx has
images, extract each into its own folder (e.g. `media/<article>/`) and fix the
paths. Paths must be `original/media/…` (see §9). If one embedded image fully
contains another (e.g. the same diagram with and without extra boxes), use
only the bigger one.

---

## 1. Article headings → `\post`

Every article must start with `\post{Title}`. The docx converter usually
produces one of these instead:

| What you find | What to write |
|---|---|
| `\textbf{Article title}` on its own line | `\post{Article title}` |
| Plain text title on its own line | `\post{Article title}` |
| `\section{...}\label{...}` (tiráž) | `\post{...}` (drop the `\label`) |

The `\post` macro centres the title in the Tyršovo písmo font at `\huge` size.

Some articles arrive with no title at all (obituaries, troop reports): add one,
using the same title the article had in previous issues (check older
`original/` folders).

`\post` and `\subpost` handle two things automatically (see
`zpravy-commands.tex`); don't fix them by hand:
- the first paragraph after the heading is not indented (no `\noindent` needed);
- a heading never stays alone at the bottom of a page (`\needspace`).

**Exception:** if something sits between the heading and the first paragraph
(e.g. a centred italic subtitle), the no-indent applies to that element.
Then put `\noindent` before the first paragraph by hand.

---

## 2. Subheadings → `\subpost`

Internal section headings inside longer articles use `\subpost{Heading}`.
The converter produces them as standalone `\textbf{Heading}` lines (sometimes
also with `\ul{}`). Replace every such line:

| What you find | What to write |
|---|---|
| `\textbf{Heading}` on its own line | `\subpost{Heading}` |
| `\textbf{\ul{Heading}}` on its own line | `\subpost{Heading}` |
| `\ul{Heading}` on its own line | `\subpost{Heading}` |
| `\emph{\textbf{Heading}}` / `\emph{\textbf{\ul{Heading}}}` on its own line | `\subpost{Heading}` |
| `\textbf{HEADING IN CAPS}` | `\subpost{Heading}` (normal case; the font renders caps anyway) |
| `Label:` at the start of a paragraph that introduces a separate topic (e.g. `Rozesílací seznam: …`) | `\subpost{Label}` + the paragraph |

Keep the structure flat — no nesting of subheadings.

Do **not** convert `\textbf{}` that appears *inline* inside a sentence — those
are either event names (keep bold, see §4) or should have the bold removed
entirely.

---

## 3. Quotation marks → `\uv`

Czech quotation marks must use the `\uv{…}` macro. The converter produces
them in several broken forms:

| What you find | What to write |
|---|---|
| `„quoted text``` | `\uv{quoted text}` |
| ```quoted text''` | `\uv{quoted text}` |

Multi-line quotes: collapse the line break inside the argument so the `\uv{}`
is self-contained on one line where possible.

Other variants pandoc produces:
- `„\emph{text}``` → `\uv{\emph{text}}` (italics go *inside* `\uv`)
- `„text ``` (stray space before the closing mark) → `\uv{text}`
- `„text?{\kern0pt}``` → `\uv{text?}`

---

## 3a. Other cleanups

- **Bullet characters** `● ` at the start of paragraphs: remove them and leave
  the items as plain paragraphs. Keep real `itemize` lists.
- **Trailing `~`** at the end of a paragraph (`akcí.~`): remove.
- **Underline** `\ul{…}` in body text and links: remove
  (`\href{mailto:x}{\ul{x}}` → `\href{mailto:x}{x}`).
- **Bare URLs** (`https://…`) → `\url{…}`. Plain-text e-mail addresses in body
  text → `\href{mailto:…}{…}`.
- **Unbreakable e-mail at the end of a paragraph** that sticks out of the
  margin (big `Overfull \hbox` in the log): wrap that one paragraph in
  `{\sloppy … \par}`.
- **Split bolds** like `\textbf{loutkové} \textbf{divadlo}` → one `\textbf{…}`.
- **Editor's initials** (e.g. ` vj` at the end of an intro paragraph) are not
  part of the text. Remove them and use the person as the `\signature`.

---

## 4. Bold text — keep only event/activity names

Articles often arrive with large blocks of `\textbf{}` wrapping entire
sentences, schedule info, or closing paragraphs. **Remove the bold** from
everything that is not a named event, competition, or standing activity.

### Keep `\textbf{}`
- Named events and competitions: *Zimní soutěž*, *Nominační závody žáků*,
  *Letní disciplíny*, *O nejvěrnější docházku*, *Vánoční nadílka*, *Silvestr
  cvičitelů*, *Šibřinky*, *Memoriál Jana Vorla*, *Dětský den*, *Jarní Výlet
  Libeňského Sokola*, *Závody všestrannosti*, *Praha Open*, *Finále ZZZ*,
  *Open house*, *Zakončovací táborák*, …
- Standing activity names: *turistické oddíly*, *letní tábor*, *cvičení mužů*,
  *oddíl šplhu*, *Přetah lanem*
- System name: *systému EOS*

### Remove `\textbf{}`
- Schedule sentences ("Mladší žáci cvičí v út a čt…")
- Holiday notices ("O velikonočních prázdninách…")
- Introductory labels ("O kluky se stará náš mužský cvičitelský sbor…",
  "V~matrice")
- Dates embedded in event reports ("14. 3. 2026", "9. ledna 2026", …)
- Inline back-references to events already covered by their own `\subpost`
  heading (e.g. bold "Šibřinky" in the body text when `\subpost{Šibřinky}`
  already exists)
- Descriptive phrases ("začne podle počasí, nejdříve však…")
- Any sentence or whole paragraph that is bold only for emphasis
  ("Děkujeme za používání…", "Program máme opravdu bohatý…", "Výsledky
  závodů…", etc.)
- Location sentences and tábor details
- Bold periods `\textbf{.}` — always remove

---

## 5. Signatures → `\signature`

Each article ends with the author's name (and optionally role/contact).
The converter leaves these as plain text or wrapped in `\textbf{}` / `\hl{}`.
Replace with the two-argument macro:

```latex
\signature{Jméno Příjmení}{role\\tel.: 123 456 789}
\signature{Jméno Příjmení}{e-mail: foo@sokol-liben.cz}
\signature{Jméno Příjmení}{}          % no role/contact
\signature{Jméno, Jméno, Jméno}{}    % multiple authors
```

The macro right-aligns the name in bold, with the second argument below it.

Common patterns to replace:

| What you find | What to write |
|---|---|
| `Pohodové jaro Vám přeje Jiří Novák (Jirkan), starosta tel.: …` | `\signature{Jiří Novák (Jirkan)}{starosta\\tel.: …}` |
| `24. 3. 2026 Jiří Novák (Jirkan), cvičitel (602 284 198)` | `\signature{Jiří Novák (Jirkan)}{cvičitel\\tel.: 602 284 198}` |
| `Dana Cejpková` + `mobil: …` + `\begin{quote}e-mail: …\end{quote}` | `\signature{Dana Cejpková}{mobil: …\\e-mail: …}` |
| `\textbf{\hl{Anežka Nováková}}` | `\signature{Anežka Nováková}{}` |
| `Tomáš Dragoun` (standalone last line) | `\signature{Tomáš Dragoun}{}` |

---

## 6. Stray `\hl{}` wrappers

The converter occasionally wraps *entire articles* in `\hl{…}` (yellow
highlight). Remove all `\hl{}` wrappers from article body text. The `\hl{--}`
form used for em-dashes in the tiráž is intentional and should be left alone.

---

## 7. Tiráž

The tiráž file (`tiráž.docx.tex`) needs the auto-generated `\section{…}\label{…}` replaced with `\post{…}` like any other article heading. The
`\hl{--}` separators between names in the credits line are intentional.

Since 26-3 the tiráž is **not** `\input`: the red back cover has the colophon
hardcoded. Use `tiráž.docx.tex` only to check that the back-cover text (date,
issue number, names) matches.

## 7a. Úvodník

- The úvodník author goes into the header block in the main `.tex`
  (`{\hfill\textbf{…}}`).
- The article file still starts with `\post{<title>}` and ends with
  `\signature{<author>}{…}` (same as 26-3).
- Footnotes (`\footnote{…}`) from the docx are kept.

---

## 8. Termínová listina → table rows

The `termínová listina.docx.tex` file arrives as plain prose lines (one event
per line, date and description on the same line separated by a space). It must
be reformatted as LaTeX table rows so it slots into the `tabular` environment
in the main `.tex` file.

**Target format — one row per line:**

```latex
<date> & <description> \\
```

### Rules

- **Date cell** (before `&`): date + day abbreviation in parentheses.
  - Use a space after every dot: `8. 5. (pá)`, not `8.5.(Pá)`.
  - Lowercase day abbreviations: `(so)`, `(ne)`, `(pá--ne)`, etc.
  - Use `--` (two hyphens, LaTeX en-dash) for date ranges: `17.--19. 4.`
- **Description cell** (after `&`): the event name/details.
  - Use `--` for dashes in text too: `10--18h`, `Praha Open -- závody`.
  - Merge duplicate entries for the same date into one row.
  - Remove time details that belong in the article body rather than the
    schedule overview, unless they are essential (e.g. `16:30--19h` on
    Dětský den is fine to keep).
- Each row ends with ` \\` (space + double backslash); the last row may omit it.
- No blank lines between rows.
- Drop the year from dates (the list covers the next few months).
- If two events share a date, merge them into one row separated by `;`.
- Drop the closing note (`Sledujte naše stránky a zprávy ze systému EOS…`).
  The main `.tex` already has a fixed note under the box.
- **Box height:** `\newcommand{\boxheight}{…}` in the main `.tex` must grow
  with the number of rows. Values used so far: 11 rows → 8cm, 12 → 9.5cm,
  14 → 12cm, 16 → 12.5cm, 19 → 13cm.
- A `15pt Overfull \hbox` warning from this box is part of the template
  design and appears in every issue — ignore it.

### Example

```latex
11. 4. (so) & 70. Jarní Výlet Libeňského Sokola \\
12. 4. (ne) & župní kolo Zálesáckého Závodu Zdatnosti \\
17.--19. 4. (pá--ne) & župní závody všestrannosti \\
od 1. 5. & spuštěna registrace na školní rok 2026/27 pro oddíl rodiče a děti, předškolní děti \\
červen & předškolní děti si mohou vyzkoušet hodiny mladšího žactva \\
4.--18. 7. & stanový tábor Káňat \\
```

---

## 9. Placing images into articles

Images for an issue live in `<issue>/original/` alongside the `.docx.tex` files.
After each conversion run, check whether any image files are present and place
them in the right article.

### Identifying which image belongs where

1. **List the folder**: `ls <issue>/original/` — image files stand out by
   extension (`.jpg`, `.JPG`, `.png`).
2. **Match by filename**: the image name usually mirrors the article name
   (e.g. `skipping.jpg` → `skipping.docx.tex`, `tabor kanata (1).jpg` →
   `Káňata.docx.tex`, `úvodník.JPG` / `úvodník_.jpg` → `1.úvodník_.docx.tex`).
3. **Distinguish photo type by file size** (`ls -lh <issue>/original/*.jpg`):
   - **< ~100 KB** → almost certainly a QR code or small logo.
   - **> 1 MB** → a proper photograph.
4. **Read the article text** for placement clues:
   - `"QR kódu níže"` → put the QR-code image right after
     `"Děkujeme za každou podporu."` and before `\signature`.
   - `"\textbf{Popis k fotografii N:}"` → the article already contains the
     caption text; replace it with the actual image + caption block (see below).
   - No explicit hint → place the photo after `\signature` at the end.

### LaTeX patterns

**Full-width photo** (most common — team/action shot, tábor photo, …):

```latex
\vspace*{12pt}
\noindent\includegraphics[width=\textwidth]{original/filename.jpg}
```

Or centered (slightly narrower feel):

```latex
\vspace*{12pt}
\begin{center}
\includegraphics[width=\textwidth]{original/filename.jpg}
\end{center}
```

**QR code** (centered, ~40 % width):

```latex
\begin{center}
\includegraphics[width=0.4\textwidth]{original/qrcode.jpg}
\end{center}
```

**Two photos side by side with captions** (replaces `\textbf{Popis k fotografii N:}` lines):

```latex
\vspace*{12pt}
\begin{center}
\begin{minipage}{0.47\textwidth}
\includegraphics[width=\linewidth]{original/photo1.jpg}

\small\textit{Caption for photo 1}
\end{minipage}
\hfill
\begin{minipage}{0.47\textwidth}
\includegraphics[width=\linewidth]{original/photo2.jpg}

\small\textit{Caption for photo 2}
\end{minipage}
\end{center}
```

**Inline wrapfigure** (portrait photo next to running text):

```latex
\setlength{\intextsep}{0pt}%
\setlength{\columnsep}{12pt}%
\begin{wrapfigure}{r}{0.3\textwidth}
\includegraphics[width=\linewidth]{original/portrait.jpg}
\end{wrapfigure}
```

**Four portrait photos** (e.g. a photo series from a competition) → a 2×2
grid after the signature:

```latex
\vspace*{12pt}
\begin{center}
\begin{minipage}{0.45\textwidth}\includegraphics[width=\linewidth]{original/a.jpg}\end{minipage}\hfill
\begin{minipage}{0.45\textwidth}\includegraphics[width=\linewidth]{original/b.jpg}\end{minipage}

\vspace*{8pt}
\begin{minipage}{0.45\textwidth}\includegraphics[width=\linewidth]{original/c.jpg}\end{minipage}\hfill
\begin{minipage}{0.45\textwidth}\includegraphics[width=\linewidth]{original/d.jpg}\end{minipage}
\end{center}
```

**Portrait + extra photos** (e.g. an obituary): the portrait as a `wrapfigure`
(~0.35\textwidth) at the start of the body, the other photos side by side after
the signature.

**Image at the bottom of a page:** if an image ends up alone with the signature
on the last page of an article, make it a bottom float. Anchor it early in the
article (after the 1st–2nd paragraph): LaTeX puts it at the foot of that page
and lets the text and signature flow onto the next one.

```latex
\begin{figure}[b!]
\centering
\includegraphics[width=0.8\textwidth]{original/media/image1.png}
\end{figure}
```

### Posters (PDF) as full pages

Posters arrive as single-page A4 PDFs. Insert them as a full page (scaled to
A5) **next to the article they relate to**, e.g. a puppet-show poster after
the articles that mention the show. Add `\usepackage{pdfpages}` to the main
`.tex` preamble (after the `\include` of `zpravy-commands.tex`):

```latex
\clearpage
\includepdf[pages=1]{original/resized/poster.pdf}
```

`\includepdf` adds its own page break after the poster and draws no red
stripe or page number over it.

### Resolution and PDF size

The PDF is printed at A5, but mostly read on screen. Target **~250–350 ppi
at the printed size**; anything above that just inflates the file. The whole
issue should come out at about **2 MB** (26-4: 1.75 MB at 34 pages).

1. After building, check the images:
   `pdfimages -list zpravy-YY-qN.pdf` (columns `x-ppi`, `size`).
2. Make smaller **copies** into `original/resized/` (keep the originals in case
   a print shop wants them) and switch the paths to `original/resized/…`:

   ```bash
   cd <issue>/original && mkdir -p resized
   # width in px ≈ printed width in inches × 300
   # (full width = \textwidth ≈ 11.8 cm ≈ 1100 px; 0.45\textwidth ≈ 640 px;
   #  0.35\textwidth ≈ 500–600 px)
   magick photo.jpg -resize 640x -strip -quality 85 resized/photo.jpg
   ```

3. **Posters:** their photos are often stored lossless (flate) and take
   3–5 MB. Recompress them to JPEG with Ghostscript without lowering the
   resolution; the text stays vector:

   ```bash
   gs -q -dNOPAUSE -dBATCH -dSAFER -sDEVICE=pdfwrite -dCompatibilityLevel=1.6 \
      -dPDFSETTINGS=/ebook -dDownsampleColorImages=true -dColorImageResolution=200 \
      -dColorImageDownsampleThreshold=1.5 -dAutoFilterColorImages=false \
      -dColorImageFilter=/DCTEncode -dJPEGQ=85 \
      -sOutputFile=resized/poster.pdf poster.pdf
   ```

   Then compare a zoomed-in crop of the original and the compressed version
   (`pdftoppm -r 150`) to make sure nothing got visibly worse.

4. Images under ~150 ppi (e.g. low-res images embedded in a docx) can't be
   improved — leave them as they are.

### File-path rules

- Paths are **relative to the issue directory** (where `zpravy-*.tex` lives),
  so always prefix with `original/`: `{original/filename.jpg}`.
- **Spaces and special characters in filenames** work fine — the LaTeX engine
  used (XeLaTeX/LuaLaTeX) handles them. Just keep the filename inside `{…}` as
  usual: `{original/tabor kanata (1).jpg}`.

---

## Workflow summary

1. For each `*.docx.tex` in `<issue>/original/`:
   - Replace the first-line title with `\post{…}`
   - Replace standalone `\textbf{Heading}` / `\textbf{\ul{Heading}}` lines with `\subpost{…}`
   - Replace `„…``` and ` ``…''` with `\uv{…}`
   - Replace the closing author line with `\signature{…}{…}`
   - Strip `\textbf{}` from everything that is not an event/activity name
   - Remove stray `\hl{}` wrappers from body text
   - Remove `●` bullets, stray `~`, `\ul`; fix URLs and e-mails (§3a)
2. Place images into their articles (see §9 above).
3. Update the main `<issue>/zpravy-*.tex` file (see §10 below).
4. Compile (XeLaTeX via latexmk, see `AGENTS.md`) and check the output (§11).
5. Shrink oversized images and posters (§9 "Resolution and PDF size").
6. Give the user a list of content issues in the text (§12).

---

## 10. Updating the main `.tex` file for a new issue

When starting a new issue, copy the previous issue's main `.tex` file as the starting point and update its `\input{}` calls to match the new `original/` folder.

### Fixed structure (keep in every issue)

| Block | What to do |
|---|---|
| Title page (red, hardcoded) | Update ročník/číslo/month/year in `{\large ročník … · číslo … · měsíc rok}` |
| Úvodník header | Update the author name in `{\hfill\textbf{…}}` |
| `\input{original/1.úvodník_.docx.tex}` | Keep; the filename always starts with `1.` |
| Termínová listina (red page with `tikzpicture`) | Keep structure; `\input{original/termínová listina.docx.tex}` |
| `\input{original/2.starosta.docx.tex}` | Keep; filename always starts with `2.` |
| Back page ("se sokolským nazdar!") | Keep as-is |

### Numbered articles

Files named `1.…`, `2.…`, `3.…` go first in that numeric order, after the termínová listina block. They map to fixed structural slots (úvodník, starosta, specific section report) and should be placed exactly where the previous issue had them.

### Unnumbered articles

All remaining `*.docx.tex` files (except `termínová listina`, `tiráž`, and the numbered ones) are the body articles. The previous issue will contain some of the same recurring articles and some that have been removed or renamed. The procedure:

1. List all files in `<issue>/original/` — `ls 26-1/original/*.tex`
2. Compare against the `\input{}` lines in the previous issue's main `.tex`.
3. For each `\input` in the old file:
   - If the same filename exists in the new `original/` → keep it.
   - If only a renamed/replacement file exists (e.g. `zprávy_listopad_2025_predskolaci` → `zpravy_brezen_predskolaci_2026`) → swap it.
   - If no replacement exists → remove that `\input` line.
4. For any new file in the new `original/` not present in the old file → add an `\input` line in a sensible position (group similar topics together).

The numbered files must stay in their numeric order. The order of the other
articles is up to us: group related topics together (girls' sections, sports,
preschool + parents and children, hiking troops, culture, …). Put an obituary
right after the numbered articles, especially if the starosta mentions the
death.

### Tiráž

Not `\input` (since 26-3) — the back cover has the colophon hardcoded, see §7.

### Page breaks and spacing between articles

Use the same rhythm as the previous issue:
- `\clearpage` before articles that should always start on a new page (longer pieces, Jilm+Veverky, Káňata, etc.)
- `\vspace*{24pt}` between shorter articles that can flow on the same page.
- When in doubt, prefer `\vspace*{24pt}` and adjust after compiling.
- A short article (~10–15 lines) is a good filler for a half-empty page at the
  end of another article — put it there instead of letting it create its own
  nearly empty page.

---

## 11. Checking the built PDF

- `grep -E '^!|Overfull|Output written' zpravy-YY-qN.log`: overfull boxes
  under ~5pt are invisible. Fix bigger ones (typically a long e-mail, §3a),
  except the known 15pt one from the termínová listina box.
- Go through the pages (to save context, let a subagent render them with
  `pdftoppm -r 50 -png` and review them) and look for:
  - nearly empty pages (only a few lines or just a signature);
  - images pushed onto their own page;
  - posters cut off or with a blank page next to them;
  - the termínová listina box overflowing.
- Quick text check without rendering: the last line of each page —
  `pdftotext -f N -l N -layout file.pdf - | grep -v '^\s*$' | tail -2`.
- The user renames the finished PDF to `zpravy-YY-qN-vK.pdf`. After further
  edits, rebuild and rename again when asked.

---

## 12. Content corrections

Formatting must not change the wording. Things that look like mistakes go to
the user as a list, and only the ones they approve get fixed. Things worth
checking:
- **Days of the week vs dates** — check against the calendar (e.g. "V neděli
  3. dubna" when 3 April 2027 is a Saturday). The termínová listina tends to be
  more accurate than the articles.
- Wrong year (e.g. payments "for the 2nd half of 2027" written in December 2026).
- Punctuation in lists of names (`J. Kubišta, (34)`, `P. Ettel. F. Zacharov`),
  grammatical agreement (`děti se posadili` → `posadily`).
- Obvious typos (`Zálesáckéko` → `Zálesáckého`) can be fixed directly and
  mentioned in the report.

Known exceptions — **do not flag or change these**:
- Tomáš Dragoun's role is **náčelnice** — it's correct, even though it looks
  like a mistake.
- The wording of the "Sokolská kapka krve" article (Vít Jakoubek) — leave it
  as is, even if it seems clumsy.
