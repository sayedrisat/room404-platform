# Contributing to ROOM_404 Platform

We work like a real project team: issue, claim, branch, pull request, review, merge.

## The claim system

1. Find an open issue with the `status: available` label. Only those issues can be claimed.
2. Read the acceptance criteria before claiming.
3. Comment `/claim` on the issue.
4. Wait for the bot to confirm and assign the issue to you. Do not start coding before that.
5. You may hold **one active issue at a time**.
6. Open a pull request within **48 hours** of claiming. At 36 hours the bot reminds you. After 48 hours with no PR, the bot releases the claim and the issue becomes available again.
7. Comment `/unclaim` to release your own issue. A maintainer can release any claim.
8. `/assign @login` is for maintainers only.
9. When your linked PR is in review, the claim timer pauses. If changes are requested, respond within 48 hours.
10. If you release an issue, there is a reclaim cooldown before you can claim the same issue again.

## Levels

- `good first issue`: only for contributors with **no merged PR** in this repo.
- `level: medium`: needs **1 merged PR**.
- `level: hard`: needs **2 merged PRs**.

The bot checks the issue is open, unclaimed and `status: available`, checks your active claims and cooldown, and counts merged PRs when the level requires it.

## Workflow

1. Fork this repository and clone your fork.
2. Add this repository as `upstream`.
3. Create a branch like `issue-12-landing-hero`.
4. Change only what your issue asks for.
5. Test your change. Write how you tested it in the PR.
6. Push to your fork and open a PR with `Closes #<issue-number>` in the description.
7. Reply to review comments and push fixes to the same branch.
8. A maintainer merges after review passes. No review, no merge.

## Project rules

- One issue per PR. Keep PRs small and inside the issue scope.
- Do not add a dependency unless the issue allows it.
- Never commit `.env`, keys, tokens, `node_modules/`, `dist/` or `build/`.
- You may use AI, but you must understand and explain every line you submit.
- Be respectful. Address people politely.
- Admin and Mentor roles are manual only, never self selectable.

## Reviewing

Reviewers check: linked claimed issue, scope, tests, clear errors, no secrets, and the PR test notes. SQA tests features and reports bugs with steps to reproduce.

## Help

Ask in the ROOM_404 Discord or on your issue. Include what you tried and the exact error. Never share keys or secrets.
