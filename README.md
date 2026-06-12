# VLA Toolkit

Tampermonkey userscript for [Virtual Learning Academy](https://virtuallearningacademy.net) student pages.

Unlocks copy/paste on lesson questions and keeps your session alive automatically.

---

## One-click install

**Requires [Tampermonkey](https://www.tampermonkey.net/)** (Chrome, Edge, or Firefox).

[![Install with Tampermonkey](https://img.shields.io/badge/Install-Tampermonkey-0066cc?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZiIgZD0iTTEyIDJDNi40OCAyIDIgNi40OCAyIDEyczQuNDggMTAgMTAgMTAgMTAtNC40OCAxMC0xMFMxNy41MiAyIDEyIDJ6bS0yIDE1bC01LTUgMS40MS0xLjQxTDEwIDE0LjE3bDcuNTktNy41OUwxOSA4bC05IDl6Ii8+PC9zdmc+)](https://raw.githubusercontent.com/COMPLEXWASTAKEN/virtuallearningacademy/main/vla-enable-copy-paste.user.js)

Click the badge above → Tampermonkey opens → **Install**.

### Install page (optional)

Enable **GitHub Pages** (Settings → Pages → source: `main` / `/docs`) for a nicer landing page:

`https://COMPLEXWASTAKEN.github.io/virtuallearningacademy/`

---

## Features

| Feature | Description |
|---------|-------------|
| **Copy / paste unlock** | Re-enables selecting and copying question text, key terms, and pasting into answer fields |
| **Iframe support** | Injects into the `#DisplayQuestions2` iframe used on `LessonRead.aspx` (split-screen & exams) |
| **Session keep-alive** | Refreshes the session every 20 minutes and auto-clicks **Stay Signed In** when the timeout popup appears |

### Supported URLs

- `https://virtuallearningacademy.net/Student/*`
- `https://www.virtuallearningacademy.net/Student/*`

Works on `LessonRead.aspx`, `LessonQuestions.aspx`, and other student pages that use the VLA session banner.

---

## Manual install

1. Install Tampermonkey.
2. Open **Tampermonkey → Create a new script**.
3. Paste the contents of [`vla-enable-copy-paste.user.js`](./vla-enable-copy-paste.user.js).
4. Save (`Ctrl+S`).

---

## Push to GitHub

Repo is configured for **COMPLEXWASTAKEN**. Create the repo on GitHub first, then:

```powershell
cd "C:\Users\derek\Desktop\Trusted\Tools\browser_tools\virtuallearningacademy"
git add .
git commit -m "Add VLA Toolkit Tampermonkey userscript"
git branch -M main
git remote add origin https://github.com/COMPLEXWASTAKEN/virtuallearningacademy.git
git push -u origin main
```

Then enable **GitHub Pages** from the `/docs` folder if you want the install landing page.

---

## How it works

**Copy/paste** — Overrides VLA’s `blockCopy`, `blockPaste`, and `blockCtrlKeys` handlers, removes `.no-copy` restrictions, and injects into the questions iframe after it loads (not while still `about:blank`).

**Session keep-alive** — Calls the site’s own `resetTimer()` and `KeepSessionAlive()` on a schedule, and clicks `#keep` when the “Need More Time?” overlay appears.

---

## License

[MIT](./LICENSE)

---

## Disclaimer

This is an unofficial browser tool, not affiliated with Virtual Learning Academy. Use at your own discretion and in line with your school’s policies.
