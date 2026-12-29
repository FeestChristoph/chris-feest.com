# chris-feest.com

Personal homepage of Chris Feest.
Hugo with the PaperMod theme (git submodule in `themes/PaperMod`).
Deployed to GitHub Pages by `.github/workflows/deploy.yaml` on every push to `main`.
Custom domain set by `static/CNAME`.

## Commands

- Hugo is installed at `~/.local/bin/hugo` (extended, version 0.171.1). Use that path if `hugo` is not found.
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
- `main` is protected by the "Protect main" ruleset: changes only through PRs, the `build` check must pass, no force pushes.
- Keep the Hugo version in both workflows (`deploy.yaml`, `links.yaml`) equal to the local one.
- `links.yaml` checks outside links weekly and after merges. Fix or replace a broken link in a PR.
- Placeholders are marked `TODO`; search for them before calling the site finished.

### Release routine

Every change, however small, goes this way:

1. Branch from an up-to-date `main` (`git switch main && git pull && git switch -c <branch>`).
2. Make the change and run `hugo --gc --minify` locally (`-D` to include drafts). It must build without errors.
3. Push and open a PR with `gh pr create`.
4. Wait for the `build` check: `gh pr checks <number> --watch`.
5. Merge only when Chris says so: `gh pr merge <number> --merge --delete-branch`.
6. Watch the deploy: `gh run list --workflow deploy.yaml --limit 1`, then `gh run watch <id> --exit-status`.
7. Check the live page with `curl -s --compressed https://chris-feest.com/<path>/` and confirm the change is there.

### When the live site looks broken

- In December 2026 GitHub Pages once served correct files as empty copies, so the site showed without styling.
  The deployed files were fine.
- To check: compare `curl -s -H 'Accept-Encoding: identity' -o /dev/null -w '%{size_download}' <url>` with the same command using `gzip`. A size of 0 for either means an empty copy.
- To fix: with Chris's OK, re-run the deploy for the same commit (`gh workflow run deploy.yaml --ref main`, or Actions, Deploy site, Run workflow). Browsers may keep an empty stylesheet for up to 10 minutes.

### Outside links

- `research-and-innovation.ec.europa.eu` refuses scripted requests with 403. The link check accepts 403, so such links are fine; open them in a browser to confirm.

### People and privacy

- Name a person in a post only if Chris has added the name or approved it.
- Feedback from colleagues is used without their name unless they agree.
- Keep internal details out of posts (unreleased strategies, colleagues' habits, internal tool names).
- Never put Chris's email address or other personal data in requests to outside services.

## Writing style

### Everywhere

- No em-dash asides. Use a period, colon, comma, or parentheses.
- No "not just X but Y" constructions.
- No inflated adjectives or transitions ("crucial", "seamlessly", "robust" as filler).
- No exclamation marks.
- British spelling (organisation, centre, favour, behaviour, sceptical), the same throughout a page.
- One sentence per source line in Markdown, blank line between paragraphs.
- Spell-check before every PR.

### Pages (About, Projects)

- Short declarative sentences. Every word carries information.
- About is in the third person. Project pages are in the first person.

### Posts

The voice comes from Chris's own posts on diagonalising.com (2023 to 2026).
The agent drafts in this voice; Chris edits and decides what goes out.

- **Length:** 200 to 1,200 words, usually 600 to 800.
- **Opening:** a concrete hook in the first paragraph. Something Chris read (linked), a question he was asked, or the question the post answers. No generic scene-setting ("We live in an era of...").
- **Reframe early:** name the assumption hidden in the obvious question, then argue against it.
- **Person:** "I" for opinion and experience, "we" for shared analysis, "you" when giving advice.
- **Rhythm:** mix long sentences with very short ones. A one-line paragraph can carry a verdict, at most two per post.
- **Tone:** conversational and lightly wry. Sceptical of hype, optimistic at the end. Self-deprecating asides go in parentheses.
- **Evidence:** every big claim gets a source. Link the outlet, study or report inline. Numbers carry a named source ("according to the EIB").
- **Analogies:** historical comparisons are welcome when they explain something (the steam engine, earlier tech hype cycles).
- **Structure:** headings only above about 700 words. Make them short and sentence case, or a question. Lists only in long posts, with bullets written as "Label: sentence."
- **Closing:** one short line: a verdict, a callback to the opening, or one question to the reader. No summary paragraph.
- **Titles:** short. Use a pun or coinage when the post names a new idea ("AInobled", "The AIndustrial Foundry"), otherwise keep it plain.
- **Ration:** "genuinely", "real" and "deep" at most once per post each.
- **Avoid:** stock lines ("This post takes you on a journey"), claims with no source, and typos.
- **Never invent:** anecdotes, quotes, numbers or sources. Where a post needs Chris's own experience, leave a `TODO` for him.

### Post workflow

- `hugo new content posts/<slug>.md` creates a draft (`draft: true`).
- A post stays a draft until Chris approves it. Removing `draft: true` in a merged PR publishes it.
- Give each post a `summary` (one sentence) and 1 to 3 `tags`.
