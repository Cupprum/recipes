# AGENTS.md

## What this is
- Static GitHub Pages site: `index.html` holds all markup/CSS/JS (CDN `marked` + DOMPurify). No build, bundler, lint, typecheck, or formatter — edit the file and deploy.
- Recipes/photos come from `main` at runtime: the list via the GitHub Contents API, each recipe via its raw `download_url`. Content merges need no redeploy.
- `deploy.yml` deploys on push to `main` changing `index.html`, `deploy.yml`, or `tests/**`, and on manual dispatch. It uploads the whole repo.

## Verification
- CI runs `node tests/test.js` from the repo root after deploy; local setup is `cd tests && npm install && npx playwright install chromium` (CI instead does a root `npm install playwright`).
- It is E2E against the live site (`https://cupprum.github.io/recipes/#mafe.md`), so it needs network and deployed `main` and cannot validate local files.
- It asserts `#content` contains "Vegan Mafé", there are ≥2 `.recipe-link`s, and exactly one `#content img` ends in `/photos/mafe.jpeg`. Renaming/deleting `recipes/mafe.md` or `photos/mafe.jpeg`, or changing that title, breaks CI.

## Content contracts
- `recipes/<name>.md`: exactly `# Title`, `## Ingredients` (bullets), `## Steps` (numbered). `recipe-formatting-prompt.txt` is the source of truth for units/translation — update it when conventions change.
- The filename is user-visible: sidebar label is filename minus `.md`, dashes as spaces (capitalized by CSS), and the URL hash is `#<name>.md`. Renaming changes links.
- Photo: `photos/<name>.jpeg` only. `index.html` rewrites `/recipes/<name>.md` to `/photos/<name>.jpeg` and HEAD-probes just that path; `.jpg`/`.png` never display.

## Automation
- `recipe-from-issue.yml` runs when `Cupprum` opens or reopens an issue. The title's first word (lowercased, kebab-case) is the recipe name, so `pizza #2` works. No labels are used; reopening is the retry path.
- If the body has text, DeepSeek (`deepseek-chat`, `recipe-formatting-prompt.txt`) turns it into `recipes/<name>.md`. Needs the `DEEPSEEK_API_KEY` secret.
- If the body has a `https://github.com/user-attachments/assets/...` link, it is saved as `photos/<name>.jpeg`. An image-only issue requires `recipes/<name>.md` to already exist.
- One PR per issue (branch `recipe/<name>-<issue>`).

## Testing the issue workflow
- `issues` events only run workflows on `main`, so merge the change to `main` before testing.
- Create a real issue with `gh issue create` (author must be `Cupprum`) and watch the run:
  `gh run list --workflow recipe-from-issue.yml` then `gh run watch <id> --exit-status`.
- Cover all four cases: text+image, text-only, image-only (recipe already in `main`), and empty body. For image-only, copy a real `https://github.com/user-attachments/assets/...` URL from a previous photo issue and use a recipe with no photo yet.
- Inspect the PR (`gh pr view --json headRefName,files`): expect branch `recipe/<name>-<issue>`, the right files, and `Closes #<issue>`. Empty body and image-only-with-missing-recipe must fail the run and create no PR.
- Clean up every test with `gh pr close <n> --delete-branch` and `gh issue close <n>`; leave zero open issues and PRs.
- Validate the YAML with `npx -y js-yaml` and the shell logic under `bash --noprofile --norc -eo pipefail` before pushing. Keep scratch scripts in `/tmp/opencode`.

## Gotchas
- `.gitignore` ignores `package.json`/`package-lock.json` at every depth; dependencies are installed ad hoc. Use `git add -f` only if a manifest must be committed.
- Content is Markdown rendered by `marked` and sanitized by DOMPurify — no raw HTML.
- The recipe list uses unauthenticated GitHub API calls, so rate limits can break the site with no code change.
- Don't use `printf` in shell scripts; prefer `echo` (e.g. `{ echo "name=$name"; ... } >> "$GITHUB_OUTPUT"`).
- Use UPPERCASE names for bash variables in `run:` steps (e.g. `BRANCH`, `NAME`, `IMAGE`).
