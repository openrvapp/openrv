# Repository rules

The GitHub settings this project runs with, kept here so they're reviewed like code. `apply.sh` applies them with the GitHub CLI; run it as a repository admin after changing a file here.

**`main`** (`main.json`)
- Changes arrive through pull requests only, squash-merged, so history stays linear. No force pushes, and the branch can't be deleted.
- A pull request needs one approving review. Code owners (`.github/CODEOWNERS`) are asked for it automatically, but the approval isn't required to come from one, so the Dependabot workflow below can approve patch and minor updates. A new push dismisses earlier approvals, and its last push must be approved by someone other than its author. Review threads must be resolved.
- CI must pass on the latest `main`: the device tests on the host, the firmware build, the website checks and the app checks (`.github/workflows/ci.yml`). If a job is renamed, update its name here too.
- Repository admins may merge a pull request without waiting for these, for a maintainer working alone or an urgent fix. They still can't push to `main` directly.

**Release tags** (`release-tags.json`): only repository admins can create `firmware-v*` and `app-v*` tags, which start release builds, and nobody can move or delete one once pushed, because the app checks downloaded firmware against the release published from its tag.

**Repository settings** (in `apply.sh`): squash merges only, auto-merge allowed, branches deleted after merging, Discussions on, the website on GitHub Pages (deployed by `.github/workflows/pages.yml`), private vulnerability reporting, Dependabot alerts and security fixes.

**Dependabot** (`.github/workflows/dependabot-auto-merge.yml`): each Dependabot pull request has auto-merge turned on, so it squash-merges by itself once CI passes and it's approved. The workflow approves patch and minor updates itself; major updates wait for a maintainer. Because `main` must be up to date before merging, a Dependabot pull request that falls behind waits until Dependabot rebases it (comment `@dependabot rebase` to hurry it); the workflow approves it again after the rebase. GitHub only lets a workflow approve pull requests when "Allow GitHub Actions to create and approve pull requests" is on, which `apply.sh` sets.
