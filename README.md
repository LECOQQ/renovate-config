# renovate-config

🧹 Shared [Renovate](https://docs.renovatebot.com/) preset for my projects.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>LECOQQ/renovate-config"]
}
```

What it does:

- `chore(deps): …` commits, no body;
- runs on Mondays between 1:00 and 4:00, Paris time, on releases at least three days old; security fixes do not wait for Monday;
- one pull request per ecosystem for non-major updates, one per major update;
- Node.js and pnpm move as one exact version across `.nvmrc`, `engines`, CI and Dockerfiles;
- patches, digests, pins, lock files and minors outside 0.x merge themselves once every check passes, with the repository's default merge style (rebase on GitHub); majors, 0.x minors and the runtimes (Node.js, Python, pnpm) wait for review;
- a new version of the [Copier](https://copier.readthedocs.io/) template a project comes from opens its own pull request the following night, and always waits for review;
- known vulnerabilities get their own pull requests.

Repositories on GitHub add `github>LECOQQ/renovate-config:github`, which lifts the Monday schedule.

This repository is a read-only copy: changes are made upstream and pull requests are not merged here.
