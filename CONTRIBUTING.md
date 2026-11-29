# Contributing to Anviksara

Thanks for helping. Anviksara repositories are private and proprietary; contributions are
made by members of the Anviksara organization under their agreement with Anviksara.

Members: the full workflow is in the internal **handbook** (`01-engineering/git-workflow.md`).
The short version:

1. Start from an issue.
2. Branch `<type>/<issue-number>-<short-description>`, e.g. `feat/42-button-variants`.
3. Open a PR titled with [Conventional Commits](https://www.conventionalcommits.org),
   e.g. `feat(ui): add Button variants`, and include `Closes #42`.
4. Wait for green checks and an approving review. The reviewer squash-merges.

Never commit secrets. If you do by accident, rotate the secret immediately and tell a maintainer.
