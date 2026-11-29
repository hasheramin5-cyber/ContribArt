# Contributing to ContribArt

Thank you for your interest in improving **ContribArt**. Contributions of all sizes are welcome, including bug reports, documentation improvements, usability suggestions, and code changes.

This guide explains how to propose changes and help keep the project reliable and easy to use.

## Before You Start

- Read the project [README](README.md) to understand its purpose, supported inputs, and GitHub Actions workflow.
- Check the existing [issues](https://github.com/hasheramin5-cyber/ContribArt/issues) and [pull requests](https://github.com/hasheramin5-cyber/ContribArt/pulls) before opening a new discussion.
- For a significant change, open an issue first so the scope and intended behavior can be discussed before implementation.
- Keep contributions focused. A small, well-explained change is easier to review and maintain.

## Ways to Contribute

You can contribute by:

- Reporting reproducible bugs.
- Suggesting improvements to generated SVG artwork.
- Improving documentation and usage examples.
- Proposing accessibility, compatibility, or workflow improvements.
- Submitting code changes with a clear explanation and appropriate validation.

## Reporting a Bug

When opening an issue, include as much of the following information as possible:

1. A concise description of the problem.
2. Steps to reproduce it.
3. The expected behavior and the actual behavior.
4. Relevant GitHub Actions log output, with secrets and personal information removed.
5. The input values used, such as `text`, `user_name`, `svg_file_name`, and `colors`.
6. Your relevant environment details, if they affect the result.

For color-related issues, include the exact five-color palette supplied to the `colors` input.

## Suggesting a Feature

Feature requests should explain:

- The problem or use case the change addresses.
- The proposed behavior.
- Whether the change affects existing action inputs or generated SVG output.
- Any compatibility considerations.

For changes to text rendering, explain how the proposal should behave for text longer than the currently documented eight-character limit.

## Development and Repository Structure

ContribArt is distributed as a GitHub JavaScript Action. The action metadata is defined in `action.yml`, and the executable distribution entry point is `dist/index.js`.

The currently published repository does not expose a complete, clearly documented source-to-build workflow. Do not assume that editing the minified distribution bundle is equivalent to changing maintainable source code.

Before implementing a code-level change:

1. Inspect the current repository files and package scripts.
2. Confirm the intended source location and build process.
3. If the source or build instructions are unavailable, raise this in an issue before introducing a reconstructed or replacement implementation.
4. Do not describe reconstructed code as the original upstream source.

Documentation-only contributions can be proposed independently.

## Pull Request Process

1. Fork the repository.
2. Create a focused branch from the current `main` branch.

   ```bash
   git switch main
   git pull origin main
   git switch -c feature/short-description
   ```

3. Make the smallest change that fully addresses the issue.
4. Review your changes for unrelated edits, generated files, secrets, and accidental formatting changes.
5. Validate the change using the checks and build process supported by the repository. If a relevant check cannot be run, state that clearly in the pull request.
6. Commit with a concise message that describes the change.

   ```bash
   git add .
   git commit -m "Describe the change"
   ```

7. Push your branch and open a pull request against `main`.

   ```bash
   git push -u origin feature/short-description
   ```

## Pull Request Checklist

Before submitting, confirm that:

- [ ] The change addresses an existing issue or clearly explains its purpose.
- [ ] The scope is focused and avoids unrelated modifications.
- [ ] Existing action inputs remain compatible unless a breaking change has been discussed.
- [ ] Documentation and examples are updated when behavior changes.
- [ ] No credentials, tokens, or other secrets are included.
- [ ] Relevant validation has been completed, or any limitations are disclosed.
- [ ] Generated distribution files are updated only when required by the confirmed build process.
- [ ] The pull request description explains the change and how it was checked.

## Compatibility Guidelines

ContribArt currently documents these GitHub Action inputs:

| Input | Required | Current documented behavior |
| --- | --- | --- |
| `user_name` | No | GitHub username |
| `text` | Yes | Text rendered on the contribution grid; currently limited to 8 characters |
| `svg_file_name` | No | Output SVG filename; defaults to `gitartwork.svg` |
| `colors` | No | Comma-separated palette of exactly 5 HEX colors |

Please preserve existing input names and defaults when possible. Changes to input behavior, SVG output, or workflow requirements should be documented and discussed before merging.

When `colors` is provided, the documented format accepts five HEX values. When it is omitted, the default GitHub-style palette is used.

## Documentation Standards

- Use clear, direct English.
- Keep examples consistent with the actual action metadata and implementation.
- Do not document unsupported features or unverified behavior.
- Prefer concise examples that users can copy into their workflows.
- Update the README when a contribution changes user-facing behavior.

## Licensing and Attribution

By submitting a contribution, you agree that it may be distributed under the project's applicable license.

ContribArt is distributed under the **BSD-3-Clause** license. The repository also retains the original copyright and license notices for the upstream project from which it is derived. Do not remove, alter, or misrepresent required copyright, license, or attribution notices.

## Questions

If you are unsure whether a change fits the project, open an issue before starting substantial work.

Thank you for helping make ContribArt better.
