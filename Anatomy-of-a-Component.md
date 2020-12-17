If you navigate to `src/components/` and then into any of the component folders, you'll see that components are made up of the following:

1. **A `.scss` file.** This styles the component.
2. **A `.stories` file.** This shows off the component in [Storybook](http://storybook.js.org/), our component viewer.
3. **A `.test.tsx` file.** This unit tests the component.
4. **A `.tsx` file.** This is the component.

Occasionally, you will see a folder that doesn't contain a `[component].tsx` file. This sometimes happens when it's determined that there isn't any logic a component needs beyond a simple `div`, but we still want to ship styles for it.

For the purposes of this documentation we'll be walking through the [`Checkbox`](https://nypl.github.io/nypl-design-system/storybook-static/?path=/story/checkbox--basic-checkbox) component. Please note that what's in `development` may differ from the examples here.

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
<pre><code>.checkbox {
    align-items: baseline;
    display: flex;
&#32;
    &__input {
        @include space-inline-xs;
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
            <th><code>Checkbox.stories.tsx</code></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
<pre><code>
import * as React from "react";
&#32;
import Checkbox, { CheckboxProps } from "./Checkbox";
import { Story } from "@storybook/react/types-6-0";
&#32;
export default {
    title: "Checkbox",
    component: Checkbox,
};
&#32;
const Template: Story<CheckboxProps> = (args) => <Checkbox {...args} />;
&#32;
export const BasicCheckbox = Template.bind({});
BasicCheckbox.args = {
    checkboxId: "checkbox",
    isSelected: false,
    labelOptions: {
        id: "label",
        labelContent: <>Label Text</>,
    },
    onChange: () => {},
};</code></pre>
            </td>
            <td>
                <p>Story files are what allow us to see our React components in the <a href="https://nypl.github.io/nypl-design-system/storybook-static/?path=/story/checkbox--basic-checkbox">Storybook viewer</a>. Without this file, they don't appear in a way where other engineers can understand what they look like and how they function to a user.</p>
<p>Like the component file itself, this also uses the <code>.tsx</code> file extension. You'll learn more about this in the <code>Checkbox.tsx</code> table below.</p>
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
import { stub } from "sinon";
import * as Enzyme from "enzyme";
import * as React from "react";
import * as Mocha from "mocha";
&#32;
import Checkbox from "./Checkbox";
&#32;
describe("Checkbox Test", () => {
    it("Renders Checkbox", () => {
        let callback = stub();
&#32;
        const container = Enzyme.mount(
            <Checkbox
                checkboxId="checkbox"
                labelOptions={{
                    id: "label",
                    labelContent: <>Label Text</>,
                }}
                onChange={callback}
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
import Label, { LabelOptions } from "../Label/Label";
&#32;
export interface CheckboxProps {
    ...
    /** Unique ID used by checkbox */
    checkboxId?: string;
    ...
}
&#32;
let Checkbox = React.forwardRef<HTMLInputElement, CheckboxProps>(
    (props, ref?) => {
        const {
            name,
            attributes,
            modifiers = [],
            className,
            blockName = "",
            checkboxId,
            labelOptions,
            isSelected = false,
            onChange,
        } = props;
&#32;
        const baseClass = "checkbox";
        return (
            &lt;div className={bem(baseClass, 
            modifiers, blockName, [className])}>
                &lt;input
                    id={checkboxId}
                    name={name}
                    className={bem("input", 
                      [], baseClass)}
                    onChange={onChange}
                    type="checkbox"
                    aria-checked={isSelected}
                    defaultChecked={isSelected}
                    ref={ref}
                    {...attributes}
                >&lt;/input>
                &lt;Label htmlFor={checkboxId} 
                  id={labelOptions.id}>
                    {labelOptions.labelContent}
                &lt;/Label>
            &lt;/div>
        );
    }
);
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

Still have questions? Want to improve this documentation? We're available on the <a href="https://app.slack.com/client/T025G613T/CLH9PL04E">#design-system</a> slack channel.
