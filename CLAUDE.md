# chris-feest.com

Personal homepage of Chris Feest.
Hugo with the PaperMod theme (git submodule in `themes/PaperMod`).
Deployed to GitHub Pages by `.github/workflows/deploy.yaml` on every push to `main`.
Custom domain set by `static/CNAME`.

## Commands

- `hugo server -D`: local preview at http://localhost:1313, drafts included
- `hugo --gc --minify`: production build into `public/` (ignored by git)
- `hugo new content posts/<slug>.md`: new post from `archetypes/posts.md`
- `git submodule update --remote themes/PaperMod`: update the theme; preview before committing

## Layout

- `hugo.yaml`: site config, homepage profile, menu, social icons
- `content/about.md`, `content/posts/`, `content/projects/`
- `static/`: files served as-is (images in `static/images/`)
- Theme overrides go in `layouts/` or `assets/css/extended/`, never inside `themes/PaperMod`.

## Workflow

- Changes go through PRs to `main`. A push to `main` deploys the live site.
- The workflow builds every PR, so a broken build shows before merge.
- Keep the Hugo version in the workflow equal to the local one.
- Placeholders are marked `TODO`; search for them before calling the site finished.

## Writing style

- Short declarative sentences. No em-dash asides. No filler adjectives.
- One sentence per source line in Markdown.
