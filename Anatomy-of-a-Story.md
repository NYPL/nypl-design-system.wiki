This is a deep dive into how we write and structure a story for a component. To find out more about a component, check out the [Anatomy of a Component](https://github.com/NYPL/nypl-design-system/wiki/Anatomy-of-a-Component) page.

When creating stories, we want to document as much as possible for the component itself and how to use the component with other DS components or other libraries. More is better. The goal for maintainers and contributors is to write consistent-looking stories and documentation that other developers can use to easily figure out how to implement a component or pattern in their project.

## Using MDX, CSF, Knobs, and Controls
Currently, many stories are written using [Component Story Format (CSF)](https://storybook.js.org/docs/react/api/csf) and a combination of Knobs and Controls to dynamically update a component's props. We are in the process of converting and using MDX to write stories so we can be explicit about the story structure and use the built-in Controls scheme. As of Storybook version 6, it's recommended to use Controls over Knobs. When writing stories with MDX, using Controls is automatic and removes the need to explicitly write Knobs-related code.

## Story Structure

When writing a story, we want to include a structure that consists of but is not limited to:

* `<Meta>`
  * To configure figma with `decorators=[withDesign]`
  * To add the figma reference with `parameters={{ design: { type: “figma”, url: “...” } }}`
* Title
  * An h1 `#` heading
* `<Description>`
  * To use the component's code comment block for its description
* More Details Block (optional)
  * To add more explanatory text for the component
* `<Preview withToolbar>`
  * To wrap the `<Story>` component that displays the tab in Storybook
* `<ArgsTable>`
  * To display the comment block for every prop in the component’s interface
* Example SubTitle (optional)
  * An h2 `##` heading to describe different types of examples
  * Here's where the `<Canvas>` component and text can be used to render patterns and code blocks to resemble the component examples from figma
* Accessibility SubTitle (optional)
  * An h2 `##` heading to add explanations, caveats, etc regarding the accessibility of a component.
* Code Implementation SubTitle (optional)
  * An h2 `##` heading to add more details for complicated component usage
  * Here's where the `<Canvas>` component and text can be used to render patterns and code blocks


## Code Example

Comments added to show the structure described above.

`Button.stories.mdx`

```jsx
import { ... } from "@storybook/addon-docs/blocks";
// ...other necessary import statements.
import Button from "./Button";

// Used to declare and export the story tab in Storybook.
<Meta
  title="Button"
  component={Button}
  decorators={[withDesign]}
  parameters={{
    design: {
      type: "figma",
      url:
        "https://www.figma.com/file/qShodlfNCJHb8n03IFyApM/Master?node-id=11477%3A2298",
    },
  }}
/>

// The name of the component used as the doc's title.
# Button

// The description of the /** ... */ comment block from the function declaration of the
// component. This will render blank if there is no comment block.
<Description of={Button} />

// Wrap the `<Story>` component to display as an example in the document.
// The `<Story>` component is the main component that is exported to display in each
// section's tab. The `args` prop in the `Story` component can used to add
// default Controls values.
<Preview withToolbar>
  <Story name="Basic">{args => <Button {...args}>Button Text</Button>}</Story>
</Preview>

// To render the props table for a component.
<ArgsTable story="Basic" />

// A subtitle to describe an example of how to use the component
## With Icons

The `Icon` component collaborates great with the `Button` component. Check out
`src/components/Icons/IconTypes` to see the list of icon and logo names that
can be rendered or check out the Controls section for this story.

// In this `Story` component, we are adding a custom args prop named `displayLeft` to
// control where the `Icon` component is rendered (to the left or right of the inline text).
<Story
  name="With Icon"
  args={{
    displayLeft: true,
    iconType: IconNames.search,
  }}
  argTypes={{
    iconType: {
      control: {
        type: "select",
        options: IconNames,
      },
    },
  }}
>
  {args => (
    <Button {...args}>
      {args.displayLeft && (
        <Icon
          name={args.iconType}
          decorative={true}
          modifiers={["small", "icon-left"]}
        />
      )}
      Button Text
      {!args.displayLeft && (
        <Icon
          name={args.iconType}
          decorative={true}
          modifiers={["small", "icon-right"]}
        />
      )}
    </Button>
  )}
</Story>

<br />

// Another subtitle to describe more examples.
## Other Examples

Modifying the `buttonType` prop:

// We can use the `Canvas` component to render component examples
// along with their respective code snippet.
<Canvas>
  <Button buttonType={ButtonTypes.Primary}>Primary</Button>
  <Button buttonType={ButtonTypes.Secondary}>Secondary</Button>
  <Button buttonType={ButtonTypes.Pill}>Pill</Button>
  <Button buttonType={ButtonTypes.Link}>Link</Button>
</Canvas>

Modifying the `disabled` prop:

<Canvas>
  <Button disabled={false}>Enabled</Button>
  <Button disabled={true}>Disabled</Button>
</Canvas>

```