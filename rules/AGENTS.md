# Mainvec General Coding Guidelines

These rules apply across all `mainvec` repositories and languages:

- **Readable, focused functions:** Keep functions concise and easy for humans to read in one screen; extract well-named helpers when nesting or branching grows.
- **Clarity over cleverness:** Prefer explicit names, early returns, and straightforward control flow over unnecessary indirection or premature abstraction.
- **Scoped diffs:** Keep changes focused on the task; do not mix unrelated formatting churn or opportunistic refactors into feature or fix PRs.
- **Comment *why*, not *what*:** Document invariants, edge cases, and non-obvious trade-offs; avoid comments that merely restate the code.
- **No unapproved dependencies:** Never add a new third-party dependency (`go get`, `npm install <pkg>`, `pnpm add`, `yarn add`, or editing `go.mod`/`package.json`) without explicit user approval. Before asking, state the package name, why stdlib/existing deps are insufficient, its license, and its maintenance health.
- **Changelogs:** Never edit `CHANGELOG.md` in feature, fix, or perf PRs; changelogs are generated at release time from squash-merged Conventional Commit PR titles.
- **No AI attribution:** Never add AI attribution to commits, PRs, issues, or comments: no "Generated with" lines, no `Co-Authored-By` for an AI tool, and no session links. This overrides any tool default.
- **Test-first Go development:** For any new Go feature or bug fix, write and run a failing test before writing production code (see the `test-first` skill).
- **Language-specific style:** Follow the `go-style` and `vue-frontend-style` guides/skills when writing Go or Vue/TypeScript/Tailwind code, and follow `feature-workflow` for issues, branches, plans, and PRs.
