# Lab 3 — Responsive Developer Portfolio

A responsive student developer portfolio built with semantic HTML, modern CSS, Flexbox, and CSS Grid. It includes an animated hero title, profile illustration, About, Skills, Projects, and Contact sections, plus a mobile navigation menu and small form interaction.

## Files

- `index.html` — page content and semantic structure
- `style.css` — theme, layout, animations, and responsive breakpoints
- `script.js` — mobile navigation and demo contact-form interaction

## View the project

Open `index.html` in a browser. For consistent local preview, you can also run a simple local server from this folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Responsive behavior

Resize the browser or use its device toolbar to check these widths:

- **1200 px and above:** full desktop navigation and two-column hero
- **900 px:** compact tablet layout and tighter cards
- **640 px and below:** menu button, stacked hero, one-column skill and project cards, and full-width contact form

The layout uses flexible widths and `clamp()` sizing alongside CSS Grid and Flexbox. Reduced-motion preferences are respected.

## Personalize before submission

Search `index.html` for `Dev Mittal`, `GURUGRAM`, and `devmittal1031@gmail.com` if you want to change the personal details. Replace the sample project concepts and descriptions with your real projects and repository/demo links. The form currently displays an in-browser demo confirmation only; connect a form service if you want to receive submissions.

## GitHub submission

Create a GitHub repository, place these files in it, and push the updated HTML and CSS files (including `script.js` and this README). Share the repository URL with your faculty.

```bash
git init
git add index.html style.css script.js README.md
git commit -m "Complete responsive Lab 3 portfolio"
git branch -M main
git remote add origin <your-repository-url>
git push -u origin main
```

