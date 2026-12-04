<!--
Title this PR with Conventional Commits, e.g. `feat(setup-rust): add a cache-key input`.
Keep the PR focused — one logical change per PR.
-->

## Summary

<!-- What does this PR change and why? Link the motivation, not just the diff. -->

## Changes

<!-- Bullet the notable changes. Call out anything reviewers should look at first. -->

-

## Related

<!-- Linear issue, ADR, or GitHub issue. e.g. Closes #123, REW-456 (remove if blank) -->

## Checklist

- [ ] PR title follows [Conventional Commits](https://www.conventionalcommits.org/)
- [ ] `pixi run sanity` passes locally (actionlint + schema)
- [ ] Each changed action's `README.md` matches its inputs and outputs, and the root `README.md` lists any new action or workflow
- [ ] Tested from this branch's ref in one consuming repository (link the run)
- [ ] `v1` is **not** moved in this change

## Breaking changes

<!-- Leave blank if none. A removed or renamed input or output, a changed default, or a new required secret breaks every repository on `@v1` at once and needs a new major tag. -->
