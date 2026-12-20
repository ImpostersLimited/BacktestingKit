# Release Checklist

## Pre-release Validation

- [ ] Pass the hosted debug and release build and test jobs with complete concurrency checking and compiler warnings treated as errors.
- [ ] Run `swift run BacktestingKitTrialDemo`.
- [ ] Run `bash tools/parity/run_parity.sh` if the local JS engine checkout is available. Record the engine revision or the reason parity was skipped.

## API and Behavior Review

- [ ] Check the diff since the previous tag for changes to v2/v3 model contracts and the ISO8601 and chronological ordering requirements.
- [ ] Confirm the documented entry points (`BKEngine.runV2`, `BKEngine.runV3`, `BKEngine.runDemo`) still compile.

## Packaging and Metadata

- [ ] Check `Package.swift` products, targets, resources, and supported platforms.
- [ ] Exclude generated parity and build artifacts.
- [ ] Prepare the versioned entry in [CHANGELOG.md](../CHANGELOG.md).

## Publish

- [ ] Tag the verified commit on `main` as `vX.Y.Z` and push the tag.
- [ ] Publish the GitHub release with the changelog entry and verification results.
- [ ] Confirm GitHub shows the intended release as latest and the tag resolves to the verified commit.
