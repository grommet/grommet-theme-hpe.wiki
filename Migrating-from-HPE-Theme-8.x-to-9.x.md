

> **Draft for review. Not published.** Updated on 17 December 2026 against `grommet-theme-hpe@9.0.0-alpha.6`, which uses `hpe-design-tokens@3.0.0-alpha.13`. v9 is still in alpha, so details can change. Passages marked **Not settled yet** are waiting on a decision, and they are collected under Still to be decided. Remove this note, those passages and that section before publishing.

`grommet-theme-hpe` v9 brings surfaces to Grommet applications. Surfaces are the backgrounds a page is built from: the page itself, the containers on it, and anything that opens over it, such as a menu or a modal. v9 adds a color for each of those roles and uses them in its components. In light mode, this moves the look from a grey page with white containers to a white page with lightly toned containers.

v9 also changes how a page is spaced. The space above and below a page now comes from `Page`, where it used to come from `PageHeader`.

No color has been removed or renamed, the colors you use today keep their values, and no component props have changed. Three things need your attention:

- **A few components look different as soon as you upgrade**, because the theme now gives them a surface color. See What changes when you upgrade.
- **Pages are spaced differently as soon as you upgrade**, and the new spacing needs a newer Grommet. See Page spacing.
- **The page and container backgrounds in your own code should move to the surface colors.** You choose when. This is the part that changes how your application looks in light mode, and that change is intended. See Upgrading to v9.x.

There is also one detail for code that reads the theme object directly. See If you read the theme object directly.

For the complete list of changes, see the [release notes](https://github.com/grommet/grommet-theme-hpe/releases).

## Contents

- The surface colors
- What changes when you upgrade
- Upgrading to v9.x
    - Step 1: Install v9
    - Step 2: See what the upgrade changed
    - Step 3: Learn which color replaces which
    - Step 4: Let the codemod make the first pass
    - Step 5: Go through each screen
    - Step 6: Test in light and dark mode
- Common questions

## The surface colors

v9 adds four colors. Each is named for the job a background does, and that job is how you choose between them. They are the same colors designers use in Figma, so a design and its build name backgrounds the same way.

| Color | What it is for |
| --- | --- |
| `background-surface-base` | The page. Content and containers sit on it. |
| `background-surface-tone-1` | A container on the page or on a floating layer, such as a card, a panel or a grouped section. |
| `background-surface-tone-2` | A container inside a `background-surface-tone-1` container. |
| `background-surface-floating` | Anything that opens over the page: modals, drawers, menus, tooltips and toasts. |

The two tones take turns. A container uses the tone that the container behind it does not use: tone 1 on the page, tone 2 inside that, tone 1 again inside that, for as deep as your layout goes. The numbers are only labels. Tone 2 does not mean "second level", and neither tone is stronger than the other.

A floating layer starts the sequence again, so a card inside a modal uses tone 1, the same as a card on a page.

Some backgrounds are not surfaces and stay as they are: status backgrounds such as `background-critical`, accent backgrounds, and `background-contrast` for a small fill inside a component, such as a card footer or a table header band.

You may also notice `surface-10`, `surface-20` and `surface-30` among the theme's colors, and `--hpe-color-surface-10` and its neighbors in the CSS. They are internal values aliased by the four surface colors. Don't use them directly.

[Understanding surfaces](https://design-system.hpe.design/foundation/surfaces) explains the model. [Designing with surfaces](https://design-system.hpe.design/foundation/designing-with-surfaces) helps you decide whether content needs a container at all. For the value of each color in light and dark mode, see the [release notes](https://github.com/grommet/grommet-theme-hpe/releases).

## What changes when you upgrade

These changes arrive with the new version. You get them without editing any code.

| Component | Background in v8 | Background in v9 | Light mode | Dark mode |
| --- | --- | --- | --- | --- |
| Card | `background-front` | `background-surface-tone-1` | White becomes light grey | No change |
| Toast notifications | `background-front` | `background-surface-floating` | No change | Slightly darker |
| Toggle handle, and the tick in a selected CheckBox | `background-front` | `background-surface-floating` | No change | Slightly darker |
| Layer, Tip and Drop, including the drops of Menu, Select, SelectMultiple and Search | `background-floating` | `background-surface-floating` | No change | No change |
| Wizard | `background-back`, with `background-front` for the header, the step content and the footer | `background-surface-base`, with `background-surface-tone-1` for the header and the footer, and no fill behind the step content | The background becomes white, and the header and footer become light grey. The step content loses its panel | The step content loses its panel |

Layers, tips and drops move to the new floating color, which has the same value as the color they used before, so they look the same. The overlay behind a modal has not changed.

The theme's `background` color, which Grommet uses for the page when you don't set one, now points to `background-surface-base`. Its value is the same as before in both modes, so `<Grommet theme={hpe}>` and `<Box background="background">` look as they did.

### Check your cards first

In v8, a common light mode layout was a grey page, set with `background-back`, with white cards on it. In v9 a card is light grey by default, and that is the same grey as `background-back`. On a page that still sets `background-back`, the cards blend into the page after the upgrade.

That is the main reason to plan the migration below for the same release as the upgrade. Dark mode is not affected, and a card that sets its own `background` keeps it.

### Page spacing

In v8, the space at the top of a page came from `PageHeader`, and nothing added space at the bottom. In v9 that space comes from `Page`, so a page is spaced the same way whether or not it has a header.

| Where | v8 | v9 |
| --- | --- | --- |
| Top of the page, above the `PageHeader` | 48px | 32px |
| Between the `PageHeader` and the content below it | 24px | 48px |
| Bottom of the page | None | 96px |
| Between `PageContent` sections | None | 48px |

These are the sizes on screens wider than 768px. On narrower screens each one is half as big. The space at the sides of a page has not changed.

The new spacing needs Grommet 2.60.0 or later. See Step 1.

Check the places where you set this spacing yourself:

- `pad`** on **`Page`**.** It replaces the theme's padding, top and bottom together. If you added space at the bottom with `<Page pad={{ bottom: '3xlarge' }}>`, the same line now takes away the space at the top, and the header sits against the top of the page. Usually you can remove the prop, because `Page` now adds that space itself. For a page that should have no space above or below it, such as a full-screen map, use `<Page pad="none">`.
- `gap`** on **`PageContent`**.** It replaces the theme's 48px. `PageHeader` no longer adds 24px below itself, so with `gap="medium"` the space under the header goes from 48px to 24px.
- **Several things directly inside a **`PageContent`**.** With no `gap`, they are now 48px apart, where v8 put no space between them. If they belong together, wrap them in a `Box`, or set a smaller `gap`.
- **Space you added at the bottom another way**, such as padding on the last `Box`. It now comes on top of the 96px from `Page`.
- **A **`PageHeader`** outside a **`Page`, in a `Layer` for example. It no longer brings its own space, so add padding to whatever contains it.

### If you read the theme object directly

Most applications pass color names to components and never need this. It matters only if your code looks inside the theme.

In v8, `theme.global.colors.background` was an object with `light` and `dark` values. In v9 it is the name `'background-surface-base'`, so `theme.global.colors.background.light` is `undefined`.

```jsx
// Before
const pageColor = theme.global.colors.background.light;

// After
const pageColor = theme.global.colors['background-surface-base'].light;
```

To get the color for the current mode, `normalizeColor('background', theme)` from `grommet/utils` works in both versions.

## Upgrading to v9.x

### Step 1: Install v9

If you are not on the latest 8.x yet, move to it first. Then the only differences you see next are the ones v9 makes.

| Package manager | Command |
| --- | --- |
| npm | `npm install grommet-theme-hpe@9` |
| Yarn | `yarn upgrade grommet-theme-hpe@9` |
| pnpm | `pnpm update grommet-theme-hpe@9` |

v9 needs Grommet 2.60.0 or later, React 16.13.1 or later, and styled-components 6. Only the Grommet requirement is new: 8.3 needed 2.59.0. Upgrade Grommet in the same change as the theme. With an older Grommet, `Page` adds no space above or below the page, and `PageHeader` no longer adds any either, so the header ends up against the top of the page.

The theme brings in `hpe-design-tokens` v3 by itself. If your application also lists `hpe-design-tokens` in its own `package.json`, move that to v3 in the same change, so that your code and the theme read the same design tokens.

> **Not settled yet:** 9.0.0 is not published. Until it is, the prerelease is on the `alpha` tag (`npm install --save-exact grommet-theme-hpe@alpha`) and is not meant for production. The requirements above are those of `9.0.0-alpha.6` and need confirming at release.

### Step 2: See what the upgrade changed

Run your application and look at it in light and dark mode before you edit anything. That shows you what the upgrade alone has changed. The places to look:

- Cards in light mode, above all on pages that set `background-back`.
- Toast notifications and toggles in dark mode.
- Any Wizard, in both modes.
- Pages built with `Page`, `PageContent` and `PageHeader`: the space at the top, under the header, between sections and at the bottom.
- Anything that reads `theme.global.colors.background` directly.

If you have visual regression tests, expect them to report differences in these places.

### Step 3: Learn which color replaces which

Now for the backgrounds you set yourself. Start from what each element is, then replace the color it uses today.

| What the element is | The color it probably uses today | Change it to |
| --- | --- | --- |
| The page | `background-back` | `background-surface-base`. Often you can remove the prop, because the theme already supplies this color. |
| A container on the page, or on a floating layer | `background-front` | `background-surface-tone-1`. On a `Card`, remove the prop, because this is now the default. |
| A container inside another container | `background-front`, `background-back` or `background-contrast` | The tone that its parent does not use. |
| Something that opens over the page | `background-floating` or `background-front` | `background-surface-floating` |

**Choose by what the element is, and expect its color to change.** `background-back` and `background-surface-base` are both "the page", but in light mode one is grey and the other is white. That difference is the new look.

It can be tempting to keep today's appearance by matching colors: the grey page to the grey tone, the white card to the white tone. Please don't. Your page would then be using a container color, and components that choose their own surface, such as Card, would no longer stand out from it.

Dark mode is quieter. There, the page, a container on the page and a floating element each already have the value of the surface color that replaces them, so those three changes are invisible. Nested containers can still change, because they now take turns between the two tones. The change is still worth making in dark mode. The surface colors are the ones the theme's own components use, so your backgrounds stay in step with them if the values are adjusted later.

Two colors to leave alone unless you are sure:

- `background-default` is not part of this migration. It keeps its value and is not a surface. Where it is doing the job of a page or a container, give it the surface color for that job. Anywhere else, leave it.
- `background-contrast` is still the color for a small fill inside a component. Only change it where the element is really a container in its own right, as in the nested example under Step 5.

### Step 4: Let the codemod make the first pass

A codemod can do the mechanical part for you. It rewrites the earlier colors in `background` props, and it writes a report of what it changed and what it left for you to decide.

Run it after Step 1. The codemod checks which theme your application has, and it won't apply its changes while that theme is earlier than v9, because the surface colors don't exist there. A scan works with any version and only reports:

```bash
npx hpe-design-system-codemods migrate-theme-v8-to-v9-surfaces src/ --scan
```

The [surface codemod guide](https://github.com/grommet/hpe-design-system/blob/master/packages/codemods/migration_guides/MIGRATE_THEME_V8_TO_V9_SURFACES.md) covers previewing and applying the changes, the reports, and a prompt you can give to an AI assistant to review the result.

Treat what it does as a proposal. The codemod can't see your layout, so it gives `background-front` tone 1 wherever it finds it, and lists it in the report for you to check. The exceptions are `Layer` and `Drop`, which get the floating color. Two cases need correcting by hand: a nested container, which may need tone 2, and a floating element you built yourself, which needs `background-surface-floating`. It never removes a container or its padding.

The report opens with a list headed "Resolve first". These are the places where the codemod left `background-back` alone because it could not tell what the element is. Deal with them before you judge the result. In light mode `background-back` is the same grey as tone 1, so a container on top of one doesn't show until it is resolved.

> **Not settled yet:** The codemod was merged in [#6921](https://github.com/grommet/hpe-design-system/pull/6921), with fixes in [#6944](https://github.com/grommet/hpe-design-system/pull/6944), but has not been released. The published package, `hpe-design-system-codemods@0.2.1`, does not include it, so the command above does not work yet.

### Step 5: Go through each screen

Work through one screen at a time, and change the page and its containers together. A screen that is half migrated tends to look wrong in light mode: white containers on a white page, or grey cards on a grey page.

The examples below come from the design system's own migration of its documentation site and examples ([#6879](https://github.com/grommet/hpe-design-system/pull/6879), [#6881](https://github.com/grommet/hpe-design-system/pull/6881), [#6904](https://github.com/grommet/hpe-design-system/pull/6904) and [#6906](https://github.com/grommet/hpe-design-system/pull/6906)), simplified to show the change.

#### The page

Where a page or a full-width section sets `background-back`, remove it. The theme supplies the page color. If the codemod has turned it into `background-surface-base`, you can remove that too.

```jsx
// Before
<PageContent background={{ fill: 'horizontal', color: 'background-back' }}>

// After
<PageContent>
```

Where you do need to name the page color, use `background-surface-base`.

```jsx
// Before
<Grommet theme={hpe} background="background-back">

// After
<Grommet theme={hpe} background="background-surface-base">
```

If your page uses `background`, or sets no background at all, there is nothing to change. `background` now points to `background-surface-base`, and Grommet uses it for the page when you don't set one.

If the page background is set in one place for the whole application, changing it changes every screen at once. Plan the container changes for the same release, or set the new page background screen by screen while you work through them.

#### Containers and cards

A container that sits on the page takes tone 1.

```jsx
// Before
<Box background="background-front" pad="xlarge">

// After
<Box background="background-surface-tone-1" pad="xlarge">
```

A `Card` is tone 1 without being told, so remove a background that only repeated the old default. If the codemod has turned it into `background-surface-tone-1`, you can remove that too.

```jsx
// Before
<Card background="background-front">

// After
<Card>
```

#### Containers inside containers

A container inside a tone 1 container takes tone 2, and so on in turn.

```jsx
// Before: a highlighted block inside a card
<Box background="background-contrast" round="small" pad="small">

// After: the card is tone 1, so the block inside it is tone 2
<Box background="background-surface-tone-2" round="small" pad="small">
```

A card does not work this out for you. When a `Card` sits inside a tone 1 container, set the tone where you place it:

```jsx
<Card background="background-surface-tone-2">
```

> **Not settled yet:** Whether `Card` keeps tone 1 as a fixed default or picks its tone when nested is an open question on [#6259](https://github.com/grommet/hpe-design-system/issues/6259). The paragraph above describes `9.0.0-alpha.6`.

#### Floating elements

Layers, drops, menus, tips and toasts already use the floating color, so they need nothing from you. Change only the floating elements you built yourself, and any `Layer` where you set a background.

```jsx
// Before: search results that open over the page
<Box background="background-front" round="medium" gap="xsmall">

// After
<Box background="background-surface-floating" round="medium" gap="xsmall">
```

Inside a floating element the tones start again, so the first container in a modal takes tone 1.

A side navigation or a side panel is not floating. It takes up room in the layout and content sits beside it, so treat it as a container.

#### Containers you may not need any more

On a grey page, a white container was often the only way to make a table or a form stand out. On a white page, many of those containers have no job left. Tables, lists and short forms usually sit directly on the page now.

```jsx
// Before: a white pane so that the table stood out from the grey page
<Box background="background-front" pad="medium" round="xlarge" gap="small">
  <Heading level={2}>Devices</Heading>
  <DataTable columns={columns} data={devices} />
</Box>

// After: the table sits on the page
<Box gap="small">
  <Heading level={2}>Devices</Heading>
  <DataTable columns={columns} data={devices} />
</Box>
```

When you remove a container, also remove the rounding and the padding that only existed to inset it. [Designing with surfaces](https://design-system.hpe.design/foundation/designing-with-surfaces) has four questions that tell you when a container is still earning its place. If you are unsure, ask your designer.

#### Colors the codemod won't change

The codemod changes a color only where it is written in a `background` prop, including either side of a condition. It lists these in its report and leaves them for you to change:

- Constants and defaults, such as `const pageBackground = 'background-back'`.
- Colors passed to a function.
- Your own theme overrides. If you extend `hpe` and set a background for `card`, `layer`, `tip`, `notification` or `global.drop`, your value replaces the new default.

It can't find a color that isn't written as one of the earlier names, such as `#f7f7f7` used as a page background. Search for those by hand.

### Step 6: Test in light and dark mode

- Look at every migrated screen in both modes. Most of the difference shows in light mode.
- Open modals, drawers, menus and toasts, and check containers inside them.
- Check hover, selected and focus states on rows, list items and cards that sit on a toned container.
- Check narrow widths, where rows of cards become stacks.
- Update visual regression baselines once the screens look right. Differences in light mode are expected.

## Common questions

**Do I have to migrate my own backgrounds straight away?**

No. `background-back`, `background-front` and `background-floating` are still in the theme with the values they had in v8. They are not deprecated in v9, and no removal date has been set. Use the surface colors for new work, and move existing screens when it suits your release plan.

**Can I upgrade now and migrate later?**

Yes. The thing to manage is cards in light mode, because a grey page that has not been migrated hides them. To hold cards at their v8 color until you are ready, override the theme, and remove the override in the release where you migrate:

```jsx
import { deepMerge } from 'grommet/utils';
import { hpe } from 'grommet-theme-hpe';

const theme = deepMerge(hpe, {
  card: { container: { background: 'background-front' } },
});
```

The override applies to every card. If you migrate some screens while it is in place, set `background="background-surface-tone-1"` on the cards of those screens, or they will be white on a white page.

> **Not settled yet:** This override works with `9.0.0-alpha.6`. Whether the design system team wants to recommend it as the way to phase a migration has not been discussed.

**I use **`hpe-design-tokens` without Grommet. Where do I look?

See [Migrating from v2 to v3](https://design-system.hpe.design/design-tokens/versioning#migrating-from-v2-to-v3) in the design tokens documentation. The roles are the same. The token names are written with dots, for example `background.surface.base`, and in CSS they are custom properties such as `--hpe-color-background-surface-base`. The codemod in Step 4 is for Grommet applications. It does not read CSS or Tailwind classes.

**Where can I get help?**

Ask in `#hpe-design-system` on Slack, or open an issue in [grommet/hpe-design-system](https://github.com/grommet/hpe-design-system/issues).
