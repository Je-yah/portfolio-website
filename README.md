# portfolio-website

EunHye Jeong's personal portfolio — a static site deployed via OpenAI Hosting.

## Structure

```
dist/
├── index.html        # main page (EN/KO bilingual)
├── styles.css
├── script.js         # interactions, reveal animations, tilt
├── language.js       # EN ↔ KO language switch
├── webgl-field.js    # WebGL particle field background
└── assets/
    ├── eunhye-jeong.jpg
    └── ai-systems-editorial-collage.png
.openai/
└── hosting.json      # OpenAI static hosting config (serves dist/)
```

## Local preview

No build step. Open `dist/index.html` directly in a browser, or serve it locally:

```bash
npx serve dist
# or
python -m http.server 8080 --directory dist
```

## Deployment

Deployed as a static site via [OpenAI Hosting](https://platform.openai.com/docs/static-hosting).  
Config in `.openai/hosting.json` points the root to `dist/`.

To deploy, push changes to `main` — or use the OpenAI CLI:

```bash
openai deploy
```

## Sections

| # | Section | Content |
|---|---------|---------|
| 01 | Systems | Selected projects with design decisions |
| 02 | Research | Research experience |
| 03 | Credibility | Awards, affiliations |
| 04 | Philosophy | AI-native development approach |
| 05 | Leadership | How I lead teams |
| 06 | Trajectory | Timeline |
| 07 | Lessons | AI & coding lessons |
| 08 | Contact | Links and contact |

## Contact

[GitHub](https://github.com/Je-yah) · [LinkedIn](https://linkedin.com/in/je-yah) · [Notes](https://mgs10204.tistory.com) · mgs10204@gmail.com
