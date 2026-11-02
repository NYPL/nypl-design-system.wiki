All Reservoir DS components are in the `src/components/` directory. Alongside the DS component are Storybook documentation and other components that include `AccessibilityGuide`, `Chakra`, `ComponentWrapper`, `DevelopmentGuide`, and `StyleGuide`. Generally, a DS component folder consists of the following:

1. **A `__snapshots__` folder**: Snapshot tests created **automatically** by Jest through the `--updateSnapshot` flag, e.g. `npm test -- --updateSnapshot`.
2. **A `.mdx` file**: This is the main file for a component's Storybook documentation page. The documentation includes the component version table, the table of contents, and other sections that describe the component and its features. The convention is to include little or no React code in this file besides the Storybook block components.
3. **A `.stories.tsx` file**: This is the main file for the React code for a component, its variants, and working examples. The convention is to create a `meta` object to describe the component and its props, and various high-level `Story` components to render in the `.mdx` file described above.
4. **A `.test.tsx` file**: This file contains Jest unit tests for the component.
5. **A `.tsx` file**: This is the main React component.
6. **A `[name]ChangelogData.ts` file**: This contains all the changes per release for the component.
7. **A `.scss` file**: Only true for components that need SCSS overrides for third-party component styles.

For the purposes of this documentation, we'll be walking through the [`Checkbox`](https://nypl.github.io/nypl-design-system/reservoir/v4/?path=/docs/components-form-elements-checkbox--docs) component. Please note that what's in `development` may differ from the examples here.

## .mdx file

<table>
    <thead>
        <tr>
            <th><code>Checkbox.mdx</code></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
<pre><code>import {
  ArgTypes,
  Canvas,
  Description,
  Meta,
} from "@storybook/addon-docs/blocks";
&#32;
import * as CheckboxStories from "./Checkbox.stories";
import Link from "../Link/Link";
import ComponentChangelogTable from "../../utils/ComponentChangelogTable";
import ComponentDocsHeader from "../../utils/components/ComponentDocsHeader";
import { changelogData } from "./checkboxChangelogData";
&#32;
&#60;Meta of={CheckboxStories} /&#62;
&#32;
# Checkbox
&#32;
&#60;ComponentDocsHeader
  category="Form elements"
  componentName="Checkbox"
  summary="Input element that allows a user to toggle between checked and not checked states."
  versionAdded="0.1.0"
  versionLatest="4.2.0"
/&#62;
&#32;
&#60;Canvas of={CheckboxStories.WithControls} /&#62;
&#32;
## Table of Contents
&#32;
- [Overview](#overview)
- [Component Props](#component-props)
- [Accessibility](#accessibility)
// ... other headings
&#32;
## Overview
&#32;
&#60;Description of={CheckboxStories} /&#62;
&#32;
The `Checkbox` component renders a checkbox input element.  ...
&#32;
## Component Props
&#32;
&#60;Canvas of={CheckboxStories.WithControls} /&#62;
&#32;
&#60;ArgsTable of={CheckboxStories.WithControls} /&#62;
&#32;
## Accessibility
&#32;
The `Checkbox` component renders `<label>` and ...
&#32;
Resources:
&#32;
- [W3C WAI ARIA Checkbox Example](https://www.w3.org...)
// ... more accessibility links
&#32;
## Checked
&#32;
Note that the `isChecked` property in this example is...
&#32;
&#60;Canvas& of={CheckboxStories.Checked} /&#62;
&#32;
// More examples
&#32;
## Changelog
&#32;
&#60;ComponentChangelogTable changelogData={changelogData} /&#62;
&#32;
</code></pre>
            </td>
            <td>
                <p>MDX Story files outline the DS component documentation page in the <a href="https://nypl.github.io/nypl-design-system/reservoir/v3/?path=/docs/components-form-elements-checkbox--docs">Storybook viewer</a>. Without this file, they don't appear in a way where other engineers can understand what they look like and how they function to a user.</p>
<p>This file uses the <code>.mdx</code> file extension for the ability to use JSX and React components in markdown files.</p>
<p>Storybook has great documentation if you've never used it before. <a href="https://storybook.js.org/">Check out their documentation here.</a></p>
<p>We use <a href="https://storybook.js.org/docs/react/essentials/controls">Controls</a> to show off component functionality.</p>
<p>When you're designing the Storybook experience for a component, ask yourself the following questions:
<ul>
<li>Do the available stories show off all the functionality of the component?</li>
<li>Will a developer understand how to use this component in their existing applications?</li>
<li>Does it look good as I resize my browser?</li>
<li>Do the available Controls accurately represent what is customizable about the component?</li>
</ul>
</p>
<p>Full <a href="https://github.com/NYPL/nypl-design-system/blob/development/src/components/Checkbox/Checkbox.mdx">Checkbox.mdx</a>  example</p>
            </td>
        </tr>
    </tbody>
</table>

## .stories.tsx file

<table>
    <thead>
        <tr>
            <th><code>Checkbox.stories.tsx</code></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
<pre><code>import { Box, HStack, VStack } from "@chakra-ui/react";
import Heading from "../Heading/Heading";
import type { Meta, StoryObj } from "@storybook/react";
&#32;
import Checkbox from "./Checkbox";
import { argsBooleanType } from "../../helpers/storybookUtils";
&#32;
const meta: Meta&#60;typeof Checkbox&#62; = {
  title: "Components/Form Elements/Checkbox",
  component: Checkbox,
  argTypes: {
    className: { control: false },
    helperText: { control: { type: "text" } },
    id: { control: false },
    invalidText: { control: { type: "text" } },
    isChecked: argsBooleanType(),
    isDisabled: argsBooleanType(),
    isIndeterminate: argsBooleanType(),
    isInvalid: argsBooleanType(),
    isRequired: argsBooleanType(),
    labelText: { control: { type: "text" } },
    name: { control: { type: "text" } },
    onChange: { control: false },
    showHelperInvalidText: argsBooleanType(true),
    showLabel: argsBooleanType(true),
    value: { control: { type: "text" } },
  },
};
&#32;
export default meta;
type Story = StoryObj&#60;typeof Checkbox&#62;;
&#32;
/**
 * Main Story for the Checkbox component. This must contains the `args`
 * and `parameters` properties in this object.
 */
export const WithControls: Story = {
  args: {
    className: undefined,
    helperText: "This is the helper text!",
    id: "checkbox_id",
    invalidText: "This is the error text :(",
    isChecked: undefined,
    isDisabled: false,
    isIndeterminate: false,
    isInvalid: false,
    isRequired: false,
    labelText: "Test Label",
    name: "test_name",
    onChange: undefined,
    showHelperInvalidText: true,
    showLabel: true,
    value: "1",
  },
  parameters: {
    design: {
      type: "figma",
      url: "https://www.figma.com/file/qShodlfNCJHb8n03IFyApM/Main?node-id=11895%3A658",
    },
    jest: ["Checkbox.test.tsx"],
  },
};
&#32;
// The following are additional Checkbox example Stories.
export const Checked: Story = {
  render: () => (
    &#60;Checkbox id="isChecked" labelText="I am checked" isChecked value="1" /&#62;
  ),
};
&#32;
// More examples
</code></pre>
            </td>
            <td><p>This file must contain the base `meta` object to define the component, its type, and the props. Once created, individual `Story`-typed components objects are created and exported so they can be declared in the `.mdx` file either through the `Canvas` or `ArgTypes` components.</p>
<p>Full <a href="https://github.com/NYPL/nypl-design-system/blob/development/src/components/Checkbox/Checkbox.stories.tsx">Checkbox.stories.tsx</a> example</p>
            </td>
        </tr>
    </tbody>
</table>

## .test.tsx file

<table>
    <thead>
        <tr>
            <th><code>Checkbox.test.tsx</code></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
<pre><code>import { Flex, Spacer } from "@chakra-ui/react";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { axe } from "jest-axe";
import * as React from "react";
import renderer from "react-test-renderer";
&#32;
import Checkbox from "./Checkbox";
&#32;
describe("Checkbox Accessibility", () => {
  it("passes axe accessibility test with string label", async () => {
    const { container } = render(
      &#60;Checkbox id="inputID" onChange={jest.fn()} labelText="Test Label" /&#62;
    );
    expect(await axe(container)).toHaveNoViolations();
  });
  // ...
});
&#32;
describe("Checkbox", () => {
  it("Renders with a checkbox input and label", () => {
    render(&#60;Checkbox id="inputID" labelText="Test Label" /&#62;);
    expect(screen.getByLabelText("Test Label")).toBeInTheDocument();
    expect(screen.getByRole("checkbox")).toBeInTheDocument();
  });
&#32;
  // more tests
&#32;
  it("Renders the UI snapshot correctly", () => {
    const primary = renderer
      .create(&#60;Checkbox id="inputID" labelText="Test Label" /&#62;)
      .toJSON();
    const isInvalid = renderer
      .create(
        &#60;Checkbox id="checkbox-invalid" labelText="Test Label" isInvalid /&#62;
      )
      .toJSON();
    // More snapshot variations
&#32;
    expect(primary).toMatchSnapshot();
    expect(isInvalid).toMatchSnapshot();
  });
});
</code></pre>
            </td>
            <td>
                <p>Unit tests describe how a component should act in different situations. We use <a href="https://jestjs.io/">Jest</> and <a href="https://testing-library.com/docs/react-testing-library/intro/">React Testing Library</a> to do this.</p>
                <p>Here are some good things to try and test for:
                <ul>
                    <li>Does the component error in certain situations? Make sure there's a test for that situation. Same goes for warnings.</li>
                    <li>Should it have certain properties in the browser? It's good to check that they're rendering as expected.</li>
                    <li>Does the UI change based on a user action? It's good to check that this is updating as expected.</li>
                </ul>
<p>Full <a href="https://github.com/NYPL/nypl-design-system/blob/development/src/components/Checkbox/Checkbox.test.tsx">Checkbox.test.tsx</a> example</p>
            </td>
        </tr>
    </tbody>
</table>

## .tsx file

<table>
    <thead>
        <tr>
            <th><code>Checkbox.tsx</code></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
<pre><code>import {
  chakra,
  ChakraComponent,
  Checkbox as ChakraCheckbox,
  Icon,
  useMultiStyleConfig,
} from "@chakra-ui/react";
import React, { forwardRef, InputHTMLAttributes } from "react";
&#32;
import ComponentWrapper from "../ComponentWrapper/ComponentWrapper";
import { HelperErrorTextType } from "../HelperErrorText/HelperErrorText";
import Icon from "../Icons/Icon";
import { getAriaAttrs } from "../../utils/utils";
import { useSafeId } from "../../hooks/useSafeId";
import { useCheckboxGroup } from "../CheckboxGroup/CheckboxGroupContext";
&#32;
interface CheckboxIconProps {
  // ...
}
&#32;
export interface CheckboxProps
  extends Pick<BoxProps, keyof ChakraProps>,
    CheckboxIconProps,
    Omit<InputHTMLAttributes<HTMLInputElement>, "color" | "height" | "width"> {
  /** Optional string to populate the HelperErrorText for standard state */
  helperText?: HelperErrorTextType;
  // ...
}
&#32;
export const Checkbox: ChakraComponent&#60;
  React.ForwardRefExoticComponent&#60;
    CheckboxProps & React.RefAttributes&#60;HTMLInputElement&#62;
  &#62;,
  CheckboxProps
&#62; = chakra(
  forwardRef&#60;HTMLInputElement, CheckboxProps&#62;((props, ref?) => {
    const {
      helperText,
      id,
      invalidText,
      isChecked,
      isDisabled = false,
      isIndeterminate = false,
      isInvalid = false,
      isRequired = false,
      labelText,
      name = "default",
      onChange,
      showHelperInvalidText = true,
      showLabel = true,
      value,
      ...rest
    } = props;
    const mainId = useSafeId(id);
    const styles = useMultiStyleConfig("Checkbox", {});
    const groupProps = useCheckboxGroup();
    const footnote = isInvalid ? invalidText : helperText;
    // Use Chakra's default indeterminate icon.
    const icon = !isIndeterminate ? <CheckboxIcon /> : undefined;
    const ariaAttributes = getAriaAttrs({
      footnote,
      id: mainId,
      labelText,
      name: "Checkbox",
      showLabel,
    });
&#32;
    return (
      <ComponentWrapper
        data-testid="ds-checkbox"
        helperText={helperText}
        helperTextStyles={styles.helperErrorText}
        id={mainId}
        invalidText={invalidText}
        isInvalid={isInvalid}
        showHelperInvalidText={showHelperInvalidText}
        {...rest}
      >
        <ChakraCheckbox
          icon={icon}
          id={mainId}
          isDisabled={groupProps?.isDisabled || isDisabled}
          isIndeterminate={isIndeterminate}
          isInvalid={groupProps?.isInvalid || isInvalid}
          isRequired={groupProps?.isRequired || isRequired}
          name={groupProps?.name || name}
          ref={ref}
          value={value}
          {...(isChecked !== undefined
            ? {
                isChecked,
                onChange,
              }
            : {
                defaultChecked: false,
              })}
          __css={styles.base}
          {...ariaAttributes}
        >
          {showLabel && labelText}
        </ChakraCheckbox>
      </ComponentWrapper>
    );
  })
);
&#32;
export default Checkbox;</code></pre>
            </td>
            <td>
                <p><a href="https://www.typescriptlang.org/">Typescript</a> is a superset of JavaScript—it's like writing JavaScript as you're used to, but with stricter rules. We use it in the Design System to enforce type safety.
                <p>Components should define the props they can receive. Here, we both define the props and their types, such as <code>string</code>, <code>boolean</code>, etc. If you want to know more about different <code>propTypes</code>, there's a <a href="https://github.com/typescript-cheatsheets/react/blob/cc2ec67e0b36b7e838df8f2a54b4cd84df6c78cd/README.md#useful-react-prop-type-examples">useful guide here</a>. The comments attached to each propType build out the table in the Docs tab of Storybook, and are used to build the controls panel underneath each story.</p>
                <p>Like with testing, this is a good place to think about a few things such as:
                <ul>
                    <li>Should the component error if it receives one prop but not the other? This is where you should throw it. (Same for warnings.)</li>
                    <li>Does the component naturally have a subcomponent (such as how a <code>SearchBar</code> has a <code>Button</code> in it)? Import it and use it—don't reinvent the wheel when other components that are already built are at your disposal.</li>
                    <li>Do the <a href="http://themetronome.co/">product requirements</a> specify a component needing <code>aria-*</code> attributes in certain scenarios and in a particular mapping? This is a good place to build those into the components if it makes sense.</li>
                </ul>
                </p>
<p>Full <a href="https://github.com/NYPL/nypl-design-system/blob/development/src/components/Checkbox/Checkbox.tsx">Checkbox.tsx</a> example</p>
            </td>
        </tr>
    </tbody>
</table>

## [name]ChangelogData.ts file

<table>
    <thead>
        <tr>
            <th><code>checkboxChangelogData.ts</code></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
<pre><code>/** This data is used to populate the ComponentChangelogTable component.
 *
 * date: string (when adding new entry during development, set value as "Prerelease")
 * version: string (when adding new entry during development, set value as "Prerelease")
 * type: "Bug Fix" | "New Feature" | "Update";
 * affects: array["Accessibility" | "Documentation" | "Functionality" | "Styles"];
 * notes: array (will render as a bulleted list, add one array element for each list element)
 */
import { ChangelogData } from "../../utils/ComponentChangelogTable";
&#32;
export const changelogData: ChangelogData[] = [
  {
    date: "2026-06-09",
    version: "4.2.0",
    type: "Update",
    affects: ["Accessibility", "Functionality"],
    notes: [
      "Removed the default `aria-atomic` and `aria-live` attributes from the helper text div.",
    ],
  },
  // ...
];
</code></pre>
            </td>
            <td><p>This file contains an array of changelog data objects. Each object describes the type of changes per version for the component.</p>
                </p>
<p>Full <a href="https://github.com/NYPL/nypl-design-system/blob/development/src/components/Checkbox/checkboxChangelogData.ts">checkboxChangelogData.ts</a> example</p>
            </td>
        </tr>
    </tbody>
</table>