`grommet-theme-hpe v8` provides designers and developers greater alignment with HPE’s refreshed visual identity by introducing an updated set of design tokens that reflect the new base color palette and design language.

## Contents

* [Key benefits](#key-benefits)
* [Notable changes](#notable-changes)
  * [New semantic colors](#new-semantic-color)
    * [Data visualisations colors](#data-visualisations-colors)
    * [Status color update](#status-color-update)
    * [New semantic color](#new-semantic-color)
    * [New primary button treatment](#new-primary-button-treatment)
  * [New font face: Introducing Graphik](#new-font-face-introducing-graphik)
  * [New HPE icons](#hpe-icons)
  * [Removed colors](#removed-colors)
* [Upgrading to v8.x](#upgrading-to-v8x)


## Key benefits 

Complimenting HPE’s updated brand expression, **HPE Designs Tokens v2-Landmark** delivers a refined set of design tokens aligned with the new base color palette, typography, and updated design language.

This release ensures foundational styles - such as color, spacing, typography, and elevation - are consistent across all digital products and experiences. v8.x `grommet-theme-hpe` includes all v2-Landmark updates including component styling and semantic values to align with HPE brand.

### Brand-aligned color strategy

In line with updated brand guidelines, the primary color palette for both interactive and non-interactive elements is composed of greys and greens. These colors make up the majority of the interface, supporting a crisp, minimal aesthetic reinforcing clarity, consistency, and a modern visual identity across the design system.

<img width="450" height="60" alt="Primary palette colors of cool greys and HPE greens" src="https://github.com/user-attachments/assets/f6bd0aa9-79e2-45c7-9a92-ad93fa86fc04" />

<br />
<br />

**Example user interface with `grommet-theme-hpe v8.0.0` (v2-Landmark) theme applied**

<img width="608" height="477" alt="Dashboard hub with representative key metrics and quick access links." src="https://github.com/user-attachments/assets/a1c55c24-c6a1-4db2-ad20-674ce74feb3c" />

### Text, surfaces and borders
Text, icons and borders are use new cooler greys from the primary palette.

| Light mode | Dark mode |
| -- | -- |
|<img width="461" height="473" alt="Neutral - Light mode" src="https://github.com/user-attachments/assets/2a8df5d7-b19e-4c0d-beb5-16c5eaa1403a" />|<img width="461" height="473" alt="Example assets rendered with cool greys on dark background" src="https://github.com/user-attachments/assets/8bab4467-e278-4334-a908-467697d7ac75" />|

## Notable changes

### New semantic colors

#### Data visualisations colors
This theme introduces an improved data visualization palette, developed in collaboration with brand and product design teams. This updated set features more vibrant, brand-aligned colors that enhance clarity and usability across charts and visual components.

The new palette is designed to reduce visual conflict with status colors, making it easier to distinguish between data and system feedback. Overall, it brings a more cohesive and accessible visual experience to our products.

Data visualization colors include and should be applied in order from 0 to 7 to ensure adequate contrast ratios between adjacent data series:
| Old color token | New color token |
| --- | --- |
| `graph-0` | `dataVis-categorical-10` | 
| `graph-1` | `dataVis-categorical-20` | 
| `graph-2` | `dataVis-categorical-30` | 
| `graph-3` | `dataVis-categorical-40` | 
| `graph-4` | `dataVis-categorical-50` | 
| `graph-5` | `dataVis-categorical-60` | 
| `graph-6` | `dataVis-categorical-70` | 
| `graph-7` | `dataVis-categorical-80` | 

<img width="404" height="40" alt="Data visualization colors" src="https://github.com/user-attachments/assets/b6d02d09-4334-417d-94cb-fe317f062293" />

&nbsp;
Additionally, meters and charts include accessibility enhancements through built-in "dividers" providing clear delineation between data series.

<img width="387" height="172" alt="Example meter chart with data visualization colors applied" src="https://github.com/user-attachments/assets/d1c14deb-5a06-4d49-a8b4-468429181ea6" />

#### Status color update

Status colors, used to communicate key states such as success, warning, error, and information. The most notable change is the info status color, which now uses the new brand blue, ensuring consistency with the refreshed visual identity.

##### Status backgrounds

<img width="502" height="101" alt="Status row" src="https://github.com/user-attachments/assets/aa779812-24ed-4e27-82be-85366de91941" />

&nbsp;

<img width="502" height="293" alt="Notifications" src="https://github.com/user-attachments/assets/1f433172-4a6d-404d-9971-ce373c6ce523" />

#### New decorative color

- `decorative-cyan`
<img width="80" height="80" alt="New color Cyan" src="https://github.com/user-attachments/assets/4e9eec57-bed7-4347-a901-ae446319c6e7" />


#### New primary button treatment
The primary button now features dark tones from the updated neutral palette.

<img width="354" height="350" alt="Primary buttons showing all interactive states in light and dark modes" src="https://github.com/user-attachments/assets/c3e3b6eb-dfd2-49f0-9f5b-7a7702a9876b" />

-----------------------------------------

### New font face: Introducing Graphik

One of the most significant changes in the Landmark update is the introduction of a new typeface: HPE Graphik, which replaces MetricHPE as the primary font across the design system.

All design tokens and styles, headings and paragraph text, have been updated to include the new font, and are immediately available for use. The component library is also using these styles. This change ensures visual consistency and alignment with the refreshed brand identity.

<img width="316" height="286" alt="Headings" src="https://github.com/user-attachments/assets/5d88e081-2131-485c-aace-d58de25419fe" />


&nbsp;

<img width="434" height="162" alt="Paragraph" src="https://github.com/user-attachments/assets/666fe22a-9806-473f-afd0-5e845561733c" />


------------------------------------------

### HPE icons
`grommet-theme-hpe v8` (v2-Landmark) theme now features the newly introduced set of rounded HPE icons, enhancing visual consistency and modern appeal. To achieve v2-Landmark styling, users of `grommet-icons` should migrate to `@hpe-design/icons-grommet`. [Icon migration guide](https://github.com/grommet/hpe-design-system/wiki/Migrating-from-grommet%E2%80%90icons-to-@hpe%E2%80%90design%5Cicons%E2%80%90grommet)

<img width="256" height="64" alt="HPE Icons" src="https://github.com/user-attachments/assets/6a08daf8-5b2f-4298-82b4-b2b20668af83" />

## Removed colors
The following colors have been removed:

### Decorative colors
While likely less utilized by product designers, the new Landmark theme introduces a more streamlined palette for decorative colors. Since decorative colors are true-to-brand, several previously available options have been deprecated to maintain brand integrity. As a result, the following semantic colors have been removed.

- `decorative-red`
- `decorative-yellow`
- `decorative-orange`
- `decorative-teal`

### Substituting teal
Use `decorative-cyan` in place of `decorative-teal`.

### Substituting red
**If you used red as a critical status color you can use these tokens instead:**

`border-critical`
`icon-critical`
`text-critical`
`background-critical`
`foreground-critical`

<img width="353" height="528" alt="Critical" src="https://github.com/user-attachments/assets/05b63db3-dd0a-49d6-b8fc-c81feef41b82" />



### Substituting yellow & orange
If you used decorative yellow or orange as a warning color you can use these color tokens instead:

`border-warning`
`icon-warning`
`background-warning`
`foreground-warning`

<img width="363" height="320" alt="Warning" src="https://github.com/user-attachments/assets/d4c247a9-fcb5-433e-997f-6f76c30b6d87" />


### All other colors
For all other colors, please make sure to substitute the removed colors with another appropriate color from the decorative set that suits the use case.

<img width="338" height="528" alt="Decorative" src="https://github.com/user-attachments/assets/80580d1a-88e6-417c-9b98-c60028339afc" />

## Upgrading to v8.x

**Upgrade `grommet-theme-hpe`**
```bash
# NPM
npm install grommet-theme-hpe@8 --save

# Yarn
yarn upgrade grommet-theme-hpe@8

# Pnpm
pnpm update grommet-theme-hpe@8
```

**Upgrade to styled-components v6**

Ensure you are on v6 of styled-components. Support for v5 has been dropped in this version of the theme.

https://styled-components.com/docs/faqs#what-do-i-need-to-do-to-migrate-to-v6

**Update font face**
`grommet-theme-hpe` provide `font-face` declarations within the theme. If you use fonts supplied by the theme, no changes are required. All UI components will automatically consume the new HPE Graphik fonts. 

If you bundle or host font files, you will need to source them from [HPE Brand Central](https://brandcentral.hpe.com/brand-central/content/typography).


**Component styles**

No changes required. 🎉 All component styles are provided by `grommet-theme-hpe`. Avoid inline or prop based styles -- use of them will increase the work required to consume future theme versions.

**Audit any use of deprecated colors**

[Removed colors](#removed-colors)

