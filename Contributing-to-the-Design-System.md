# Reviews for Creating/Updating Components within the Design System
All branches must be created from the `development` branch.

## Types of Reviews
### Code Review
Code itself passes standards/best practices for that language and the components’ abilities match those described in the relevant [design documentation](http://themetronome.co/). It must also include updates to the CHANGELOG in the “Unreleased” section. When opening a PR, the PR should have the label “Needs Review”. When a code review is complete, the “Code Review Complete” label is added. Code reviews must go through one of the maintainers.

**Maintainers:**
- Helen V. Holmes ([scooooooooby](https://github.com/scooooooooby)
- Crystal Ngai ([hokei](http://github.com/hokei)

## Approvals
All code reviews must be approved by at least 1 maintainer. If a review is for a new component and includes design elements as opposed to simply _functionality_ improvements, a design reviewer must be flagged as well. All PRs need at least one review in order to be merged into `development`. When all proper approvals have been given, reviewers should apply the “Ship It” label.

## PR Restrictions
Currently there are no restrictions in the way that PRs can be named. This will change in the future when we have multidev environments set up and working, work which is being tracked with [issue #15](https://github.com/NYPL/nypl-design-system/issues/15).

In the meantime we have been prefixing branch names with their related JIRA ticket project and ticket number (e.g., “SFR-648-adds-breadcrumbs”) for added information.

## PRs Labels
We duplicate some of Github’s functionality with labels. We find this is helpful for understanding the status of PRs at a high glance, as well as understanding the status of certain things that Github currently can’t do (such as understanding if a review is in progress, or if a design review has been completed). A list of the labels we have and descriptions of their intended use can be found [here](https://github.com/NYPL/nypl-design-system/labels).

## Responsibilities of the Reviewer
Reviews must:

- Change labels according to status
- Communicate any questions or help via @ comments on the PR using details about the particular question/help needed
- Communicate via Slack in [#design-system](https://nypl.slack.com/archives/CLH9PL04E) to ping each other notifications of changes or questions needed on a PR
- Follow the steps to build and test the PR
- Check off the review/test tasks when they pass inspection
- Add comments to places where code should be changed or questions need answering
- Add completion labels and use the “Ship It!” label when ready to merge
- Ping the creator when the change is shippable via Slack
- Check PR status during the day

## Responsibility of the PR creator
PR creators must:
- Generate a PR with the `development` branch as the base branch
- Use the PR template format to describe the changes, build steps and necessary tests/review steps
- Respond in a timely manner to questions or changes requested
- Merge the code and delete the branch when able to merge
  - Has approval
  - Has the “Ship It!” label
  - Up-to-date with base branch
- Check PR status during the day

### Storybook
There should be no need to run the static Storybook instances. If the static Storybook npm script is run, make sure to not commit the `storybook/storybook-static` directory.

When change are merged into `development`, Travis CI will automatically build the Storybook instance as a static site and deploy to the `gh-pages` branch. If this needs to be tested locally, run `npm run storybook:static` and then view the `storybook/index.html` file in a browser. No server needs to be running since this is a static web site.