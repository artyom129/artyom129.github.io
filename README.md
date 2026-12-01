# artyom129.github.io

Portfolio of Koncha Artyom, full-stack developer (Python, FastAPI, Rust, C, Next.js, Flutter): [artyom129.github.io](https://artyom129.github.io/).

One static page in eleven languages: English, Russian, Kazakh, Spanish, French, German, Portuguese, Italian, Chinese, Japanese and Arabic (right to left). It presents full-stack work in three groups: full-stack apps (Riverline, NFC Pass System, AIvera, RelayDesk), Rust and C tools with their measured speed-ups (driftcheck 159×, paymatch 119×), and backends and automation, plus five platform building blocks. SlotBridge, the booking app in production, is featured on its own. Every card shows the test count of the project's last run: 1,083 tests across twenty projects. The page also has six services with the stack behind each, a four-step description of how a project goes, short answers to the questions clients ask first and the stack by layer. The email button opens a message in the visitor's language with three questions ready. The first screen is a pixel city at night, drawn in code: lit windows carry notes with real scenarios from the projects' demo data. The page ends with the same city at sunrise.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page, English text inline |
| `style.css` | Ink palette, IBM Plex Sans and Mono, dark and light themes |
| `script.js` | Translations, language picker, scroll reveals, the SlotBridge refusal animation |
| `scene.js` | The pixel city: night behind the hero, sunrise behind the contact block |
| `assets/work/*.webp`, `driftcheck.svg` | Screenshots and output taken from each project's `docs` folder |

## Run locally

```bash
python -m http.server 8000
```

GitHub Pages serves `main` from the repository root. No build step.
