Here are some basics to get everything approved: 

- Pass code requirements (should compile)
- Follow the naming conventions set up in in the library
- Have all propTypes declared. Not familiar with Typescript and propTypes? Check out [this cheatsheet](https://github.com/typescript-cheatsheets/react/blob/cc2ec67e0b36b7e838df8f2a54b4cd84df6c78cd/README.md#useful-react-prop-type-examples).
- Have stories that show the full functionality of the component in different states (e.g., minimum amount of props, maximum amount of props)
- Have tests that cover any added functionality
- Not break the test suite in any other way (`npm run test`)

Some good rules of thumb include:
- Components should be responsive and mobile-first.
- Components should be functional and not contain state _if possible for the component_. Not sure what that means? Check out [Twilio's guide to functional components](https://www.twilio.com/blog/react-choose-functional-components).
- Stories should have controls that show off the use of the component. [See Storybook's guide to controls here.](https://storybook.js.org/docs/react/essentials/controls)

This is our list of [good first tickets](https://github.com/NYPL/nypl-design-system/issues?q=is%3Aissue+is%3Aopen+label%3A%22Good+First+Ticket%22).