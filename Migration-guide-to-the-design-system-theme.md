Welcome to the Design-System theme Migration guide!

Thank you for choosing HPE design-system theme, the theme includes the latest and greatest from HPE Brand the Experience Design Studio.

In case you are planning an upgrade from an existing HPE theme to the design-system theme, the following should help achieve a smoother migration:

1. Colors deprecation - <list all colors (new/old) >

1. Forms and FormField
    1. Label, help, info, error, and placeholder text treatments
    1. Field state treatments
    1. Label, help, info, error, and input spacing

1. Buttons
<We should separate the breaking changes with the new features, and add descriptions like "previous default buttons will now need to be changed to secondary buttons" >
    1. **Default button** has no background color or border by default. It receives a hover treatment where the background fill is `active-background`. This differs from prior treatment where default buttons had a border of color `brand` by default with no background color. `Default buttons` should be the most frequently used button type.
    1. **Secondary buttons (new!):** The `secondary` prop did not exist at the time of grommet-theme-hpe 1.0.0. Secondary buttons have a `green` border by default and no background fill (reminiscent of the previous default button). `Secondary buttons` should be used alongside a primary button. When the primary button is the main call-to-action but additional options are needed, use a secondary button as a supporting option.
    1. **Primary buttons** should appear only once per page and serve as the primary call-to-action.
    1. **Active button styling:** all button types receive the same active styling which is a background fill of `active-background`. Previously, active buttons retained their `brand` colored border.
    1. **Disabled button styling:** Primary and secondary buttons types receive the same disabled styling— a border of `border-weak`, label color of `text-weak`, and opacity of 1.0. Default buttons have a label color of `text-weak`, no border, and an opacity of 1.0. Previously, buttons had a lowered opacity with no changes to the button's color.
    1. **Hover styling:** on hover, the border of the button expands inward. This is apparent on `secondary` buttons since they do not have a background fill. For `primary` buttons, this border change will not be perceivable since the background color of the button matches border. However, the cursor will continue to switch to a pointer for all button types to indicate that the element is clickable.
    1. **Label color:** For `default` and `secondary` buttons use `text` as the label color. To meet color contrast accessibility requirements, `primary` buttons use `text-strong` as the label color.

All button styling will be applied automatically, but users should confirm that their usage of each button type aligns with the above described guidance. For applications relying on buttons with a `green` border and no background fill, users will need to apply `secondary` to the button.

1. RadioButton
    1. When using RadioButtonGroup, gap between radio button options has been removed.

1. Anchor component

1. Tabs

