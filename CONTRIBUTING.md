# Contributing

Thanks for working on this project. These are the defaults for every repository in this organization; a repo's own `CONTRIBUTING.md` overrides them.

## Workflow

1. Branch from `main` (or `dev` where the repo uses one): `feat/<name>`, `fix/<name>`, `chore/<name>`.
2. Commit using [Conventional Commits](https://www.conventionalcommits.org/): `feat: …`, `fix(api): …`.
3. Open a pull request and fill in the template. Keep PRs small and focused.
4. Get at least one human review for anything that ships to production. AI reviewers help but don't replace it.
5. **Squash and merge.** The branch is deleted automatically.

Never force-push to or delete `main`; it's blocked where GitHub allows.

## Secrets

- Never commit `.env` files, API keys, tokens or customer data.
- Commit a `.env.example` with placeholder values instead.
- If you accidentally commit a secret, tell a maintainer immediately. The key must be **rotated**, not just deleted from the code. See [SECURITY.md](SECURITY.md).

## Team members

Sudo Sapient team members: the full SOPs (access, repos, deployments, billing) are in the internal engineering handbook (`Sudo-Sapient/engineering-handbook`).
