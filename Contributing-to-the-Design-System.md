## Linting
This project uses [Prettier](https://github.com/prettier/prettier-vscode) and [Stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint) for linting.

## Creating a PR
New branches should be created from the `development` branch.

## PR Reviews
To get a PR accepted, PR should:
 - Pass the CI Build (test locally with `npm test`)
- Include a CHANGELOG description of the relevant changes if it includes changes within `src/`
- Link to any relevant issues and include a link to Storybook (grab the multidev link by clicking "Details" in the CI build for Netlify)
- Should match requirements specified in the [design documentation](http://themetronome.co/) for the component

All of our components should be responsive, accessible, and written mobile-first. Our components don't house state. Check out [Chakra UI](https://chakra-ui.com/) for our design inspiration.

## Who does approvals?
All code reviews must be approved by at least 1 maintainer. As a contributor, please stay on top of re-requesting reviews from your reviewers!

**Maintainers:**
- Helen V. Holmes ([scooooooooby](https://github.com/scooooooooby))
- Crystal Ngai ([hokei](http://github.com/hokei))

## What do I do after an approval?
Congrats on your approval! Merge into `development`, please.

### Storybook
There should be no need to run the static Storybook instances. If the static Storybook npm script is run, make sure to not commit the `storybook/storybook-static` directory.

When change are merged into `development`, Travis CI will automatically build the Storybook instance as a static site and deploy to the `gh-pages` branch. If this needs to be tested locally, run `npm run storybook:static` and then view the `storybook/index.html` file in a browser. No server needs to be running since this is a static web site.

## First time here?
Here are some basics to get everything approved: 

- Pass code requirements (should compile)
- Follow the naming conventions set up in in the library
- Have stories that show the full functionality of the component in different states (e.g., minimum amount of props, maximum amount of props)
- Should have tests that cover any added functionality
- Should not break the test suite in any other way (`npm run test`)

This is our list of [good first tickets](https://github.com/NYPL/nypl-design-system/issues?q=is%3Aissue+is%3Aopen+label%3A%22Good+First+Ticket%22).