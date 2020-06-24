1. Ensure `CHANGELOG`, `package.json` and `package-lock.json` have the appropriate semver numbers in the `development` branch. 
1. Make a PR from `development` to `release` and request appropriate reviewers. It is nice to title the PR "release vX.X.X".
1. Once the PR is approved, merge it with the **release notes in the commit description**.
1. Github Actions will create a git tag and release for this version automatically with the commit description as the release and tag body. You may optionally edit this on the Github releases page. 
1. Github Actions will publish the release to npm. You should can make sure the workflow has completed on the "Actions" tab, and then double check it was published successfully on [our package page](https://www.npmjs.com/package/@nypl/design-system-react-components).
1. Github Actions will also build the new storybook files and upload them to Github Pages in the `gh-pages` branch. 