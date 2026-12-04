<!--
Branch: give this pull request a branch of its own. Start it from the latest
dev/vX.Y.Z, or from main when no dev/vX.Y.Z is open. This lists them, newest
first:
  git ls-remote --heads --sort=-version:refname origin 'dev/v*'

Base: that same dev/vX.Y.Z. A branch started from main opens against main,
and the maintainer then creates a dev/vX.Y.Z and moves the pull request onto
it. Nothing merges into main except the release.

The maintainer creates the dev/vX.Y.Z branches and cuts the releases. Only the
maintainer opens a pull request into main: the release pull request, from
dev/vX.Y.Z. Its body becomes the release notes.
-->

## What and why

<!-- What changes, and why. Link the issue: "Fixes #12" or "Refs #12". -->

## Checklist

- [ ] This pull request has a branch of its own, started from the latest `dev/vX.Y.Z` (or `main` when none is open)
- [ ] Every commit subject is a [Conventional Commit](https://www.conventionalcommits.org/): `type(scope): subject`
- [ ] The repository's own checks pass locally (its Makefile or README says how)
- [ ] Docs that describe the changed behaviour are updated
- [ ] No version bump, release notes or tag: the maintainer cuts releases
