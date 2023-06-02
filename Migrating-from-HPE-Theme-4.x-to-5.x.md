The HPE brand is being refreshed. From updated buttons to refined typography, `grommet-theme-hpe` v5 supports HPE’s brand strategy by delivering the latest brand expression for HPE products.

The following guide summarizes [notable enhancements](#notable-enhancements), [steps to upgrade](#upgrading-to-v5x), and comprehensive [release notes](https://github.com/grommet/grommet-theme-hpe/releases/tag/v5.0.0).

Because the HPE brand is living and evolving, its expression changes over time. Consuming behaviors and styles directly from Grommet and the HPE theme allow for products to stay current, consistent, and accessible in a timely, pain-free manner. Thank you for using `grommet-theme-hpe` and accelerating HPE’s journey to one.


## Notable enhancements

### Refined typography, delivering a more modern and approachable experience
Reduced font-weights and modified grayscale colors deliver a more modern and approachable experience. Additionally, the use of a tighter, condensed type ramp is more economical, occupying less real-estate and making room for information-dense views.

### Less bold

Headings, data table header cells, name value pairs and other components that previously used “bold” now use font-weight 500 with color=”text-strong”.

Note: See [Upgrading to v5.x](#upgrading-to-v5x) for details on potential manual changes needed to align typographic instances with the latest brand direction.

### Modified grayscale

In addition to softening the font-weights, the color for “text-strong” (used for headings, table header cells, button labels, etc.) has stepped down from a pure black (#000000) to a dark gray (#444444) and “text” (used for paragraphs and other text elements) has been adjusted from #444444 to #6F6F6F.

### Tighter type ramp

To support more efficient use of screen real-estate for information dense tasks, the type ramp has been tightened. The default paragraph/text size (18px with 24px line-height) remains unchanged, but the step in sizes up and down has been reduced.

Lastly, heading sizing has also been reduced so use of `size=”small”` on headings is no longer necessary. Best practice recommendation is to avoid use of the `size` property; instead inherit sizing directly from the theme.

Note: See [Upgrading to v5.x](#upgrading-to-v5x) for details on potential manual changes needed to align typographic instances with the latest brand direction.

<img width="300" alt="Screen Shot 2023-02-15 at 3 26 34 PM" src="https://user-images.githubusercontent.com/12522275/226053417-5c2312ac-3c3c-4813-8b1a-c7d8acb6fc13.png">

<img width="900" alt="Screen Shot 2023-02-15 at 3 28 21 PM" src="https://user-images.githubusercontent.com/12522275/226053468-51e15664-8e7e-4b18-aaa3-d9cd8bcad59a.png">

<img width="500" alt="Screen Shot 2023-02-15 at 3 41 34 PM" src="https://user-images.githubusercontent.com/12522275/226053521-d5f75e17-6bfd-41c8-b9b1-3271ba8ee041.png">


## Updated Button treatment

### Rounding

To align with HPE Brand direction of rounding controls, all buttons now receive full rounding. The exception is toolbar buttons which will retain the existing `6px` rounding to retain parity with the inputs they are presented alongside.

<img width="1176" alt="Screen Shot 2023-03-02 at 3 33 44 PM" src="https://user-images.githubusercontent.com/12522275/226055414-e01e9267-07cc-43c4-8796-8b527e70be13.png">

### Interactive states

Primary buttons now receive a subtle gradient on hover.

<img width="150" alt="Screen Shot 2023-02-15 at 3 39 56 PM" src="https://user-images.githubusercontent.com/12522275/226054949-3cc600d3-451d-4d82-92c1-87806adf6938.png">

### Updated badge placement

In order to ensure a badge does not obscure identifying aspects of an icon, the placement of button badges has been updated to always align to the top-right corner of the button as opposed to overlapping with the icon itself. Certain icons have identifying information at the top-right corner of the icon, so this adjustment provides a better across-the-board experience for badging.

Some common use cases where you might notice changes to badge placement is in filtering and notification buttons. See screenshots below of how badges will now render.

  
<img width="453" alt="Screen Shot 2023-04-06 at 11 21 25 AM" src="https://user-images.githubusercontent.com/12522275/230462996-ac249e6f-8c86-4e78-95e2-7d1640c94214.png">



## Updated Anchor treatment

To align the use of HPE brand green with key interactions, anchor labels have been updated to use HPE brand green. To meet color contrast requirements for text color, small and medium (default) anchors receive “text-strong” treatment instead. For anchors with an icon, use HPE brand green (`color=”brand”`) on icons.

<img width="492" alt="Screen Shot 2023-03-08 at 2 01 22 PM (1)" src="https://user-images.githubusercontent.com/12522275/226055997-3910b7ad-ef64-48b6-bf2b-0cfa4c4a8503.png">


## Updated Tab treatment

The updated Tab treatment removes use of excessive borders and increases contrast of active tab from other tabs.

<img width="627" alt="tabs" src="https://user-images.githubusercontent.com/12522275/226055113-acf12a9f-ea07-48dc-a9b5-ee65e0db2939.png">


## NEW hpePop theme

`hpePop` is a new theme adding a bit of visual “pop” for experiences which need to dial up bold, dynamic, and optimistic brand attributes. It is optimized and intended for use in external facing websites such as dotCom and other marketing contexts.

This release scales up the typography to better support marketing experiences in readability and brand perception. HPE products/applications, which are task oriented and more information dense, will continue to use the base `hpe` theme.

As an example, the [HPE Design System site](https://design-system.hpe.design/) uses the “web type scale,” but the product examples it presents use the “product type scale.” Most experiences will solely use one or the other.

<img width="700" alt="hpemark-hpe" src="https://user-images.githubusercontent.com/12522275/226055594-417b07f4-4ddb-4883-82eb-ef1ac5ccd9c1.png">

## Upgrading to v5.x

To upgrade to grommet-theme-hpe v5, simply update your package.json to the latest version. There are no breaking changes in terms of functionality with this release. However, updates to your Content security policy may be needed to render the font files. See details related to [font files CDN changes](#font-files-cdn-changes).

In addition, your code may require some manual removal or adjustments to property overrides on typographic components to align with the latest from HPE Brand Central. See details below.

### Font files CDN changes

The CDN hosting the font files has been changed from that of previous versions. The motivation for this change was to use the font files distributed by brand and hosted on an HPE domain. This change ensures that there are no business unit specific font files.

Because the url of the CDN has changed, this may require updates to your Content-Security policy. Previously, the fonts were hosted under `https://d3hq6blov2iije.cloudfront.net/fonts/HPEXS-Metric-Fonts`. In v5, the fonts are hosted under `https://www.hpe.com/h41225/hfws-static/fonts/metric-hpe-web`.

### Headings

Previously, many designs called for “small” heading sizes to tighten up screen layouts. The revised type ramp in v5 reduces heading sizes and `size=”small”` is no longer needed or desired. Instead, to align with the revised heading sizes, ensure you do not have any `size` property overrides on Heading instances.

To quickly identify `size` property overrides that should be removed, use the following RegEx to search your code base.

```
// find
<Heading([^>]*?|\n)( )?size="([^"]+)"([^>]*?|\n)>

// replace
<Heading$1$4>
``` 

This will flag instances where a size property is overriding the theme values.

### Text

In order to align with the latest direction to limit use of “bold” font-weight, it’s necessary to update use of `weight=”bold”` on Text instances to `weight={500}`. To quickly identify `weight` property overrides that should be updated, use the following RegEx to search your code base. 

```
// Step 1

// find
<Text([^>]*?|\n)weight="bold"([^>]*?|\n)>

// replace
<Text$1weight={500}$2>

// Step 2

// find
<Text(?!([^>]*?|\n)color="text-strong"([^>]*?|\n))([^>]*?|\n)weight=\{500\}(?!([^>]*?|\n)color="text-strong"([^>]*?|\n))([^>]*?|\n)>

// replace
<Text$3weight={500} color="text-strong"$6>
```

This will flag instances where a weight of bold is applied.

### Icon sizing

This release decreases icon sizing to align with the font-size at that t-shirt size. For example, large icons will now have a `24px` height and width to align with the large text font-size of `24px`. 

This may cause changes to your layout, for example in instances where you may be using the “Stack” component with an icon. Our recommendation is to audit icon instances to ensure no layout adjustments are necessary.

For icons rendered in Buttons, Anchors, Notifications with no size overrides, there should not be any issues.

### Snapshot changes

If you’re using snapshot tests, there will be changes to those snapshots due to the styling changes in the mentioned components. For details on the specific value changes, see the [Release Notes](https://github.com/grommet/grommet-theme-hpe/releases/tag/v5.0.0).
