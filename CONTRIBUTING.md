**English** · [日本語](CONTRIBUTING.ja.md)

# Contributing to Unitze

Thanks for your interest in contributing! This guide covers the basics that apply across all Unitze repositories. If a project has its own `CONTRIBUTING.md`, that one takes precedence.

Everyone participating is expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Reporting issues

- **Search first.** Someone may have already reported the same thing.
- **Use the templates.** They help us understand and reproduce the problem quickly.
- **Report security issues privately.** Please don't open a public issue — see [SECURITY.md](SECURITY.md).

## Making changes

1. Fork the repository (members can branch directly).
2. Create a branch from `main` with a descriptive name:
   - `feat/tab-groups`
   - `fix/123-crash-on-startup`
   - `docs/update-readme`
3. Make your changes, keeping each commit focused on one thing.
4. Open a pull request and fill in the template.
5. Once it's approved and CI passes, a maintainer will merge it.

## Commit messages

We follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>: <short summary>

<optional body explaining what changed and why>
```

| Type | Use it for |
| --- | --- |
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `style` | Formatting and other changes that don't affect behavior |
| `refactor` | Code changes that neither fix a bug nor add a feature |
| `perf` | Performance improvements |
| `test` | Adding or updating tests |
| `chore` | Build, tooling and dependency updates |

## Pull requests

- Keep each pull request to a single purpose. Smaller PRs get reviewed faster.
- Link related issues (e.g. `Closes #123`).
- Include screenshots or recordings for any visual change.
- At least one approving review is required before merging.

## Questions

Not sure where to start? See [SUPPORT.md](SUPPORT.md).
