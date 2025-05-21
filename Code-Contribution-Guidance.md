# Code Contribution Guidance

This document outlines the standards for contributing code to our private project. Please follow these rules to maintain code quality and ensure smooth collaboration.

## Branching Strategy

- Use a separate branch for each feature or bugfix.
- Name branches descriptively, for example:
  - `feature/user-authentication`
  - `bugfix/image-upload-error`
- Each team member works in their own branches to avoid conflicts.
- more in [https://github.com/zahntheo/Skillbase/wiki#git-branching-strategy-for-skillbase](Branching Strategie)

## Commit Rules

- Only commit code that is functional and does not break the build.
- Commit messages must be meaningful and clearly describe the change.
  - Examples:
    - `Add login functionality with JWT authentication`
    - `Fix crash on image upload due to null pointer`
- Avoid vague commit messages like `update`, `fix bug`, or `changes`.

## Working with Issues

- Work on only one issue at a time.
- When encountering a new problem or idea, create a corresponding issue immediately.
- Tag issues appropriately (e.g., `bug`, `enhancement`, `discussion`).
- Reference the related issue ID in your commits using `#` (e.g., `Fix logout redirect (#12)`).

## Code Quality and Reviews

- Write clear, maintainable, and well-documented code.
- Use consistent code style throughout the project.
- Add comments where necessary, but avoid obvious or redundant comments.
- All code should be reviewed by the other team member before being merged into the main branch.
- Perform basic testing locally before submitting a pull request.

## Pull Requests

- Pull requests should be focused on a single topic (feature or bugfix).
- Include a summary of what was done and reference any relevant issue numbers.
- Do not merge your own pull requests without review unless agreed upon.

## General Collaboration Guidelines

- Communicate regularly about the progress or blockers.
- Keep the main branch always in a deployable state.
- Merge the main branch into your feature branch regularly to avoid drift.
- Rebase or squash commits if needed to keep history clean.


---

By following these guidelines, we can ensure a more productive and maintainable development process.
