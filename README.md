<img src="docs/icon.png" width="96" alt="GLaTeX 2 logo">

# GLaTeX 2

Write LaTeX in Google Docs and compile it to PDF in your browser. There is no server and nothing to install.

GLaTeX 2 is a Google Docs add-on written in Google Apps Script. The Doc holds the LaTeX source, so you keep everything Google Docs offers: sharing, comments, suggestions and version history. Compiling runs on your own computer, inside the browser tab. [Siglum](https://github.com/SiglumProject/siglum) provides pdfTeX from TeX Live 2026 compiled to WebAssembly.

Based on the original GLaTeX by Beyazit Yalcinkaya, Sina Sehlaver and Sena Terzi, which used a Chrome extension, a compile server and a local compiler.

## Features

- **Preview tab.** The PDF opens in its own browser tab next to the Doc. You can compile, zoom and download.
- **Find the source.** Double-click a spot in the PDF to see which tab and line it comes from. That line flashes yellow in the Doc.
- **Errors by location.** Errors are listed with the tab and line they come from, e.g. `Tab "intro", line 12`.
- **Projects with several files:**
  - Each tab of the Doc is a file: a tab named `intro` is `intro.tex`, and `refs.bib` is `refs.bib`. The main file is the first tab that contains `\documentclass`.
  - `\input`, `\include`, `\subfile`, `\bibliography`, `\usepackage` and `\documentclass` also find files from Google Drive: Google Docs, `.tex`, `.bib`, `.sty` and `.cls` files, e.g. `\input{chapters/two}` or `\usepackage{styles/mine}`.
  - GLaTeX 2 only sees the Drive files you give it: choose **Extensions > GLaTeX 2 > Add project files from Drive**, open the project folder in the file picker and select its files. Picked files stay available, so this is needed once per file. Files are matched by name; the folder in a path (`chapters/`) is ignored.
- **Images:**
  - `\includegraphics` takes PDF, PNG and JPG files from Drive (picked as above; `\graphicspath` works). It also takes Google Drawings, and images inserted into the Doc whose alt text is the file name.
  - SVG files are converted to PDF in the browser, including draw.io exports. Both `\includegraphics{x.svg}` and the `svg` package's `\includesvg` work.
- **Bibliographies.** BibTeX runs automatically. Biber is not available, so use `biblatex` with `backend=bibtex`.
- **Code-editor look** with light and dark themes:
  - Every line is set in a monospaced font, and the page is pageless with a light or dark background.
  - LaTeX tabs get syntax highlighting for commands, braces, environments, maths, comments and verbatim/listings.
  - `.bib` tabs get BibTeX highlighting.
  - The preview tab colours all tabs when it opens. After that it recolours only the lines that changed.
- **Menus** for Greek letters, arrows, relations and other symbols, and for standard environments.

## Setup

GLaTeX 2 is a container-bound Apps Script project. The files are in [`add-on/`](add-on/).

1. Open the Google Doc and go to **Extensions > Apps Script**.
2. Create the project files and paste in the contents from `add-on/`:
   - `Code.gs`
   - `Highlight.gs` (add it with **+ > Script**)
   - `preview.html` and `picker.html` (add them with **+ > HTML**)
   - `appsscript.json` (to see this file, enable **Project Settings > Show "appsscript.json" manifest file**)

   The manifest turns on the Google Docs API (the "Docs" advanced service), which sets the page colour, and the Google Drive API (the "Drive" advanced service), which finds the Drive files you picked.
   The file picker needs a standard Google Cloud project linked to the script (**Project Settings > Google Cloud Platform project**). In that project:
   - enable the **Google Picker API** and the **Google Drive API**;
   - create an API key (**APIs & Services > Credentials > Create credentials > API key**), restrict it to the Google Picker API, and paste it into `PICKER_API_KEY` in `Code.gs`;
   - put the project's number into `CLOUD_PROJECT_NUMBER` in `Code.gs`.
3. Deploy the preview as a web app: **Deploy > New deployment > Web app**.
   - Set "Execute as" to **User accessing the web app**.
   - Set "Who has access" to **Anyone with a Google account**.
4. Copy the web app URL (ending in `/exec`) into `WEB_APP_URL` near the top of the preview section in `Code.gs`, then save.
   - A `/dev` URL from **Deploy > Test deployments** also works, but only for people who can edit the script. It always runs the latest saved code.
5. Reload the Doc and choose **Extensions > GLaTeX 2 > Start GLaTeX 2**. Accept the permissions prompt.

## Usage

- **Start GLaTeX 2** applies the editor look and opens the preview tab.
- **Open preview** opens the preview tab again.
- **Recommended: use the preview in split view, side by side with the Doc.** Use your browser's split view (in Chrome, right-click the preview tab and choose *Add tab to split view*), or drag the preview tab out into its own window and snap the two windows to the left and right halves of the screen.
  - You see the PDF while you write.
  - The preview tab compiles and keeps the syntax colours in the Doc up to date. Browsers slow down tabs that are hidden behind others, so colours update much faster when the preview is visible.
- The first compile downloads the TeX engine and fonts, which takes a little longer. They are cached in the browser afterwards.
- Keyboard shortcuts in the preview tab:

  | Action | Shortcut |
  | --- | --- |
  | Compile | Ctrl+S or Ctrl+Enter |
  | Download | Ctrl+D |
  | Zoom | Ctrl+− and Ctrl++ |
  | Search the PDF | Ctrl+F, then Enter / Shift+Enter (or F3) for the next / previous match, Esc to clear |
  | Find the source of a spot in the PDF | Double-click it |

- **Double-click in the PDF** to find its source (using SyncTeX):
  - The bar under the toolbar shows the tab and line, e.g. `Tab "intro", line 12`, and the line flashes yellow in the Doc for a few seconds.
  - The Doc is not scrolled there: a web page cannot move the cursor or scroll the Doc in another tab.
  - Lines in files from Google Drive (not tabs of this Doc) are only named, not highlighted.

- The ☾/☀ button in the preview, or **Light theme** / **Dark theme** in the menu, switches the Doc's theme.

### Recommended Google Docs settings

Docs' typing helpers change LaTeX source. Turn these off under **Tools > Preferences**:

- Automatically capitalise words
- Use smart quotes
- Automatically detect lists
- Automatic substitution, e.g. `--` → `–`

Under **Tools > Spelling and grammar** you may also want to switch off the checks. They cannot be limited to prose, so they mark commands too.

## Limitations

- **Compiler:**
  - Only pdfLaTeX. There is no shell-escape, so `minted`, `pythontex` and external tools do not work.
  - No Biber.
- **Live updates:**
  - Google Docs gives scripts no "on edit" event, so the preview tab checks for changes every few seconds. Highlighting only updates while the preview is open, and browsers slow down background tabs.
  - The first colouring of a long document takes a while.
  - Recoloured lines lose bold, italic, underline and highlight colours, which LaTeX ignores anyway.
- **Drive files:** GLaTeX 2 uses the narrow `drive.file` permission, so Drive files must be picked once with **Add project files from Drive**. If two picked files have the same name, the most recently changed one is used.
  - Google's file picker needs third-party cookies for Google. If it says *"Can't access your Google Account"*, allow them, e.g. in Chrome add `[*.]google.com` and `[*.]googleusercontent.com` under `chrome://settings/cookies` → *Allowed to use third-party cookies*, then reload the Doc. In Firefox, turn off Enhanced Tracking Protection for `docs.google.com`; in Brave, turn off Shields for it. Incognito windows always block these cookies.
- **Sharing:** the preview needs the permissions in `appsscript.json` on first use. A public Google Workspace Marketplace listing needs Google's OAuth verification, because the Docs scope is sensitive.

## How it works

| Part | Runs on | Role |
| --- | --- | --- |
| `Code.gs` | Google's servers | Menus; serves the preview web app (`doGet`); collects the project's files (tabs, Drive files, images) for the compiler, sending only files that changed since the last compile; flashes a source line for the double-click |
| `Highlight.gs` | Google's servers | Theme and editor look; line-by-line LaTeX and BibTeX syntax highlighting |
| `picker.html` | Your browser (Docs dialog) | Google's file picker for giving GLaTeX 2 access to Drive files |
| `preview.html` | Your browser | Runs pdfTeX/BibTeX via Siglum in a Web Worker, converts SVGs with svg2pdf.js, shows the PDF with pdf.js, and maps a double-click to a source line with SyncTeX |

## License

See [LICENSE](LICENSE).
