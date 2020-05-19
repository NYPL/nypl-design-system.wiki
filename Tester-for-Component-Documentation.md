| Name              | Code                            | Storybook            |
|-------------------|---------------------------------| ---------------------|
| Button            | [Folder](https://github.com/NYPL/nypl-design-system/tree/development/src/react-components/src/components/01-atoms/Button)  | [Storybook](https://nypl.github.io/nypl-design-system/storybook/storybook-static/react/index.html?path=/story/button--button-filled-icon)

Buttons are used in our library for Calls To Action (CTAs). 
- On click, perform action on page.
- Buttons should use the button tag.
- Links to other pages are not buttons.
- Buttons must have accessible label through button text, aria-label, or aria-labelledby.
- Minimize the number of buttons per page and don't duplicate buttons that do the same thing.
- Buttons cannot have images of text.
- When not meaningful paired with visible text, icons are implemented as decorative.

There may be a case where visual info adds context to a button's text label. Consider adding this to the button's accessible label through an aria-label or aria-labelledby. This should be called out in the documentation of the molecule, organism, or template in which it appears.

## Primary Buttons
Primary buttons move the user forward.

<iframe style="border: none;" width="800" height="450" src="https://www.figma.com/embed?embed_host=share&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FqShodlfNCJHb8n03IFyApM%2FMaster%3Fnode-id%3D14972%253A0" allowfullscreen></iframe>

## Secondary Buttons
Secondary buttons move the user back.

<iframe style="border: none;" width="800" height="450" src="https://www.figma.com/embed?embed_host=share&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FqShodlfNCJHb8n03IFyApM%2FMaster%3Fnode-id%3D14972%253A143" allowfullscreen></iframe>
