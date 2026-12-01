# artyom129.github.io

Portfolio of Koncha Artyom, full-stack developer (Python, FastAPI, Rust, C, Next.js, Flutter): [artyom129.github.io](https://artyom129.github.io/).

One static page in eleven languages: English, Russian, Kazakh, Spanish, French, German, Portuguese, Italian, Chinese, Japanese and Arabic (right to left). It shows nine projects with real screenshots and the test count of their last run, and seven smaller ones as tiles. The totals at the top are counted from the cards, so they stay right when a project is added. It also has a four-step description of how a project goes and short answers to the questions clients ask first. The email button opens a message in the visitor's language with three questions ready. The first screen is a pixel city at night, drawn in code: lit windows carry notes with real scenarios from the projects' demo data. The page ends with the same city at sunrise.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page, English text inline |
| `style.css` | Ink palette, IBM Plex Sans and Mono, dark and light themes |
| `script.js` | Translations, language picker, scroll reveals, totals counted from the cards |
| `scene.js` | The pixel city: night behind the hero, sunrise behind the contact block |
| `assets/work/*.webp` | Screenshots taken from each project's `docs/screenshots`, with an 800px copy for smaller screens |
| `og.png` | Link preview, 1200×630, taken from the hero |
| `404.html` | Page for links that lead nowhere |

## Changes

<details open>
<summary><b>v28</b></summary>

- SlotBridge is a tile like the other projects, no separate block and no "in production" label
- test counts in the small tiles are green again and keep the text size
- test counts read correctly in Arabic

</details>

<details>
<summary><b>v27</b></summary>

- totals fixed: 873 tests in 16 projects, now counted on the page
- driftcheck and paymatch translated, page title follows the language
- the city is mirrored in Arabic, so notes and the moon no longer cover the text
- a shade behind the hero text
- 800px screenshots and fewer font files: the page is about 40% lighter
- PNG link preview, 404 page, structured data

</details>

## Run locally

```bash
python -m http.server 8000
```

GitHub Pages serves `main` from the repository root. No build step.
