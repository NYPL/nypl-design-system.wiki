## Schedule

A scheduled release for the NYPL Design System React Library will be completed bi-weekly on Thursday mornings.  This schedule is in alignment with the Design System 2-week development sprint cycles.

## Process

1. Switch to the `development` branch and pull the latest code.  Choose a semver number for the release and create a new branch using the following naming convention: `release-x.x.x`.  Make sure to use the new release number in the branch name.

1. Switch to the new release prep branch and run `npm version [<newversion> | major | minor | patch | build]` from the command prompt.  Assuming you select the correct `newversion` value, this will automatically update `package.json` and `package-lock.json` to the correct version number.

1. Edit the CHANGELOG so that all of the changes included in the release fall within a section named with the release number from step 1. Ensure that any breaking changes are listed in a "breaking changes" subsection. Commit and push the changes you just made.

1. Make a PR from the release prep branch to `development` and request appropriate reviewers. Title the PR "prep for release vX.X.X".

1. Once the PR is approved, merge it into `development`.

1. Make a PR from `development` to `release` and request appropriate reviewers. Title the PR "release vX.X.X".

1. Once the PR is approved, merge it into `release`.  **Be sure to paste the release notes from the CHANGELOG into the merge comment/description**.

1. Github Actions will create a git tag and release for this version automatically with the commit description as the release and tag body. You may optionally edit this on the Github releases page. 

1. Github Actions will publish the release to npm. You should can make sure the workflow has completed on the "Actions" tab, and then double check it was published successfully on [our package page](https://www.npmjs.com/package/@nypl/design-system-react-components).

### Announce the Release

Once the release has been completed, announce the release in the #design-system Slack channel using the following format:

>@channel #release<br>
>The NYPL Design System React Library has been upgraded from #.#.# to #.#.#. The CHANGELOG can be viewed here:<br>
>https://github.com/NYPL/nypl-design-system/blob/development/CHANGELOG.md

When new components are added to the React Library, also include the following with the Slack announcement:

>New components included in this release:
>- [component1]
>- [component2]
>- etc.