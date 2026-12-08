# Mydhili Bayyapunedi: portfolio

A personal site hosted free on GitHub Pages. No build tools needed: GitHub builds it every time you commit.

## Everyday edits

| To change… | Edit this file |
|---|---|
| Name, tagline, email, LinkedIn, resume link | `_config.yml` |
| Case study list (Home + Work) | `_data/work.yml` (copy a block) |
| A case study page | `work/<name>.md`: copy `work/chegg-ai-homework-help.md` and edit |
| Add or edit a project | `_data/building.yml` (copy a block) |
| Add a talk, panel or paper | `_data/talks.yml` (copy a block) |
| Your story | `about.md` (plain Markdown) |
| Home page intro | `index.html` (top section) |
| Colours and fonts | `assets/css/style.css` (the tokens at the top) |

You can edit any of these directly on github.com (pencil icon → Commit). The site updates in about a minute.

## Publish (one time)

1. Create a **public** repo named `<your-username>.github.io`.
2. Upload these files (or push them with git).
3. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / root.
4. Visit `https://<your-username>.github.io`.

## Adding a case study

1. Copy `work/chegg-ai-homework-help.md` to a new file in `work/`, and change its `permalink`.
2. Edit the top section (title, numbers, role) and the four sections: Context, What was needed, Work I did, What changed.
3. In `_data/work.yml`, set that entry's `url` to the new permalink.

## Preview locally (optional)

```
gem install jekyll
jekyll serve
```
Then open http://localhost:4000.
