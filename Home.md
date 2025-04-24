# Git Branching Strategy for Skillbase by Theo Zahn

## Overview
This project follows a structured branching model to ensure a clean development process and maintain a stable production version at all times.

## `main` Branch
- The `main` branch always contains the production-ready, deployable code.
- Only thoroughly tested and approved changes from the `development` branch are merged here.
- Protected: Direct pushes are not allowed; only pull requests with successful tests are accepted.

## `development` Branch
- This is the integration branch where active development happens.
- Developers branch off from here to build new features or fix bugs.
- Regularly merged into `main` after code review and successful testing.

## Feature Branches
Feature branches are created from the `development` branch and are named according to their purpose.

Example structure:
development │ ├── frontend/ │ └── feature/user-login │ ├── backend/ │ └── feature/api-authentication

### Naming Convention
Use the pattern:

Examples:
- `frontend/feature/user-login`
- `backend/fix/login-token-expiry`

## Merging Rules
- Only merge a branch into its parent branch when:
  - The feature or fix is complete.
  - All tests are passing.
  - Code has been reviewed (via pull request).
- Use pull requests to merge:
  - Feature branches into `development`
  - `development` into `main` (after thorough review and testing)

## Benefits of This Strategy
- Keeps `main` always deployable and stable.
- Isolates new features and fixes in dedicated branches.
- Encourages peer reviews and CI testing before deployment.
- Scales well with solo or team development.

## CI/CD Integration
Our CI/CD pipeline using GitHub Actions and Vercel deploys automatically when `main` is updated. To ensure successful deployment:
- Test code locally and/or in preview environments.
- Use pull requests with required checks before merging to `main`.
