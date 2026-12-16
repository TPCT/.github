# Security policy

This policy covers every repository owned by this account that doesn't ship its own `SECURITY.md`.

## Reporting a vulnerability

Please don't open a public issue, PR or discussion for a security problem.

- **Public repositories:** go to the repo's **Security** tab and click **Report a vulnerability**. That opens a private advisory only the maintainers can see.
- **Private repositories:** tell the repository owner directly through your usual company channel, with the repo name, what you found, how to reproduce it, and what it exposes.

We'll confirm we got it within 3 working days and keep you posted until it's fixed. Please give us a reasonable time to ship a fix before talking about it publicly.

## Supported branches

Only the live branches get security fixes: `development` (where all work lands first), and the deploy branches (`staging`, `production`, or `main` where a project still uses it). Old feature branches don't.

## How we keep things secure

- Dependabot alerts and Dependabot security updates are on. An open Dependabot alert is treated as a bug: it gets an issue, a fix PR into `development`, and it's closed once that's deployed. The goal is zero open alerts.
- On public repos, secret scanning with push protection is on, so a pushed key or token gets blocked or flagged.
- No secrets, passwords, API keys or `.env` files in the repo. They live on the servers and in the team's secret store. A leaked secret gets rotated first, then removed from the code.
- Every change goes through a pull request into `development` with a code review and its affected tests passing before merge.
