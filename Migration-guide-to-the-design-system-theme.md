Welcome to the Design-System theme Migration guide!

Thank you for choosing HPE design-system theme, the theme includes the latest and greatest from HPE Brand the Experience Design Studio.

In case you are planning an upgrade from an existing HPE theme to the design-system theme, the following should help achieve a smoother migration:

## Colors deprecation - <list all colors (new/old) >

## Forms

## FormField

Below are breaking style changes. These will automatically be applied upon adopting the new theme. No action needed.

- **Label**:
   - color: `text-strong`
   - weight: `500`
   - margin: `none`
- **Help, info, and error text**:
   - color: `text-strong`
   - margin: `none`
- **Content (container surrounding FormField input)**:
   - margin: `{ vertical: 'xsmall' }`
   - pad: `{ vertical: 'xsmall' }`
- **Border**:
   - default color: `border`
   - on error: `border-strong`
- **Error state**:
   - border color: `border-strong`
   - background color: `validation-critical`
- **Disabled state**:
   - background color: `undefined`
   - label color: `text-weak`
- **Focus state**:
   - border color: `border-strong`
   - teal focus outline around input

## Button

### Breaking changes
- **Default buttons** have no background color or border by default. Previous default buttons should now be changed to `secondary` buttons if `green` border is intended.
- **Primary buttons** use `green` as background fill instead of `brand`.
- **Active button styling:** 
    - All button types receive the same active styling which is a background fill of `background-contrast`. Previously, active buttons retained their `brand` colored border.
- **Disabled button styling:** 
    - Primary and secondary buttons types receive identical disabled styling— a border of `border-weak`, label color of `text-weak`, and opacity of 1.0.
    - Default buttons have no border, a label color of `text-weak`, and an opacity of 1.0.
    - Previously, buttons had a lowered opacity with no changes to the button's color.
- **Hover styling:** 
    - Border of the button expands inward as opposed to outwards.
- **Label color:** 
    - Default and secondary buttons use `text` as the label color.
    - To meet color contrast accessibility requirements, `primary` buttons use `text-strong` as the label color.

### Usage notes

All button styling will be applied automatically upon adopting the new version of the theme, but users should confirm that their usage of each button type aligns with the below described guidance.

- **Default buttons** should be the most frequently used button type.
- **Secondary buttons (new!):** The `secondary` prop did not exist at the time of grommet-theme-hpe 1.0.0. Secondary buttons have a `green` border by default and no background fill (reminiscent of the previous default button). `Secondary buttons` should be used alongside a primary button. When the primary button is the main call-to-action but additional options are needed, use a secondary button as a supporting option.
- **Primary buttons** should appear only once per page and serve as the primary call-to-action.

## RadioButton
1. When using RadioButtonGroup, gap between radio button options has been removed.

## Anchor component

## Tabs

