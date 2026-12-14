# Personal Website — tai-le.com

## Overview
This is Tai Le's personal academic website, live at `tai-le.com` (custom domain) and hosted via GitHub Pages from the `taishle/taishle.github.io` repository. `taishle.github.io` is kept only as a noindex/canonical fallback pointing to `tai-le.com`. The site is built with plain HTML/CSS/JS — no frameworks, no build step. All pages are self-contained (CSS and JS embedded per-page).

**Owner:** Tai Le (taile@mit.edu)  
**Position:** Biswas Postdoctoral Fellow, MIT Perceptual Engineering Lab / MIT HEALS Collaborative (start: July 2026)  
**GitHub username:** taishle  
**Google Scholar:** https://scholar.google.com/citations?user=3OYFFgcAAAAJ  

---

## File Structure

The repo root holds `CLAUDE.md` and `Plan/`; the site itself lives in `docs/` (the GitHub Pages source folder).

```
docs/
├── CNAME                       # Custom domain (tai-le.com) — do not delete
├── index.html                  # Home page — bio, photo, news, links
├── publications.html           # All publications (journal, conference, book chapters)
├── research.html               # Research projects with descriptions and images
├── professional_activities.html # Reviewer roles, fellowships
├── contact.html                # Email, LinkedIn, GitHub
├── awards.html                 # (not in nav — keep for future use)
├── blogs.html                  # (not in nav — keep for future use)
├── projects.html               # (empty placeholder)
├── Tai_Le_CV.pdf               # CV file linked from home page
├── images/
│   ├── tai-headshot.jpg        # Profile photo (square crop)
│   ├── icon.jpg                # Browser favicon
│   └── *.png / *.jpg           # Research project images
└── blog/
    └── blog1.html              # (empty placeholder)
```

---

## Navigation

All 5 active pages share the same navbar:
```
[☀ / 🌙] | [Home] [Publications] [Research] [Professional Activities] [Contact]
```

When adding/removing nav links, update the navbar HTML in **all 5 pages**: index.html, publications.html, research.html, professional_activities.html, contact.html.

---

## Design System

**Colors (light theme):**
- Background: `#f5f5f5`
- Text: `#252020`
- Links: `#1478dd` → hover `#f09228`
- Section heading border: `#f09228` (orange left border)
- Name: `#062a4b`

**Dark theme** is toggled via JS and stored in `localStorage`. The `body.dark-theme` CSS class activates it. Copy the theme toggle JS block verbatim from any existing page when creating new pages.

**Font:** Lato (Google Fonts), fallback Verdana/Helvetica/sans-serif.

**Layout:** Fixed 1000px width, centered with `margin: 0 auto`.

**Icons:** Font Awesome 6.4.0 (CDN).

---

## How to Add a Publication

Open `publications.html` and add an entry inside the appropriate section (`<div id="journal">`, `<div id="conference">`, or `<div id="book">`).

Use this HTML pattern:
```html
<tr>
  <td width="75%" valign="top">
    <p>
      <papertitle>Title of the Paper</papertitle>
      <br>
      Author One, <strong>Tai Le</strong>, Author Three, ...
      <br>
      <em>Journal or Conference Name</em>, Year
      &nbsp;
      <a href="https://doi.org/...">[DOI]</a>
      <a href="https://arxiv.org/abs/...">[arXiv]</a>
    </p>
  </td>
</tr>
```

Bold **Tai Le** in the author list. Add DOI or arXiv links where available.

---

## How to Add a Research Project

Open `research.html` and add a block inside `<div id="research-projects">` using this pattern:
```html
<table class="project-table">
  <tr>
    <td width="50%" valign="top">
      <h3>Project Title</h3>
      <p>Description of the project, motivation, methods, and outcomes.</p>
      <p><strong>Technologies:</strong> list of tools/methods</p>
      <p><strong>Impact:</strong> grants, publications, or deployments</p>
    </td>
    <td width="50%" valign="top">
      <img src="images/project-image.png" class="project-image" alt="Project description">
    </td>
  </tr>
</table>
<hr class="styled">
```

Store project images in `images/` using lowercase-hyphenated filenames.

---

## How to Update the News Section

Open `index.html` and find `<div id="news">`. Add new items at the top (most recent first):
```html
<p>🎉 [Month Year] Brief description of news item. <a href="...">Link text</a></p>
```

Common badge emojis: 🎉 announcement, 📄 paper, 💰 grant/funding, 🏆 award, 📰 press coverage.

---

## How to Update the Profile Photo

1. Add a square-cropped JPG to `docs/images/` (recommended: 400×400px, < 200KB)
2. In `index.html`, update the `<img src="images/...">` in the profile section

---

## Deployment

The site deploys automatically via GitHub Pages ("deploy from a branch", no Actions workflow or build step):

- **Repository:** `taishle/taishle.github.io`
- **Source:** branch `main`, folder `/docs`
- **Custom domain:** `tai-le.com` (set by `docs/CNAME`; HTTPS enforced)

Pushing to `main` triggers a rebuild, which takes 1–2 minutes. Commits use `taile@mit.edu` (set in this repo's local git config; the global email differs).

```bash
git add docs/
git commit -m "Update website content"
git push origin main
```

### Standard update workflow (local `master` → GitHub `main`)

Tai works on the local `master` branch only (there is no local `main`, and Tai prefers it that way). Pages deploys from `origin/main`, so pushing to `origin/master` does NOT update the site. For any website update:

1. Edit files in `docs/`.
2. `git add docs/` and `git commit -m "<describe the change>"` on `master`.
3. `git push origin master:main` (never plain `git push` or `git push origin master`).
4. Wait 1–2 minutes; the change appears at https://tai-le.com. Hard-refresh (Ctrl+Shift+R) if the old version shows.

If the push is rejected, `main` has commits not in local `master`: run `git fetch origin && git merge origin/main`, then push again. Only files under `docs/` affect the site; `CLAUDE.md` and `Plan/` are repo-root files and are not served. Commit and push only when Tai asks.

To replace the CV, overwrite `docs/Tai_Le_CV.pdf` (exact filename, case-sensitive) and push; no HTML change is needed. Hard-refresh (Ctrl+Shift+R) to bypass browser PDF caching.

The live site is at: **https://tai-le.com**

---

## Implementation Plan (reference)

Plan file: `C:\Users\lengo\.claude\plans\i-m-creating-a-personal-radiant-robin.md`

Pages implemented: Home, Publications, Research, Professional Activities, Contact  
Awards and Blogs: files kept but removed from navigation  
Publications source: Google Scholar (https://scholar.google.com/citations?user=3OYFFgcAAAAJ)  
Research projects source: https://sites.uci.edu/taile/projects/ and `Tai Le - past experience.pdf`  
MIT position info: https://mit-pel.com/news/  
