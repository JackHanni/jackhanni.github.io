# jackhanni.github.io

Personal research website. Plain HTML and one stylesheet (`assets/style.css`), so there is no
build step. GitHub Pages serves the `main` branch at https://jackhanni.github.io.

## Edit

- Pages: `index.html` (About), `projects.html`, `publications.html`, `videos.html`; notes go in `posts/`.
- Each page has commented-out templates for new entries (project card, paper, video embed).
- Files: put the resume at `assets/files/resume.pdf` (web copy: address and phone removed), images in `assets/img/`.
- Placeholders to replace: `YOUR-CHANNEL` (add a YouTube link to index.html and videos.html when the channel exists), optional `portrait.jpg`.

## Preview locally

    python3 -m http.server 8000      # then open http://localhost:8000

## Publish

    git add -A && git commit -m "Update site" && git push

## Public-content rule

Only published or public material goes here: no unpublished results and no private group data.
