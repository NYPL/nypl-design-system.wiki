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