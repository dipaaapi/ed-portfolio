---
name: push-it
description: Commit and push the portfolio straight to main, then confirm the Vercel deployment is live and healthy. Use when the user says "push it", "push it now", or asks to ship/deploy the site.
---

# Push it

"Push it" is standing authorization to commit and push directly to `main` (no branch, no PR) and make sure Vercel deploys cleanly.

## Steps

1. `git status` — stage only the work for this change. Never stage `.agents/`, `.codex/`, `.env*` or other unrelated untracked files.
2. Gate before pushing: `npm run typecheck` and `npm run build` must pass. Fix failures first; don't push a broken build. Filenames are case-sensitive on Vercel (Linux).
3. Rebuild Docker so local matches what ships: `docker compose up -d --build` (see `run-portfolio`).
4. Commit with a conventional message (`feat:`, `fix:`, `chore:` …) plus the attribution trailer, then `git push origin main`. If the push is rejected, `git pull --rebase origin main`, re-run the build, and push again — never force-push.
5. Verify Vercel: wait ~1–2 minutes, then check the production site https://ed-portfolio.vercel.app/ —
   - every route returns 200 (reuse the route loop in `run-portfolio` against the Vercel URL);
   - the changed content is actually there (grep the page for a new string).
   If `vercel` CLI or `gh` is authenticated, also check the deployment status (`vercel ls`, or `gh api repos/dipaaapi/ed-portfolio/commits/main/status`). If the deploy failed, read the build logs, fix, and push again.
6. Report the commit hash, what changed, and the Vercel check results — say plainly if anything couldn't be verified.
