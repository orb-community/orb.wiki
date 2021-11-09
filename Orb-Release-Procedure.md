
1. The source of truth for the version is the root `version.go` file, which is semantic versioning plus an optional suffix.
1. There are three special branches: `main`, `develop`, and `release`. Note that `release` only exist during release candidate cycle.
1. For in-repo development (not forks), development happens in ephemeral `feature/*` branches, for example `feature/FEATURE-NAME` or `feature/ISSUE-ID`, which should be branched from `develop`
1. For extra-repo development (forks), development can happen directly in `develop` branch of the fork
1. Upon feature completion, a PR is created against the `develop` branch; CI will integrate, test, and build packages. If CI is green and the PR is approved, the change lands into `develop` branch.
1. Pushes to `develop` branch will build and push packages with the `-develop` suffix on the version, and `latest-develop` tag on docker.
1. When a new version is ready for release, a `release` branch is created from `develop` (or from `main` for a maintenance release). Once branched, `develop` may continue to receive new features for the next version.
1. Pushes to `release` branch will build and push packages (containers + AppImage) with the `-rc` suffix on the version, and `latest-rc` tag on docker.
1. Once `release` is fully prepared and tested, a PR is created against `main`, and the release is merged.
1. Once `release` is merged, **any changes from `release` are merged back into `develop`** and the `release` branch is deleted.
1. Once in `main`, the version should be updated to remove any version suffix, and the Build workflow is run manually to create the official artifacts with the final version number. The workflow will **also officially push `latest` tags to docker hub**.
1. Once official artifact(s) are created, a new Github Release is manually created with these artifacts, the change log is written, and the Release is published.

