
# GitHub Branching Strategy for Migrating Static Website

## Main Branches:
- **Master Branch (Production):** Represents the stable and production-ready version of the website and signifies the code running in production.
- **Development Branch (Dev):** Represents the latest development version of the website and all feature branches are merged into this branch.

## Feature Branches:
- **Feature branches:** Created for S3 Bucket, CloudFront Distribution, Remote Backend, etc.
  - Naming convention: `feature/<feature-name>` or `feature/<issue-number>-<brief-description>`.
  - Initiated from Dev and is intended for new features or considerable changes.
  - Each feature would have its own branch.
  - Once the feature is finalized, it is merged back into Dev branch.

## Release Branches:
- **Release branches:** Created when preparing for a new release.
  - Naming convention: `release/<version-number>`.
  - Utilized for testing, bug fixes, and arranging release notes.
  - New features should not be included in this branch, bug fixes only.


## Hotfix Branches:
- **Hotfix branches:** Created to address critical issues or bugs in the production environment.
  - Naming convention: `hotfix/<issue-number>-<brief-description>`.
  - Initiated from the master branch to fix significant errors in production.
  - To fix critical issues that cannot wait for the next planned release.

## Pull Request Workflow:
- Developers create feature branches from the Dev branch.
- Once the feature is complete, developers create a pull request (PR) to merge their changes into the Dev branch.
- PR undergoes code review by any member of the POD1 team.
- After approval and successful CI/CD pipelines, the feature is merged into the Dev branch.

## Release Workflow:
- When ready for release, a release branch is created from the Dev branch.
- Final testing and any necessary bug fixes are done on the release branch.
- Once deemed ready for production, the release branch is merged into the master branch.
- After deployment, the release branch is also merged back into the Dev branch.

## Hotfix Workflow:
- In case of critical issues in production, a hotfix branch is created from the master branch.
- The fix is implemented, tested, and merged directly into the master branch.
- The hotfix is then merged back into the Dev branch to ensure the fix is incorporated into future releases.

## Continuous Integration/Continuous Deployment (CI/CD):
- Automated testing and deployment pipelines are set up for each branch to ensure code quality and streamline the deployment process.
- CI/CD pipelines trigger on each pull request, automatically running tests and deploying to development environments for validation.

## Documentation:
- Maintain documentation outlining the branching strategy, naming conventions, and workflows to ensure consistency and understanding among team members.

## Git Tagging:
- Use Git tags to mark specific commits (e.g., releases) for easy reference and rollback if necessary.

## GitHub Flow:
 - The team agreed on using GitHub Flow to assist in the development process, enhance and encourage teamwork, and double-checking the codes. Also, if modifications are needed all team members must agree.



