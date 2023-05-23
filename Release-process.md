# Neurobagel Release process

For all tools, our goal is to have the `main` branch releasable at all times.
That means:

- all linters and static tools are passing
- all tests are passing
- all new features since last release have appropriate documentation (as part of PR)
- the build is successful

The goal is that we **could** release always,
but we **choose** to release only when it makes sense.
Related: the work to **do** an actual release should be minimal,
and only involve the actual release process:

- changelog editing
- version increment picking
- celebrating :tada:

It should not include any fixes, changes, or the writing of new documentation.


## How to release

At any given moment, the `main` branch is in a releasable state (see above).
To actually make a release, we use the normal [GitHub release workflow](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository?tool=webui)



All the tools that are meant to be deployed by a user need to be versioned.
Right now the only exception is the [annotation tool](https://github.com/neurobagel/annotation_tool)
which is a static app that is only deployed once for everyone to use like a service.

To give all other tools a version, we will have to create releases.
Because we have only one main branch in each repository,
we expect the tool to be in a deployable state after every merged pull request.

We will test that the tool is deployable by:

1. Including the build process in the CI run (i.e. building the Docker image)
   1. if this fails: -> build needs fixing
2. Running our tests inside of the Docker image
   1. This will likely mean that we will have to include dev dependencies like the test runner in the production image
   2. If this fails -> code needs fixing

This will happen in every Pull Request and be part of the review. 

On a successful merge:

- the built Docker image for the tool gets tagged as `<Image>:unstable` and pushed to Dockerhub
  - that means `:unstable` on Dockerhub will always be in line with the HEAD of `main` on Github
  - however: we will not **deploy** `:unstable` to our running instances
  - the idea of `:unstable` is that it should be easy to try out the current version of the tool as it would run in production and to ensure that we could deploy it
- some automatic tooling (TBD) amends a running changelog with the current PR. the idea of this changelog is that
  - it gives us a quick sense of what changes have been made since last release
  - it serves as an easy starting point for a release changelog 

Every couple of merges, we make a manual decision to release. The goal is to have a relatively regular release rhythm, with a bias towards frequent and smaller releases.
[We will use semver](https://semver.org/) for versioning our releases.

To do a release we will do:
- review the changelog and decide whether the release is a patch, minor, or major increment (see https://semver.org/)
- edit the auto-generated changelog template for the release
- begin the (semi-) automatic process of releasing (e.g. a PR from main, TBD) so that
  - the current main HEAD gets a release tag
  - the Docker image built from main HEAD gets tagged as both:
    - the new release semver, e.g. `<Image>:v0.1.2` AND also `<Image>:latest` - so that `:latest` is always the latest stable release (c.f. `:unstable`)
  - the old `:latest` gets tagged as `:oldstable`
- After this process is completed, deploy the new released version to our running instance (manually or automatically)


If we encounter a bug or notice things failing somewhere through this process, fixing this bug becomes the top priority for everyone. The fix for the bug becomes the next release and then gets deployed. While the fix is being worked on we will deploy `:oldstable`.