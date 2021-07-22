There are 3 places where a commit can start. Either in the feature branch, main (dev) branch, or the release branch. The general guidelines for where to start are as follows.

* If you are developing a new feature that will require several commits to function, push your changes to the feature branch. 
* If you have finished a feature, then you can re-integrate it into the main branch. 
* Small changes and hotfixes can be made directly into the main branch. 
* Once all desired changes are finished for the next release, the main branch can be merged into the release branch.
* Once the release branch has been bug-fixed, a release can be published (this will automatically create a new tag).

## Steps for Feature Integration
## Scenario 1
1. If a feature is large enough to necessitate it's own branch, add it to the feature branch, or re-create the feature branch if it has been recently emrged.
2. Once the features in the feature branch are finished, they can be merged back into the main branch. This PR MUST be reviewed by at least ONE other person.
3. Bug-fixes from down stream can be continuously merged back into the feature branch.

## Scenario 2
1. If a feature does not necessiate it's own branch, it can be added to the main branch.

## Steps to Prepare for Release
1. Once all features wanted for the next release are in main, they can be merged into the release branch.
2. Here in the release branch, ONLY bug-fixes are allowed.

## General Policy
* All PRs must be reviewed by at least ONE other person.
* All unit tests must pass before a PR can be merged.
* Our default merge is squash merge.
* All commit messages for user-created code must be meaningful.
* We use [Semantic Versioning 2.0.0](https://semver.org/).

## feature Branch Policy
* Only merges into the main branch.
* Does not accept merges.
* Once a PR is merged, the feature branch can be deleted.

## main Branch Policy
* Only merges into release branch.
* Only accepts merges from the feature branch.
* Only commits for bug-fixes and small features that do not necessitate their own branch are allowed.

## release Branch Policy
* Does not merge into other branches.
* Only accepts merges from the main branch. 
* Only commits to bug-fix are allowed in the release branch.
* Commits pertaining to the documentation website, generated from the JavaDoc, should only occur here.
* Once a feature has been published, the release branch can be deleted.

## Tag Release Policy
* The release branch must be reviewed by at least TWO persons before a release can be published.
* All unit tests must pass before a release can be published.