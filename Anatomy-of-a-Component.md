If you navigate to `src/components/` and then into any of the component folders, you'll see that components are made up of the following:

1. **A `__snapshots__` folder.** Snapshot tests created automatically by Jest through the `--updateSnapshot` flag. For example, if they need to be updated, run `npm test -- --updateSnapshot`.
2. **A `.stories.mdx` file, a `.stories.tsx` file, or both in some cases.** These files shows off the component in [Storybook](http://storybook.js.org/), our component viewer. The primary file is the `[component-name].stories.mdx` file.
3. **A `.test.tsx` file.** This file contains Jest unit tests for the component.
4. **A `.tsx` file.** This is the main React component.
5. **A `.scss` file.** Some components may have SCSS only to override third-party component styles.

For the purposes of this documentation, we'll be walking through the [`Checkbox`](https://nypl.github.io/nypl-design-system/reservoir/v1/?path=/story/components-form-elements-checkbox--checkbox) component. Please note that what's in `development` may differ from the examples here.

<table>
    <thead>
        <tr>
            <th><code>Checkbox.stories.mdx</code></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
<pre><code>import { HStack } from "@chakra-ui/react";
import { ... } from "@storybook/addon-docs";
import { withDesign } from "storybook-addon-designs";
&#32;
import Checkbox from "./Checkbox";
import { onChangeDefault } from "./Checkbox";
import { getCategory } from "../../utils/componentCategories";
import DSProvider from "../../theme/provider";
&#32;
&#60;Meta
  title={getCategory("Checkbox")}
  component={Checkbox}
  decorators={[withDesign]}
  parameters={{
    design: {
      type: "figma",
      url:
        "https://www.figma.com/file/...",
    },
    jest: ["Checkbox.test.tsx"],
  }}
  argTypes={{
    className: { control: false },
    id: { control: false },
    // ...
  }}
/&#62;
&#32;
# Checkbox
&#32;
| Component Version | DS Version |
| ----------------- | ---------- |
| Added             | `0.1.0`    |
| Latest            | `1.0.0`    |
&#32;
## Table of Contents
&#32;
- [Overview](#overview)
- [Component Props](#component-props)
- [Accessibility](#accessibility)
- [Checked](#checked)
- [Indeterminate](#indeterminate)
- [Focused](#focused)
- [Errored](#errored)
- [Disabled](#disabled)
- [Helper Text](#helper-text)
- [Error Text](#error-text)
- [With JSX Element Label](#with-jsx-element-label)
&#32;
## Overview
&#32;
&#60;Description of={Checkbox} /&#62;
&#32;
&#60;Canvas withToolbar&#62;
  &#60;Story
    name="Checkbox"
    args={{
      className: undefined,
      helperText: "This is the helper text",
      id: "test_id",
      // ...
    }}
  &#62;
    {args => &#60;Checkbox {...args} /&#62;}
  &#60;/Story&#62;
&#60;/Canvas&#62;
&#32;
&#60;ArgsTable story="Checkbox" /&#62;
&#32;
## Accessibility
&#32;
The `Checkbox` component renders `<label>` and ...
&#32;
Resources:
&#32;
- [W3C WAI ARIA Checkbox Example](https://www.w3.org/TR/wai-aria-practices-1.1/examples/checkbox/checkbox-1/checkbox-1.html)
- ...
&#32;
## Checked
&#32;
Note that the `isChecked` property in this example is set to...
&#32;
&#60;Canvas&#62;
  &#60;DSProvider&#62;
    &#60;Checkbox
      id="isChecked"
      labelText="I am checked"
      isChecked value="1"
    /&#62;
  &#60;/DSProvider&#62;
&#60;/Canvas&#62;
&#32;
// More examples
</code></pre>
            </td>
            <td>
                <p>Story files are what allow us to see our React components in the <a href="https://nypl.github.io/nypl-design-system/reservoir/v1/?path=/story/components-form-elements-checkbox--checkbox">Storybook viewer</a>. Without this file, they don't appear in a way where other engineers can understand what they look like and how they function to a user.</p>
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
            </td>
        </tr>
    </tbody>
</table>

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
<pre><code>import * as React from "react";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { axe } from "jest-axe";
import renderer from "react-test-renderer";
import * as generateUUID from "../../helpers/generateUUID";
import Checkbox from "./Checkbox";
&#32;
describe("Checkbox Accessibility", () => {
  it("Passes axe accessibility test", async () => {
    const { container } = render(
      <Checkbox
        id="inputID"
        onChange={jest.fn()}
        labelText="Test Label"
        showLabel={false}
      />
    );
    expect(await axe(container)).toHaveNoViolations();
  });
});
&#32;
describe("Checkbox", () => {
  let changeHandler;
  let generateUUIDSpy;
&#32;
  beforeEach(() => {
    changeHandler = jest.fn();
    generateUUIDSpy = jest.spyOn(generateUUID, "default");
  });
&#32;
  it("Renders with a checkbox input and label", () => {
    render(<Checkbox id="inputID" labelText="Test Label" />);
    expect(screen.getByLabelText("Test Label")).toBeInTheDocument();
    expect(screen.getByRole("checkbox")).toBeInTheDocument();
  });
&#32;
  // more tests
&#32;
  it("Renders the UI snapshot correctly", () => {
    const primary = renderer
      .create(<Checkbox id="inputID" labelText="Test Label" />)
      .toJSON();
    const isInvalid = renderer
      .create(
        <Checkbox id="checkbox-invalid" labelText="Test Label" isInvalid />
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
            </td>
        </tr>
    </tbody>
</table>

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
<pre><code>import * as React from "react";
import {
  Box,
  Checkbox as ChakraCheckbox,
  Icon,
  useMultiStyleConfig,
} from "@chakra-ui/react";
&#32;
import HelperErrorText, {
  HelperErrorTextType,
} from "../HelperErrorText/HelperErrorText";
import generateUUID from "../../helpers/generateUUID";
&#32;
export interface CheckboxProps {
    // ...
    /** The checkbox's label. This will serve as the
     * text content for a `<label>` element if
     * `showlabel` is true, or an "aria-label" if
     * `showLabel` is false. */
    labelText: string;
    // ...
}
&#32;
const Checkbox = React.forwardRef&#60;HTMLInputElement, CheckboxProps&#62;(
  (props, ref?) => {
    const {
      className,
      invalidText,
      helperText,
      id = generateUUID(),
      isChecked,
      isDisabled = false,
      isIndeterminate = false,
      isInvalid = false,
      isRequired = false,
      labelText,
      name,
      showHelperInvalidText = true,
      showLabel = true,
      value,
    } = props;
&#32;
    const styles = useMultiStyleConfig("Checkbox", {});
    const footnote: HelperErrorTextType =
      isInvalid ? invalidText : helperText;
    const ariaAttributes = {};
    const onChange = props.onChange || onChangeDefault;
&#32;
    // ...
&#32;
    return (
      &#60;&#62;
        &#60;ChakraCheckbox
          id={id}
          className={className}
          name={name || "default"}
          isDisabled={isDisabled}
          isInvalid={isInvalid}
          isRequired={isRequired}
          isIndeterminate={isIndeterminate}
          ref={ref}
          value={value}
          {...(isChecked !== undefined
            ? {
                isChecked,
                onChange,
              }
            : {
                defaultIsChecked: false,
              })}
          icon={icon}
          __css={styles}
          {...attributes}
        &#62;
          {showLabel && labelText}
        &#60;/ChakraCheckbox&#62;
        {footnote && showHelperInvalidText && (
          &#60;Box __css={styles.helper}&#62;
            &#60;HelperErrorText
              id={`${id}-helperText`}
              isInvalid={isInvalid}
              text={footnote}
            /&#62;
          &#60;/Box&#62;
        )}
      &#60;/&#62;
    );
  }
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
            </td>
        </tr>
    </tbody>
</table>