**This for Storybook v6.x.**

This is a deep dive into how we write and structure a story for a component. To find out more about a component, check out the [Anatomy of a Component](https://github.com/NYPL/nypl-design-system/wiki/Anatomy-of-a-Component) page.

When creating stories, we want to document as much as possible for the component itself and how to use the component with other DS components or other libraries. More is better. The goal for maintainers and contributors is to write consistent-looking stories and documentation that other developers can use to easily figure out how to implement a component or pattern in their project.

## Using MDX and Controls
Currently, many stories are written using [Markdown Documentation(MDX)](https://storybook.js.org/docs/react/api/mdx) and [Controls](https://storybook.js.org/docs/react/essentials/controls) to dynamically update a component's props.

## Story Structure

When writing a story, we want to include a structure that consists of but is not limited to:

* `<Meta>`
  * To add the page to the right Storybook category, set `title={getCategory("...")}`
  * Declare the component by setting `component={...}`
  * Configure Figma with `decorators=[withDesign]`
  * Add the Figma reference with `parameters={{ design: { type: “figma”, url: “...” } }}`
  * Add a reference to Jest unit tests through `parameters={{ jest: ["....test.tsx"] }}`
  * Add `argTypes` to declare if a prop has a default value or is disabled. Always show every prop but disable if users should not update it (such as the `id` prop).
* Title
  * An h1 `#` heading
* Component Version Table
  * This table contains the DS version where the component was first added and where it was last updated.
* Table of Contents
  * List of all the headings in the component's story. This always includes `Overview`, `Component Props`, and `Accessibility`. The rest of the headings are based on props that should be highlighted and examples.
* Overview
  * This mandatory first heading contains the general description of the component.
  * Declare `<Description of={...}>` to use the component's code comment block for its description
* Component Props
  * This mandatory heading contains the main `Canvas` block with `args` set to controls in Storybook's "Canvas" section.
  * `<Canvas withToolbar>` is used to wrap the `<Story>` component that displays the tab in Storybook
  * This section also declares `<ArgsTable storybook="...">` to display the comment block for every prop in the component’s interface
* Accessibility
  * This mandatory heading contains accessibility information about the component.
  * Make sure this also contains a list of "Resources" linking to relevant accessibility resources. Link credible resources such as from W3C or Deque.
* Optional Headings
  * If additional headings were declared in the "Table of Contents", those headings must be written here. Typically, they describe component variants, component props, and component examples.
  * Here's where the `<Canvas>` and `<DSProvider>` components and text can be used to render patterns and code blocks to resemble the component examples from the relevant Figma designs.

## Code Example

Comments added to show the structure described above.

`Button.stories.mdx`

```mdx
import { ButtonGroup, VStack } from "@chakra-ui/react";
import {
  ArgsTable,
  Canvas,
  Description,
  Meta,
  Story,
} from "@storybook/addon-docs";
import { withDesign } from "storybook-addon-designs";

import Button, { ButtonElementType } from "./Button";
import { ButtonTypes } from "./ButtonTypes";
import Icon from "../Icons/Icon";
import { getCategory } from "../../utils/componentCategories";
import DSProvider from "../../theme/provider";

export const iconNames = [
  "accessibility_full",
  "accessibility_partial",
  "action_check_circle",
  // ...
];

<Meta
  title={getCategory("Button")}
  component={Button}
  decorators={[withDesign]}
  parameters={{
    design: {
      type: "figma",
      url: "https://www.figma.com/file/qShodlfNCJHb8n03IFyApM/Master?node-id=11477%3A2298",
    },
    jest: ["Button.test.tsx"],
  }}
  argTypes={{
    buttonText: { description: "Only used for Storybook" },
    buttonType: {
      table: { defaultValue: { summary: "primary" } },
    },
    className: { control: false },
    displayIcon: { description: "Only used for Storybook." },
    displayIconLeft: {
      description: "Move the icon left or right. Only used for Storybook.",
    },
    iconType: {
      control: { type: "select" },
      options: iconNames,
      description: "Select the icon. Only used for Storybook.",
    },
    id: { control: false },
    isDisabled: { table: { defaultValue: { summary: false } } },
    mouseDown: { table: { defaultValue: { summary: false } } },
    onClick: { control: false },
  }}
/>

# Button

| Component Version | DS Version |
| ----------------- | ---------- |
| Added             | `0.0.4`    |
| Latest            | `0.28.0`   |

## Table of Contents

- [Overview](#overview)
- [Component Props](#component-props)
- [Accessibility](#accessibility)
- [Button Groups](#button-groups)
- [With Icons](#with-icons)
- [Patterns](#patterns)
- [Other Examples](#other-examples)

## Overview

<Description of={Button} />

Update the `buttonType` in the Controls section to see the types of buttons
that can be rendered.

- `"primary"` is used for actions that move the user forward. This is the default.
- `"secondary"` is used for actions that move the user back, such as cancellations.
- `"callout"` is used for call to action text such as "Donate".
- `"pill"` is used for equally weighted actions within cards and always in a set.
- `"link"` is used for equally weighted actions in a text based list.
- `"noBrand"` is a variant used when there is no brand and will display the
  background color as black.

When one and only one `Icon` component is passed inside a `Button` component with
no text, it will automatically be configured to use the `"iconOnly"` type.

## Component Props

<Canvas withToolbar>
  <Story
    name="Button with Controls"
    args={{
      buttonText: "Button Text",
      buttonType: "primary",
      className: undefined,
      displayIcon: false,
      displayIconLeft: true,
      iconType: "search",
      id: "button-id",
      isDisabled: false,
      mouseDown: undefined,
      onClick: undefined,
      type: "button",
    }}
  >
    {(args) => (
      <Button
        buttonType={args.buttonType}
        className={args.className}
        id={args.id}
        isDisabled={args.isDisabled}
        mouseDown={args.mouseDown}
        onClick={args.onClick}
        type={args.type}
      >
        {args.displayIcon && args.displayIconLeft && (
          <Icon name={args.iconType} align="left" size="small" />
        )}
        {args.buttonText}
        {args.displayIcon && !args.displayIconLeft && (
          <Icon name={args.iconType} align="right" size="small" />
        )}
      </Button>
    )}
  </Story>
</Canvas>

<ArgsTable story="Button with Controls" />

## Accessibility

The Reservoir `Button` component renders an HTML `<button>` element that is
accessible. `Button`s should be used to perform user actions or submit forms,
never to link and go to another page. For `Button`s without text and only an
icon, make sure to pass an `aria-label` value to the `Button`. `Button`s cannot
have images of text.

Resources:

- [W3C WAI ARIA Button](https://www.w3.org/TR/wai-aria-practices-1.1/#button)
- [W3C WAI ARIA Button Examples](https://www.w3.org/TR/wai-aria-practices-1.1/examples/button/button.html)
- [MDN ARIA: button role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/button_role)
- [Chakra UI Button](https://chakra-ui.com/docs/components/form/button)

## Button Groups

Primary and secondary buttons should be grouped like in the following example.
The `ButtonGroup` component, which is directly exported from Chakra UI, should
be used to wrap the `Button` component.

<Canvas>
  <Story name="Button Groups">
    <ButtonGroup>
      <Button buttonType="secondary" id="group-1">
        Button
      </Button>
      <Button id="group-2">Submit</Button>
    </ButtonGroup>
  </Story>
</Canvas>

## With Icons

The `Icon` component collaborates great with the `Button` component. Check out
[`src/components/Icons/IconTypes`](https://github.com/NYPL/nypl-design-system/blob/development/src/components/Icons/IconTypes.tsx)
to see the full list of icon and logo names that can be rendered.

<Canvas>
  <Story name="With Icon">
    <VStack align="left" spacing="input.group.button.vstack" width="150px">
      <Button id="icon-1">
        <Icon name="search" align="left" size="small" />
        Button Text
      </Button>
      <Button id="icon-2">
        Button Text
        <Icon name="search" align="right" size="small" />
      </Button>
    </VStack>
  </Story>
</Canvas>

The icon can be placed to the left or the right of the button text.

<Canvas>
  <DSProvider>
    <ButtonGroup>
      <Button buttonType="secondary" id="icon-left">
        <Icon name="arrow" iconRotation="rotate90" align="left" size="small" />
        Previous
      </Button>
      <Button buttonType="secondary" id="icon-right">
        Next
        <Icon
          name="arrow"
          iconRotation="rotate270"
          align="right"
          size="small"
        />
      </Button>
    </ButtonGroup>
  </DSProvider>
</Canvas>

Text in a button is optional if an icon is rendered, but make sure that there
is an `aria-label` passed to the `Button` component `aria-label="Previous"`.

<Canvas>
  <DSProvider>
    <ButtonGroup>
      <Button aria-label="Previous" buttonType="secondary" id="prev-btn">
        <Icon name="arrow" iconRotation="rotate90" size="small" />
      </Button>
      <Button aria-label="Next" buttonType="secondary" id="next-btn">
        <Icon name="arrow" iconRotation="rotate270" size="small" />
      </Button>
      <Button aria-label="Close" buttonType="secondary" id="close-btn">
        <Icon name="close" size="small" />
      </Button>
    </ButtonGroup>
  </DSProvider>
</Canvas>

## Patterns

Buttons are blue by default but should be red when it is intended to be used as
a call out. The "Back to Top" button must be of `buttonType="secondary"` and
must include an up arrow icon on the right side.

<Canvas>
  <Story name="Patterns">
    <ButtonGroup>
      <Button buttonType="callout" id="donate-btn">
        Donate to this library
      </Button>
      <Button buttonType="secondary" id="top-btn">
        Back to Top
        <Icon
          name="arrow"
          iconRotation="rotate180"
          size="small"
          className="right"
          align="right"
        />
      </Button>
    </ButtonGroup>
  </Story>
</Canvas>

## Other Examples

The variations modified by the `buttonType` prop:

<Canvas>
  <DSProvider>
    <ButtonGroup>
      <Button id="primary-btn">primary</Button>
      <Button buttonType="secondary" id="secondary-btn">
        secondary
      </Button>
      <Button buttonType="callout" id="callout-btn">
        callout
      </Button>
      <Button buttonType="pill" id="pill-btn">
        pill
      </Button>
      <Button buttonType="link" id="link-btn">
        link
      </Button>
      <Button buttonType="noBrand" id="nobrand-btn">
        noBrand
      </Button>
    </ButtonGroup>
  </DSProvider>
</Canvas>

Modifying the `isDisabled` prop:

<Canvas>
  <DSProvider>
    <ButtonGroup>
      <Button id="enabled-btn" isDisabled={false}>
        Enabled
      </Button>
      <Button id="disabled-btn" isDisabled>
        isDisabled
      </Button>
    </ButtonGroup>
  </DSProvider>
</Canvas>
```