**This for Storybook v7.x. and is outdated. Please see the main [Anatomy of a Story](https://github.com/NYPL/nypl-design-system/wiki/Anatomy-of-a-Story) page.**

This is a deep dive into how we write and structure a story for a component. To find out more about a component, check out the [Anatomy of a Component](https://github.com/NYPL/nypl-design-system/wiki/Anatomy-of-a-Component) page.

When creating stories, we want to document as much as possible for the component itself and how to use the component with other DS components or other libraries. More is better. The goal for maintainers and contributors is to write consistent-looking stories and documentation that other developers can use to easily figure out how to implement a component or pattern in their project.

## Creating a Component Story
Storybook stories are written in `.stories.tsx` files. A separate documentation page, detailed below, can be written in `.mdx` files.

### Story Structure

When writing a story `.stories.tsx` file, we want to include a structure that consists of but is not limited to:

* `meta` object of type `Meta` - this should be the default export of the file.
  * `const meta: Meta<typeof Accordion> = { … };`
  * To add the page to the right Storybook category, set `title: getCategory("...")`.
  * Declare the component by setting `component` property with the exported component.
  * Configure Figma with `decorators: [withDesign]`.
  * Add `argTypes` to declare if a prop has a default value or is disabled. Always show every prop but disable if users should not update it (such as the id prop).
* `Story` type created from the type of the component
  * `type Story = StoryObj<typeof Accordion>;`
* `WithControls` main Story - this is the main component Story that has Controls configured. This will always be the first story for all components with the same name.
  * `export const WithControls: Story = { … };`
  * Declare an `args` property object with the args defined in the `argTypes` in the `meta` object.
  * Declare a `parameters` property object with a Figma reference through the `design: { type: “figma”, url: “...” } property.
  * Declare a `parameters` property object with a Jest test reference through the `jest: “Accordion.test.tsx”` property.
* All other stories are exported objects with a type of `Story.
  * `export const AnotherComponentExample: Story = { … };`

### Documentation Structure

When writing a document `.mdx` file, we want to include a structure that consists of but is not limited to:

* `<Meta>`
  * Has an `of` prop referencing the component `.stories.tsx` file.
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
  * This mandatory heading contains the main `Canvas` block.
  * `<Canvas of={}>` is used and the `of` prop references the component `.WithControls` story.
  * This section also declares <ArgsType of="..."> to display the comment block for every prop in the component’s interface.
* Accessibility
  * This mandatory heading contains accessibility information about the component.
  * Make sure this also contains a list of "Resources" linking to relevant accessibility resources. Link credible resources such as from W3C or Deque.
* Optional Headings
  * If additional headings were declared in the "Table of Contents", those headings must be written here. Typically, they describe component variants, component props, and component examples.
  * Here's where the <Canvas> component and text can be used to render patterns and code blocks to resemble the component examples from the relevant Figma designs.

## Code Example

Code shorten for brevity.

### Accordion.stories.tsx

```tsx
import { VStack } from "@chakra-ui/react";
import type { Meta, StoryObj } from "@storybook/react";
import { withDesign } from "storybook-addon-designs";

import { Accordion, AccordionDataProps } from "./Accordion";
import Card, { CardHeading, CardContent } from "../Card/Card";
import Checkbox from "../Checkbox/Checkbox";
import CheckboxGroup from "../CheckboxGroup/CheckboxGroup";
import Heading from "../Heading/Heading";

const accordionData: AccordionDataProps[] = [
  {
    accordionType: "default",
    label: "Tom Nook",
    panel: <Card ...>...</Card>
  },
];

const accordionLongTextData: AccordionDataProps[] = [ ... ];
const faqContentData: AccordionDataProps[] = [ ... ];

const meta: Meta<typeof Accordion> = {
  title: "Accordion",
  component: Accordion,
  decorators: [withDesign],
  argTypes: {
    accordionData: {
      options: ["defaultData", "longTextData", "faqData"],
      mapping: {
        defaultData: accordionData,
        longTextData: accordionLongTextData,
        faqData: faqContentData,
      },
    },
    id: { control: false },
    isDefaultOpen: { table: { defaultValue: { summary: false } } },
    isAlwaysRendered: { table: { defaultValue: { summary: false } } },
    panelMaxHeight: { control: { type: "text" } },
  },
};

export default meta;
type Story = StoryObj<typeof Accordion>;

/**
 * Main Story for the Accordion component. This must contains the `args`
 * and `parameters` properties in this object.
 */
export const WithControls: Story = {
  args: {
    accordionData,
    id: "accordion-id",
    isDefaultOpen: false,
    isAlwaysRendered: false,
    panelMaxHeight: undefined,
  },
  parameters: {
    design: {
      type: "figma",
      url: "https://www.figma.com/file/qShodlfNCJHb8n03IFyApM/Master?node-id=10734%3A2520",
    },
    jest: "Accordion.test.tsx",
  },
};

// The following are additional Accordion example Stories.
export const FaqContent: Story = {
  render: () => <Accordion accordionData={faqContentData} />,
};
export const PanelMaxHeightExample: Story = {
  render: () => (
    <Accordion accordionData={accordionData} panelMaxHeight="100px" />
  ),
  name: "panelMaxHeight Example",
};
export const PanelMaxHeightExample2: Story = {
  render: () => (
    <Accordion accordionData={accordionLongTextData} panelMaxHeight="100px" />
  ),
  name: "panelMaxHeight Example with Long Text",
};

const onChange = (data) => {
  console.log(data);
};
const getAccordionData = (key): AccordionDataProps[] => [ ... ];

export const IsAlwaysRendered: Story = {
  render: () => (
    <VStack align="stretch" spacing="s">
      <Heading level="three">Accordion panel is removed when closed</Heading>
      <Accordion accordionData={getAccordionData(0)} />
      <Heading level="three">Accordion panel is always rendered</Heading>
      <Accordion accordionData={getAccordionData(1)} isAlwaysRendered />
    </VStack>
  ),
  name: "isAlwaysRendered",
};
```

### Accordion.mdx

```mdx
import {
  ArgTypes,
  Canvas,
  Controls,
  Description,
  Meta,
  Source,
} from "@storybook/blocks";

import * as AccordionStories from "./Accordion.stories";

<Meta of={AccordionStories} />

# Accordion

| Component Version | DS Version |
| ----------------- | ---------- |
| Added             | `0.1.0`    |
| Latest            | `1.5.0`    |

## Table of Contents

- [Overview](#overview)
- [Component Props](#component-props)
- [Accessibility](#accessibility)
- [FAQ Example](#faq-example)
- [Example with panelMaxHeight Prop](#example-with-panelmaxheight-prop)

## Overview

<Description of={AccordionStories} />

The `Accordion` component displays ....

<Source
  code={
`const accordionData = [
  {
    accordionType: "default",
    label: "Tom Nook",
    panel: (
      <Card
        imageProps={{
          alt: "Alt text",
          aspectRatio: "twoByOne",
          src: "https://play.nintendo.com/images/AC_Tom_FRYtwIN.17345b1513ac044897cfc243542899dce541e8dc.9afde10b.png",
        }}
        isCentered
        layout="row"
      >
        <CardHeading level="four" id="heading1">
          Tom Nook
        </CardHeading>
        <CardContent>
          Tom Nook, <b>known in Japan as Tanukichi</b>, is a fictional
          character in the Animal Crossing series who operates the
          village store.
        </CardContent>
      </Card>
    ),
  },
];
...

<Accordion accordionData={accordionData} />
`} language="tsx" />

## Component Props

<Canvas of={AccordionStories.WithControls} />

<ArgTypes of={AccordionStories.WithControls} />

## Accessibility

- Follows [U.S. Web Design System (USWDS)](https://designsystem.digital.gov/components/accordion/)
  guidelines:
  - Use the `button` HTML element for screenreaders and keyboards.
  - Use the `aria-expanded` attribute to indicate whether the `Accordion` is
    expanded (`true`) or collapsed (`false`).
  - Use the `aria-controls` attribute to associate the control with the panel.
- ...

Resources:
- [W3C WAI-Aria Practices - Accordion](https://www.w3.org/TR/wai-aria-practices-1.1/#accordion)
- ...

## FAQ Example

Building out FAQ-like accordions happens automatically when there are more than
one object in the array passed into the `accordionData` prop.

<Canvas of={AccordionStories.FaqContent} />

<Source
  code={
`export const faqContent: AccordionDataProps[] = [ ... ];

...

<Accordion accordionData={faqContent} />
`} language="tsx" />

## Examples with panelMaxHeight Prop

Example with image and text

<Canvas of={AccordionStories.PanelMaxHeightExample} />

Example with multiple paragraphs

<Canvas of={AccordionStories.PanelMaxHeightExample2} />

## Always Render the Accordion Content

By default, the content in an `Accordion` ....

<Canvas of={AccordionStories.IsAlwaysRendered} />
```