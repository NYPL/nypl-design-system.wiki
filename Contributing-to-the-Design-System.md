## Linting
This project uses [Prettier](https://github.com/prettier/prettier-vscode) and [Stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint) for linting.

## Understanding Reviews in the DS
All branches must be created from the `development` branch.

## Types of Reviews
### Code Review
Code itself passes standards/best practices for that language and the components’ abilities match those described in the relevant [design documentation](http://themetronome.co/). It must also include updates to the CHANGELOG in the “Unreleased” section. When opening a PR, the PR should have the label “Needs Review”. When a code review is complete, the “Approved” label is added. Code reviews must go through one of the maintainers.

**Maintainers:**
- Helen V. Holmes ([scooooooooby](https://github.com/scooooooooby))
- Crystal Ngai ([hokei](http://github.com/hokei))

## Approvals
All code reviews must be approved by at least 1 maintainer.

## PRs Labels
We duplicate some of Github’s functionality with labels. We find this is helpful for understanding the status of PRs at a high glance, as well as understanding the status of certain things that Github currently can’t do (such as understanding if a review is in progress, or if a design review has been completed). A list of the labels we have and descriptions of their intended use can be found [here](https://github.com/NYPL/nypl-design-system/labels).

## Responsibilities of the Reviewer
Reviewers must:

- Change labels according to status
- Communicate any questions or help via @ comments on the PR using details about the particular question/help needed
- Communicate via Slack in [#design-system](https://nypl.slack.com/archives/CLH9PL04E) for real-time collaboration needed to close or approve a PR
- Follow the steps to build and test the PR
- Check off the review/test tasks when they pass inspection
- Add comments to places where code should be changed or questions need answering
- Add completion labels and use the “Approved” label when ready to merge
- Check PR status during the day

## Responsibility of the PR creator
PR creators must:
- Generate a PR with the `development` branch as the base branch
- Use the PR template format to describe the changes, build steps and necessary tests/review steps
- Respond in a timely manner to questions or changes requested
- Merge the code and delete the branch when able to merge
  - Has approval
  - Has the “Approved” label
  - Up-to-date with base branch
- Check PR status during the day

### Storybook
There should be no need to run the static Storybook instances. If the static Storybook npm script is run, make sure to not commit the `storybook/storybook-static` directory.

When change are merged into `development`, Travis CI will automatically build the Storybook instance as a static site and deploy to the `gh-pages` branch. If this needs to be tested locally, run `npm run storybook:static` and then view the `storybook/index.html` file in a browser. No server needs to be running since this is a static web site.