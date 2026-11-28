# Supriya M — Software Engineering & AI/ML Portfolio

A responsive, recruiter-focused portfolio built with plain HTML, CSS and JavaScript. The visual direction is intentionally clean and light, with blue accents, large typography, accessible navigation and real product screenshots. Portfolio content and the bundled résumé are aligned to the latest Software Engineer / Python / REST API résumé.

## Run locally

You can open `index.html` directly, or serve the folder locally:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to Netlify

1. Extract this folder.
2. Drag the `portfolio-main` folder into Netlify Drop, or connect the GitHub repository.
3. Set the publish directory to the project root (the folder containing `index.html`).
4. No build command is required.

The site is static. The résumé is served from `Supriya_M_Resume.pdf`.

## Main files

- `index.html` — page content, project links and metadata.
- `style.css` — responsive visual design and layout.
- `main.js` — mobile navigation, scroll reveals, screenshot lightbox and small hero text rotation.
- `assets/supriya.webp` — optimized profile portrait.
- `assets/projects/` — optimized WebP screenshots from Nyvra, Voxmate and Affinity+.
- `Supriya_M_Resume.pdf` — résumé PDF.

## Editing project content

Search in `index.html` for the project IDs `nyvra`, `voxmate`, `upwork-copilot` and `affinity`. Update descriptions, stack tags, screenshots and external links there. Keep quantitative claims aligned with the underlying project evaluation and résumé.

## Privacy and security

- GPS coordinates and visible account identifiers have been blurred in selected screenshots before inclusion.
- Do not add API keys, `.env` files, access tokens, private user data or credentials to this public portfolio.
- The Upwork API Copilot is described as a documentation-Q&A MVP; it is not presented as a live Upwork API execution client.
- The Nyvra safety score and model output are project outputs, not guarantees of personal safety. Avoid presenting the application as a replacement for emergency services.

## Notes

The original cinematic frame assets are retained in `frames/` as a backup, but the redesigned site no longer loads them. They can be removed if you want a smaller deployment bundle.
