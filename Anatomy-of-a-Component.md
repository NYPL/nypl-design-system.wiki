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
            <td>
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
<pre><code>
import * as React from "react";
&#32;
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
&#32;
    it("Updates its check value based on the `isSelected` prop", () => {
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
&#32;
        // `false` by default.
        expect(container.find("input").prop("defaultChecked")).to.equal(false);
&#32;
        container.setProps({ isSelected: true });
        expect(container.find("input").prop("defaultChecked")).to.equal(true);
    });
&#32;
    it("Passes the ref to the input element", () => {
        const ref = React.createRef<HTMLInputElement>();
        let callback = stub();
        const container = Enzyme.mount(
            <Checkbox
                checkboxId="CheckboxID-attributes"
                labelOptions={{
                    id: "label",
                    labelContent: <>Label Text</>,
                }}
                onChange={callback}
                ref={ref}
            ></Checkbox>
        );
        expect(container.find("input").instance()).to.equal(ref.current);
    });
});</code></pre>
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

Typescript is a superset of JavaScript—it's like writing JavaScript as you're used to, but with stricter rules.
