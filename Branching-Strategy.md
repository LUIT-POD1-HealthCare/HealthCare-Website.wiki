This page will provide guidance to create your branch for develop, feature, and realise. 

# GitHub Branching Strategy for Migrating Static Website

## Main Branches:
- **Master Branch (Production):** Represents the stable and production-ready version of the website.
- **Development Branch (Dev):** Represents the latest development version of the website.

## Feature Branches:
- **Feature branches:** Created for each new feature or enhancement.
  - Naming convention: `feature/<feature-name>` or `feature/<issue-number>-<brief-description>`

## Release Branches:
- **Release branches:** Created when preparing for a new release.
  - Naming convention: `release/<version-number>`

## Hotfix Branches:
- **Hotfix branches:** Created to address critical issues or bugs in the production environment.
  - Naming convention: `hotfix/<issue-number>-<brief-description>`

## Pull Request Workflow:
- Developers create feature branches from the development branch.
- Once the feature is complete, developers create a pull request (PR) to merge their changes into the development branch.
- PR undergoes code review by peers.
- After approval and successful CI/CD pipelines, the feature is merged into the development branch.

## Release Workflow:
- When ready for release, a release branch is created from the development branch.
- Final testing and any necessary bug fixes are done on the release branch.
- Once deemed ready for production, the release branch is merged into the master branch.
- After deployment, the release branch is also merged back into the development branch.

## Hotfix Workflow:
- In case of critical issues in production, a hotfix branch is created from the master branch.
- The fix is implemented, tested, and merged directly into the master branch.
- The hotfix is then merged back into the development branch to ensure the fix is incorporated into future releases.

## Continuous Integration/Continuous Deployment (CI/CD):
- Automated testing and deployment pipelines are set up for each branch to ensure code quality and streamline the deployment process.
- CI/CD pipelines trigger on each pull request, automatically running tests and deploying to development environments for validation.

## Documentation:
- Maintain documentation outlining the branching strategy, naming conventions, and workflows to ensure consistency and understanding among team members.

## Git Tagging:
- Use Git tags to mark specific commits (e.g., releases) for easy reference and rollback if necessary.


