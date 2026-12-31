<p align="center">
  <img src="assets/room404-logo.png" alt="ROOM_404 logo" width="160" />
</p>

# ROOM_404 Platform

ROOM_404 is building its own platform website: a project gallery with feature credits for every developer, plus a services page where clients give work to the platform.

Clients do not hire an individual developer directly. Work is given to the platform.

## Start here

1. Read [CONTRIBUTING.md](CONTRIBUTING.md). It explains the claim system.
2. Read the [SRS](docs/SRS.md).
3. Pick an open issue labelled `status: available`.
4. Comment `/claim` on that issue and wait for the bot to assign it to you.
5. Fork this repo, branch, build, and open a pull request with `Closes #<issue-number>`.

## Rules in short

- One active claimed issue per contributor.
- Open a PR within 48 hours of claiming, or the bot releases the issue.
- `good first issue` is only for contributors with no merged PR here.
- `level: medium` needs 1 merged PR. `level: hard` needs 2 merged PRs.
- No merge without review.
- Admin and Mentor roles are assigned manually only.

## Roles

| Role | Work |
|---|---|
| Admin / Maintainer | Final decisions and merge approval |
| Frontend Developer | Landing page, gallery, project details, developer popup |
| Backend Developer | APIs for projects, developers, feature credits, contact requests |
| Fullstack Developer | Admin forms and end to end features |
| SQA / Reviewer | Test cases, bug reports, PR review support |
| Contributor | Claims one issue and submits a PR for review |

Project start: 1 January 2027.

## Brand

Logo and colors are fixed. Read [docs/BRAND.md](docs/BRAND.md) before building any UI.

- Logo: `assets/room404-logo.png`
- Color scheme image: `assets/brand-color-scheme.png`
- Rule: black more, red less. Red only for action and focus.
- Dark and light mode both required, using the CSS variables in the brand guide.
- In light mode, put the logo inside a black circle. Do not put it directly on white.
