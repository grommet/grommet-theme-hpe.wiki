Welcome to the Design-System theme Migration guide!

Thank you for choosing HPE design-system theme, the theme includes the latest and greatest from HPE Brand the Experience Design Studio.

In case you are planning an upgrade from an existing HPE theme to the design-system theme, the following should help achieve a smoother migration:

## Colors deprecation - <list all colors (new/old) >

## Forms

## FormField

Below are breaking style changes. These will automatically be applied upon adopting the new theme. No action needed.

- **Label**:
   - color: `text-strong` (previously `text`)
   - weight: `500` (previously default font-weight)
   - margin: `none`
- **Help, info, and error text**:
   - color: `text-strong` (previously `text-xweak`)
   - margin: `none`
- **Content (container surrounding FormField input)**:
   - margin: `{ vertical: 'xsmall' }`
   - pad: `{ vertical: 'xsmall' }`
   - previously formField.content did not exist
- **Border**:
   - default color: `border`
   - on error: `border-strong`
- **Error state**:
   - border color: `border-strong` (previously `status-error`)
   - background color: `validation-critical` (previously no background color)
- **Disabled state**:
   - background color: `undefined` (previously grey background)
   - label color: `text-weak`
- **Focus state**:
   - border color: `border-strong` (previously `teal`)
   - teal focus outline around input (previously not present, only border color changed)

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

### Breaking changes

- **Text-decoration:**
   - Underline by default and on hover (previously, no underline by default or on hover)
- **Font-weight:**
   - Default font-weight (previously bold)

### Usage notes

Anchor is intended to be align closely with a conventional HTML anchor and be used within blocks of text. If no underline is desired, or the anchor is representing an action, use `Button` instead.

## Menu

- **Icon:**
   - color: `text-strong` (previously `control`)
- **Label:**
   - weight: `bold` (previously default font-weight)
- **Hover state of menu button:**
   - background color: `active-background` (previously no background color)
- **Menu button/item dimensions:**
   - padding: { horizontal: '12px', vertical: '6px' } (previously 12px all sides)
   - border-radius: 4px (previously 8px)

## Tabs

- **Tab** has pad small on all sides as opposed to just horizontal
- **Label:**
   - color: `text-strong` (previously `text-weak`)
   - weight: `bold` (previously default)
- **Border:**
   - bottom border expands to fill width of box not occupied by Tabs
- **Active state:**
   - background color: `background-contrast` (previously no background color)
   - label color: `text`
- **Hover state:**
   - background color: `background-contrast` (previously no background color)
   - border color: remains as `border`
   - label color: `text` (previously became darker)
- **Disabled state:**
   - label color: `text-weak`
   - border color: `border-weak`
   - Previously, opacity was affected instead of changing color

## TextInput

- **Value:**
   - weight: 400 (previously 500)
- **Padding:** {horizontal: 'small', vertical: 'xsmall' } (previously small on all sides)
- **Placeholder text:**
   - color: `text-weak` (previously was not being applied)
- **Disabled state:**
   - text color: `text-weak`
   - border color: `border-weak`
   - Previously, opacity was affected instead of changing color
- **Border:**
   - `border` color is now a defined color that is a darker grey than the previous border color
