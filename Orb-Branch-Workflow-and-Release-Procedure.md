
1. The source of truth for the version is the root `VERSION` file, which is semantic versioning plus an optional suffix.
1. There are two special branches: `main` and `develop`. `main` gets stable/self-host merges, while `develop` is continuous release.
1. For in-repo development (not forks), development happens in ephemeral `feature/*` branches, for example `feature/FEATURE-NAME` or `feature/ISSUE-ID`, which should be branched from `develop`
1. For extra-repo development (forks), development can happen directly in `develop` branch of the fork
1. Upon feature completion, a PR is created against the `develop` branch; CI will integrate, test, and build packages. If CI is green and the PR is approved, the change lands into `develop` branch.
1. Pushes to `develop` branch will build and push packages with the `-develop` suffix on the version, and `develop`, `VERSION-develop` and `VERSION-develop-HASH` tags on docker hub.
1. On stable release, `develop` is merged to `main`. Once in `main`, the version should be updated to remove any version suffix. Afterwards, the Build workflow is run manually to create the official artifacts with the final version number. The manual build requires specification of the pktvisor TAG to use for `orb-agent` build. The workflow will **also officially push `latest` tags to docker hub** (in addition to `VERSION` and `VERSION-HASH` tags).
1. Once official artifact(s) are created, a new Github Release is manually created with these artifacts, the change log is written, and the Release is published.
1. Update version notice and download links on getorb.io

![orb-Git-Actions-workflow](https://user-images.githubusercontent.com/97463920/160608637-45712710-b627-4023-ade9-ce93ff34723e.jpg)


