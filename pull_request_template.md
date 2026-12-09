<!--
PR title = the commit message on main. Use Conventional Commits:
  feat(ui): add Button variants   |   fix(web): stop navbar overflow
Not ready? Start the title with WIP. The pr-hygiene check stays red until you rename it.
-->

Closes #

## What and why

<!-- What changed and why. Link designs or ADRs if relevant. -->

## How to test

<!-- Steps for the reviewer, or the preview URL. -->

## Screenshots

<!-- UI changes: before / after, light + dark theme. Delete if not applicable. -->

## Checklist

- [ ] Branch is `<type>/<issue>-<desc>` and the title follows Conventional Commits
- [ ] Tests added or updated for new behaviour
- [ ] Uses design tokens; no hard-coded colors or spacing (UI changes)
- [ ] No secrets, `.env` files or credentials
- [ ] Public repo: no internal details (product plans, internal URLs, customer names)
- [ ] Docs / handbook updated if behaviour or process changed

<!-- Reviewer: merge only when ci + pr-hygiene are green. The reviewer squash-merges, not the author. -->
