# Contributing Guidelines

> [!NOTE]
> Last Updated: <!-- AUTO:last_updated -->2027-01-01<!-- /AUTO:last_updated -->

Thank you for considering a contribution to `ellaisys/aws-cognito`. Contributions to code, documentation, tests, issue triage, and user guidance are welcome.

By participating, you agree to follow the project's [Code of Conduct](CODE_OF_CONDUCT.md).

## Before you start

- Search existing issues and pull requests to avoid duplicating work.
- For a significant change, open an issue or discussion first so the intended behaviour can be considered before implementation.
- For a suspected security vulnerability, follow [SECURITY.md](SECURITY.md). Do not disclose vulnerability details in a public issue.
- Keep changes focused and explain the problem they solve.

## Reporting bugs and requesting features

Use the repository's issue templates when opening a bug report or feature request. For bug reports, include the package, PHP, and Laravel versions and a minimal reproduction where possible.

Do not include credentials, client secrets, access or refresh tokens, ID tokens, verification codes, personal data, or other sensitive information in issues, logs, screenshots, or example configuration.

## Submitting a pull request

1. Fork the repository and create a branch for your change.
2. Make focused changes consistent with the existing project structure and conventions.
3. Add or update automated tests when behaviour changes or a bug is fixed.
4. Run the relevant test suite and quality checks available for the change.
5. Update documentation and examples when public behaviour, configuration, or supported workflows change.
6. Submit a pull request against the repository's intended target branch.
7. Complete the pull-request template, describing the motivation, implementation, verification, and any compatibility or security implications.
8. Respond constructively to review feedback and update the pull request as needed.

A pull request should be reviewable on its own. Avoid combining unrelated refactors, formatting changes, and feature work unless there is a clear reason.

## Code and test expectations

- Follow the conventions already used in the affected part of the codebase.
- Prefer the smallest maintainable change that addresses the stated problem.
- Preserve existing public behaviour unless a change is intentional and documented.
- Add tests for new behaviour and regression tests for bug fixes where practical.
- Do not commit generated secrets, local environment files, credentials, tokens, or machine-specific configuration.
- When changing authentication behaviour, consider session and token handling, challenge flows, identity mapping, failure cases, and authorization boundaries.
- When changing user-facing authentication interfaces, consider keyboard operation, labels, focus, error feedback, and the project's [accessibility guidance](ACCESSIBILITY.md).

## Commit messages

Use the Conventional Commits style:

```text
type(scope): subject
```

Common types include `feat`, `fix`, `docs`, `style`, `refactor`, `test`, and `chore`. The scope is optional. Keep the subject concise and describe the change rather than the implementation history.

## Code of Conduct

Please treat other contributors respectfully and follow the [Code of Conduct](CODE_OF_CONDUCT.md). Report conduct concerns using the contact information in that document.
