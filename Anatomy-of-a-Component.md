If you navigate to `src/components/` and then into any of the component folders, you'll see that components are made up of the following:

1. **A `.scss` file.** This styles the component.
2. **A `.stories.mdx` file, a `.stories.tsx` file, or both in some cases.** These files shows off the component in [Storybook](http://storybook.js.org/), our component viewer.
3. **A `.test.tsx` file.** This file contains unit tests for the component.
4. **A `.tsx` file.** This is the component.
5. **A `*Types.tsx` file.** Some components export Typescript `enums` and `types` used for props.

Occasionally, you will see a folder that doesn't contain a `[component].tsx` file. This sometimes happens when it's determined that there isn't any logic a component needs beyond a simple `div` element, but we still want to ship styles for it.

For the purposes of this documentation, we'll be walking through the [`Checkbox`](https://nypl.github.io/nypl-design-system/storybook-static/?path=/story/form-elements-checkbox--checkbox) component. Please note that what's in `development` may differ from the examples here.

<table>
    <thead>
        <tr>
            <th><code>_Checkbox.scss</code></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td width="50%">
<pre><code>$checkbox-size: to-rem(22px);
$checkmark-color: $focus;
$checkmark-color-error: $error;
$checkmark-color-disabled: $gray-dark;
&#32;
.input {
  &__checkbox {
    -webkit-appearance: none;
    border: 2px solid $black;
    border-radius: 3px;
    display: inline-block;
    height: $checkbox-size;
    outline: none;
    position: relative;
    vertical-align: middle;
    width: $checkbox-size;
    // ...
  }
}</code></pre>
            </td>
            <td>
                <p>All components are written to be mobile-first. Our linter organizes properties alphabetically. As a general rule, you want components to be full-width, allowing them to flow into whatever size container they're given.</p>
                <p>Classnames are kept simple and are normally the name of the component.</p>
                <p>We use <a href="http://getbem.com/introduction/">BEM</a> to style blocks within a component. <br>We also use variables for spacing, typography, breakpoints, and colors.<br><a href="https://github.com/NYPL/nypl-design-system/tree/development/src/styles">Find those here.</a></p>
            </td>
        </tr>
    </tbody>
</table>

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
<pre><code>
import { .. } from "@storybook/addon-docs/blocks";
import { withDesign } from "storybook-addon-designs";
import { getCategory } from "../../utils/componentCategories";
import Checkbox from "./Checkbox";
import { onChangeDefault } from "./Checkbox";
&#32;
<Meta
  title={getCategory("Checkbox")}
  component={Checkbox}
  decorators={[withDesign]}
  parameters={{
    design: {
      type: "figma",
      url:
        "https://www.figma.com/file/qShodlfNCJHb8n03IFyApM/Main?node-id=11895%3A658",
    },
  }}
  argTypes={{
    onChange: { table: { disable: true } },
    checked: { table: { disable: true } },
  }}
/>
&#32;
# Checkbox
&#32;
<Description of={Checkbox} />
&#32;
This component renders a Checkbox button form element. See below for configuration information. Note that the `id` property, while optional, will cause an accessibility violation if none is present.
&#32;
<Preview withToolbar>
  <Story
    name="Checkbox"
    args={{
      labelText: "Test Label",
      showLabel: true,
      id: "test_id",
    }}
  >
    {args => <Checkbox {...args} />}
  </Story>
</Preview></code></pre>
            </td>
            <td>
                <p>Story files are what allow us to see our React components in the <a href="https://nypl.github.io/nypl-design-system/storybook-static/?path=/story/form-elements-checkbox--checkbox">Storybook viewer</a>. Without this file, they don't appear in a way where other engineers can understand what they look like and how they function to a user.</p>
<p>This file uses the <code>.mdx</code> file extension for the ability to use JSX and React components in markdown files.</p>
<p>Storybook has great documentation if you've never used it before. <a href="https://storybook.js.org/">Check out their documentation here.</a></p>
<p>We use <a href="https://storybook.js.org/docs/react/essentials/controls">Controls</a> to show off component functionality.</p>
<p>When you're designing the storybook experience for a component, ask yourself the following questions:
<ul>
<li>Do the available stories show off all the functionality of the component?</li>
<li>Will a developer understand how to use this component in their existing applications?</li>
<li>Does it look good as I resize my browser?</li>
<li>Do the available controls accurately represent what is customizable about the component?</li>
<li>Do I have controls that would be better to hide, as they're not relevant to the basics of illustrating how the component works? (BEM props are often representative of this.)</li>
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
import { expect } from "chai";
import { stub, spy } from "sinon";
import * as Enzyme from "enzyme";
import * as React from "react";
import generateUUID from "../../helpers/generateUUID";
&#32;
import Checkbox from "./Checkbox";
&#32;
describe("Checkbox Test", () => {
    it("Renders Checkbox", () => {
        let changeHandler = stub();
        let clickHander = stub();
        let generateUUIDSpy = spy(generateUUID);
&#32;
        const container = Enzyme.mount(
            <Checkbox
                id="inputID"
                attributes={{ onClick: clickHander }}
                onChange={changeHandler}
                labelText="Test Label"
                showLabel={false}
            />
        );
        expect(container.exists("#checkbox")).to.equal(true);
    });
...</code></pre>
            </td>
            <td>
                <p>Unit tests describe how a component should act in different situations. We use <a href="https://enzymejs.github.io/enzyme/">Enzyme</a> to do this.</p>
                <p>Here are some good things to try and test for:
                <ul>
                    <li>Does the component error in certain situations? Make sure there's a test for that situation. Same goes for warnings.</li>
                    <li>Should it have certain properties in the browser? It's good to check that they're rendering as expected.</li>
                    <li>Does a prop change based on a user action? It's good to check that this is updating as expected.</li>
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
import bem from "../../utils/bem";
import HelperErrorText from "../HelperErrorText/HelperErrorText";
import Label from "../Label/Label";
import generateUUID from "../../helpers/generateUUID";
&#32;
export interface CheckboxProps {
    ...
    /** The checkbox's label.  This will serve as the text content for a `<label>` element if `showlabel` is true, or an "aria-label" if `showLabel` is false. */
    labelText: string;
    ...
}
&#32;
const Checkbox = React.forwardRef<HTMLInputElement, CheckboxProps>(
  (props, ref?) => {
    const {
      checked,
      className,
      disabled,
      errored,
      errorText,
      helperText,
      id,
      labelText,
      name,
      showLabel,
      value,
    } = props;
&#32;
    const attributes = props.attributes || {};
    const modifiers = props.modifiers ? props.modifiers : [];
    const checkboxID = id || generateUUID();
    const onChange = props.onChange || onChangeDefault;
    const footnote = errored ? errorText : helperText;
&#32;
    if (!showLabel) {
      attributes["aria-label"] =
        labelText && footnote ? `${labelText} - ${footnote}` : labelText;
    } else {
      if (footnote) attributes["aria-describedby"] = `${checkboxID}-helperText`;
    }
    if (errored) {
      modifiers.push("error");
    }
&#32;
    return (
      <>
        <input
          {...(checked !== undefined
            ? {
                checked: checked,
                onChange: onChange,
              }
            : {
                defaultChecked: false,
              })}
          className={bem("checkbox", modifiers, "input", [className])}
          disabled={disabled}
          id={checkboxID}
          name={name || "default"}
          ref={ref}
          type="checkbox"
          value={value}
          {...attributes}
        />
        {labelText && showLabel && (
          <Label htmlFor={checkboxID}>{labelText}</Label>
        )}
        {footnote && showLabel && (
          <HelperErrorText isError={errored} id={id + `-helperText`}>
            {footnote}
          </HelperErrorText>
        )}
      </>
    );
  }
);
&#32;
Checkbox.displayName = "Checkbox";
&#32;
export default Checkbox;</code></pre>
            </td>
            <td>
                <p><a href="https://www.typescriptlang.org/">Typescript</a> is a superset of JavaScript—it's like writing JavaScript as you're used to, but with stricter rules. We use it in the design system to enforce type safety. The <a href="https://docs.google.com/document/d/1AAvpVZHlK9pkOSzNX20FQ1Ygcch2jjJaIrlh8rZ-esM/edit#heading=h.fprncae32umn">architecture doc</a> explains further, but here we'll go into some practicals for using it.</p>
                <p>Components should define the props they can receive. Here, we both define them and the acceptable types they can receive for that prop, such as <code>string</code>, <code>boolean</code>, etc. If you want to know more about different propTypes, there's a <a href="https://github.com/typescript-cheatsheets/react/blob/cc2ec67e0b36b7e838df8f2a54b4cd84df6c78cd/README.md#useful-react-prop-type-examples">useful guide here</a>. The comments attached to each propType build out the table in the Docs tab of Storybook, and are used to build the controls panel underneath each story.</p>
                <p>Components are built functionally with rare exception. This is because it is generally better for the library and better for the applications that consume it if state is housed in the application code instead of the react library. <code>Checkbox</code> here is built functionally, but you can also check out <code><a href="https://github.com/NYPL/nypl-design-system/blob/development/src/components/Card/Card.tsx#L23">Card</a></code>, <code><a href="https://github.com/NYPL/nypl-design-system/blob/development/src/components/Image/Image.tsx#L24">Image</a></code>, or <code><a href="https://github.com/NYPL/nypl-design-system/blob/development/src/components/List/List.tsx#L18">List</a></code> for more examples of functional components.</p>
                <p>Functional components just return the markup that make up the component. We have a helper function called <code>bem()</code> to create the long bem class names. Like with testing, this is a good place to think about a few things such as:
                <ul>
                    <li>Should the component error if it receives one prop but not the other? This is where you should throw it. (Same for warnings.)</li>
                    <li>Does the component naturally have a subcomponent (such as how a <code>SearchBar</code> has a <code>Button</code> in it)? Import it and use it—don't reinvent the wheel when other components that are already built are at your disposal.</li>
                    <li>Do the <a href="http://themetronome.co/">product requirements</a> specify a component needing <code>aria-</code> attributes in certain scenarios and in a particular mapping? This is a good place to build those into the components if it makes sense.</li>
                </ul>
                </p>
            </td>
        </tr>
    </tbody>
</table>