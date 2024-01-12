# Neurobagel Release process

For all tools, our goal is to have the `main` branch releasable at all times.
That means:

- all linters and static tools are passing
- all tests are passing
- all new features since last release have appropriate documentation (as part of PR)
- the build is successful

**Note**: For features that take a lot of work to implement,
having `main` always be releasable requires an extra step.
For example a feature to "make this experiment reproducible"
might take several PRs to implement. 
To still have `main` be in a releasable state,
we will have to hide the in-progress feature behind 
a [feature flag](https://www.atlassian.com/continuous-delivery/principles/feature-flags).

The goal is that we **could** release always,
but we **choose** to release only when it makes sense.
Related: the work to **do** an actual release should be minimal,
and only involve the actual release process:

- changelog editing
- version increment picking
- celebrating :tada:

It should not include any fixes, changes, or the writing of new documentation.

## When to release

We will decide when to make a release as a team.
The goal for releases is:

- **Release often** - A release should not be a major thing that we only do every couple of months. 
- **Release regularly** - As much as we can, the releases should be at regular intervals. This may mean that different tools have different release intervals.
- **Release when it makes sense** - The idea is that we only push released versions to our deployments. So not every merged PR will get deployed. But we will want to deploy and thus release whenever we fix an important bug or a new feature.


## Auto-releasing using `intuit/auto` (WIP)

### Context
- This is done using a workflow called `release.yaml` and the `.autorc` configuration file
  - Note that the workflow uses PATs (not `GITHUB_TOKEN`, which doesn't have sufficient permissions) that have (among other permissions) R+W permissions to both issues and pull requests

### About PR labels
- `auto` uses custom labels applied to **pull requests** in a repo to determine when a release is made, which PRs are included in the release (and under what CHANGELOG heading), and to calculate the version bump for the release (major/minor/patch)
  - Each of these PR labels has one associated `releaseType` (defined in `.autorc`) that basically describes the version bump that should happen if a release were to be made containing only a PR with that label applied, and also the version bump if the label were paired with others (of potentially different `releaseType`s) on the same PR
    - Possible label `releaseType`s: "major", "minor", "patch", "skip", "none", "release" (**note that these do not refer to the labels themselves, which can have different names!**)
    - Multiple labels can have the same `releaseType`
    - Labels with a `releaseType` of "major"/"minor"/"patch" are called SEMVER labels - these are used to calculate the final version bump for a release

### Our configuration
You can find our PR label configuration here: [ADD LINK]

Our current `auto` configuration _only releases when a PR with the `release` **label** applied has been merged_.

When this happens, all the PRs that have been merged since the last release are collected and `auto` looks at the PR label(s) on each to figure out:
  - if the PR should be included in the changelog
    - note: if a PR has a label of `skip-release` (has `"releaseType": "skip"`) this always takes precedence over other SEMVER labels on the same PR
  - if so, what changelog heading it should go under (also defined at the label level in `.autorc`)

Finally, `auto` looks for the highest-priority `releaseType` among the included PRs based on their labels, and increments either the major, minor, or patch version accordingly.

### Steps to release
- To ensure that release changelogs include the desired PRs under the appropriate heading ...

Docs: https://intuit.github.io/auto/index

## What happens next [TODO]

Once you have made a new release, 
a new GH workflow will start to:

1. Build a new Docker image from the tagged commit
2. Ensure that the build and test succeed (if not -> :stop_sign: -> :scream: -> :hammer_and_wrench:)
3. Tag the new Docker image with two tags:
    - `latest` to show that it is the latest released version
    - `<version>` to show that it is the specified version
4. Push the Docker image to docker hub
5. (where applicable) -> push the new version to production
    - this may be a manual process

If we encounter a bug or notice things failing somewhere during this process, fixing this bug becomes the top priority for everyone. The fix for the bug becomes the next release and then gets deployed. While the fix is being worked on we will deploy `:oldstable`.

## How to release manually (OLD)

At any given moment, the `main` branch is in a releasable state (see above).
To actually make a release, we use the normal [GitHub release workflow](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository?tool=webui).
Specifically:

1. Click the "new Release" button
2. Add a new "tag"
    - the tag has to follow semantic versioning: https://semver.org/ (see below)
    - check out the changelog (see below) to decide whether to make a patch, minor, or major version increase
3. Add a title. The title has to match the "tag"
    - i.e. for a new release called `"v0.2.4"` the Release title would also be `"v0.2.4"`
4. Use the "generate release notes" button to add the `git log` since the last release
    - This also adds a section about new contributors!
5. Edit the changelog (see also the [Example release notes template](https://github.com/neurobagel/documentation/wiki/Release-process/#example-release-notes-template))
    - for minor and major versions (optional for patches) add a short description of the release on top of the changelog
    - e.g. "This release introduces new functionality for EEG data" or "This release introduces a breaking change in the XYZ workflow ..."
    - sort the changelog by type of change (i.e. a section with all of the `[FIX]` changes, one for all the `[FEAT]`, and so on)
    - remove irrelevant changes (e.g. dependabot version bumps?)
6. Store the release as a draft
7. Discuss the ready-to-go release during standup
    - gives folks a chance to take a last look
    - possibility for feedback on the release notes
8. Release if no objections :tada: 

## Example release notes template (OLD)

## Summary
_This release introduces X._
_This release includes a breaking change to Y._

## What's Changed
_(Aim to group changes of the same type/prefix)_

### New or improved features ✨

### Changes to the data model for inputs/outputs :gear:

### Documentation updates 📜

### Bug fixes 🛠️

### Other changes 🧹
