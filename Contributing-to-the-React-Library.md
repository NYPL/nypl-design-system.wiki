## Linting
This project uses [Prettier](https://github.com/prettier/prettier-vscode) and [Stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint) for linting.

## PRs
In order to be accepted, a PR:

- MUST be created from the `development` branch
- MUST pass the CI Build (test locally with `npm test`)
- MUST include a CHANGELOG description of the relevant changes
- MUST link to any relevant issue(s), typically to a JIRA ticket
- MUST match requirements specified in the [design documentation](http://themetronome.co/) for the component
- MUST add the component to the `index.ts` export

Additionally, a PR:

- SHOULD pass code requirements (compile)
- SHOULD follow the naming conventions and patterns set up in in the library
- SHOULD have all prop types declared. (Not familiar with Typescript and prop types? Check out [this cheatsheet](https://github.com/typescript-cheatsheets/react/blob/cc2ec67e0b36b7e838df8f2a54b4cd84df6c78cd/README.md#useful-react-prop-type-examples).)
- SHOULD have stories that show the full functionality of the component in different states (e.g., minimum amount of props, maximum amount of props, different visual states)
- SHOULD have unit tests and snapshot tests that cover any added functionality or design
- SHOULD contain components that are responsive, accessible, and mobile-first
- SHOULD contain functional components (i.e., stateless) _if possible_ for the component. Not sure what that means? Check out [Twilio's guide to functional components](https://www.twilio.com/blog/react-choose-functional-components).
- SHOULD include stories with controls to show off the use of the component – [See Storybook's guide to controls here.](https://storybook.js.org/docs/react/essentials/controls)
- SHOULD NOT break the test suite in any other way (`npm run test`)

## Who approves pull requests?
All code reviews MUST be approved by at least 1 maintainer. As a contributor, please stay on top of re-requesting reviews from your reviewers!

**Maintainers:**
- Marty Brutvan ([bigfishdesign13](http://github.com/bigfishdesign13))
- Edwin Guzman ([edwinguzman](http://github.com/edwinguzman))

**Contributors:**
- Olivia Wong ([oliviawongnyc](https://github.com/oliviawongnyc))
- Emma Mansell ([7emansell](https://github.com/7emansell))
- Jackie Quach ([jackiequach](https://github.com/jackiequach))
- Isabelle Stettler ([isastettler](https://github.com/isastettler))

## What do I do after my PR was approved?
Congrats on your approval! To move forward, your code MUST now be merged into the `development` branch.

Once your PR has been merged, you may be asked by a maintainer to run a release. Those instructions can be found [here](https://github.com/NYPL/nypl-design-system/wiki/How-to-Run-a-Release).

### Storybook
Running the static Storybook instance locally is OPTIONAL and should not be necessary. When changes are merged into `development`, Travis CI will automatically build the Storybook instance as a static site and deploy to the `gh-pages` branch. This branch is used to deploy to [Github Pages](https://nypl.github.io/nypl-design-system/reservoir/v3).

If you need to test the static build locally, run `npm run build-storybook:v3` and then view the `reservoir/v3/index.html` file in a browser. No server needs to be running since this is a static website. If you do run the static Storybook `npm` script, **do not commit the `storybook-static` directory**.

## Need help?
Are you stuck or unsure how to make some of these things work? Publish a draft PR and we can provide pointers. Would you like extra clarification with some of these concepts? The [Design System slack channel](https://app.slack.com/client/T025G613T/CLH9PL04E) has a bunch of people who want to help.