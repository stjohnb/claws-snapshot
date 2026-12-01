# claws-snapshot

Excerpts accompanying the post
[My Own Personal Claws](https://www.bstjohn.net/blog/claws/), published
2026-03-19.

The files are a few excerpts from the Claws repository as it was when the post
was written. This repository is archived and not maintained, and it is not the
live repository: development continues in private.

These files do not build on their own. Most of the source tree, the tests and
the build configuration are omitted, so imports between files and links in
`docs/OVERVIEW.md` to documents that are not included will not resolve.

## What is here

- `docs/OVERVIEW.md` — the architecture overview
- `src/scheduler.ts` — the job scheduler
- `src/plan-parser.ts` — parses multi-PR implementation plans
- `src/jobs/issue-refiner.ts`, `src/jobs/issue-worker.ts`,
  `src/jobs/review-addresser.ts`, `src/jobs/ci-fixer.ts`,
  `src/jobs/doc-maintainer.ts`, `src/jobs/repo-standards.ts` — the core jobs

Some lines were trimmed: references to private projects and repositories, and
configuration defaults containing personal accounts, which now read
`*(empty)*`.
