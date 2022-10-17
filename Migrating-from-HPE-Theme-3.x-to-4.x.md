`grommet-theme-hpe v4.0.0` ships with all of the assets and styling needed to leverage and align with the latest brand updates that aim to make HPE experiences look, feel, and sound more bold, dynamic, human, and trusted.

## Notable enhancements

V4 provides the ability for turn-key implementation of HPE [distinctive brand assets](https://brandcentral.hpe.com/brand-central/content/distinctive-brand-assets). New brand ingredients such as [CTA buttons](https://brandcentral.hpe.com/brand-central/content/distinctive-brand-assets/always-ingredients#cta-button), [gradient colors](https://brandcentral.hpe.com/brand-central/content/distinctive-brand-assets/flexible-ingredients#c2-color-and-texture-style-2) and [textures](https://brandcentral.hpe.com/brand-central/content/distinctive-brand-assets/flexible-ingredients#c3-color-and-texture-style-3), and [dynamic typography](https://brandcentral.hpe.com/brand-central/content/distinctive-brand-assets/flexible-ingredients#t3-typography-style-3) are executed by a simple prop value:

### CTA buttons
```
<Button kind=”cta-primary” label=”Launch” … /> 
```
<img width="504" alt="launch-cta" src="https://user-images.githubusercontent.com/12522275/194670354-aff071e1-e21a-4c45-9ea1-bdd0a73eaf4b.png">

### Gradients and textures
```
<Box background=”datawave-multi-4” … /> 
```

<img width="566" alt="background" src="https://user-images.githubusercontent.com/12522275/194670362-78b7bae4-5135-4c63-a25c-cb0c7af59b71.png">

### Movement in type

```
<Box background={{ image: ‘purple-magenta-yellow’, clip: ‘text’, rotate: 90 }}  … >
  <Text weight=”bold” size=”xlarge” >Modernize</Text>
  <Text>edge to cloud</Text>
</Box> 
```
<img width="411" alt="gradient-type" src="https://user-images.githubusercontent.com/12522275/194670384-53a8eeb4-6ac9-42a0-ba15-0a029b597b1e.png">

## Upgrading to v4.x

To upgrade to grommet-theme-hpe v4, simply update your `package.json` to the latest version. There are no breaking changes in terms of functionality with this release.

If you’re using snapshot tests, there will be changes to those snapshots due to the following changes in styling:
* Changed CheckBox rounding from `2px` to `4px`.
* Changed FormField/input rounding from `4px` to `6px`.
* Changed button rounding to `6px` for sizes small and medium, `8px` for large, and `10px` for xlarge.
* Changed `primary` Button background to HPE green and `secondary` Button border to HPE green.
* Changed font-size of medium button to `19px` to meet contrast requirements of text on HPE green.
* Changed dark mode background, border, text, and validation colors. 

## Included Distinctive Brand Assets

### HPE Green

We wish to be known for our distinctive brand asset HPE Green. In order to incorporate this asset into the experiences we deliver, the green background of primary buttons and green border of secondary buttons will now use HPE green as opposed to the light and dark green variants.

Read [Brand Central HPE Green](https://brandcentral.hpe.com/brand-central/content/distinctive-brand-assets/always-ingredients#hpe-green) notes.

### NEW CTA primary and alternate buttons

CTA primary and alternate buttons provide an opportunity to make the HPE Element a distinctive and recognizable feature associated with key value delivered by HPE’s edge-to-cloud promise.

CTA buttons are not a replacement for primary action buttons. They have a distinct purpose and styling. For details on when to use one versus the other, read the [Design System guidance on CTA buttons vs primary action buttons](https://design-system.hpe.design/components/button#when-to-use-a-cta-button).

These button kinds can be implemented by applying `kind=”cta-primary”` or `kind=”cta-alternate”` to Button.

Read [Brand Central CTA button](https://brandcentral.hpe.com/brand-central/content/distinctive-brand-assets/always-ingredients#cta-button) notes.

<img width="282" alt="cta-buttons" src="https://user-images.githubusercontent.com/12522275/194670493-db281fed-12ff-4761-bcae-e852223c05bf.png">

### NEW background gradients and textures

All of the gradient, datawave, and light/shadow assets from [Brand Central’s distinctive assets](https://brandcentral.hpe.com/brand-central/content/distinctive-brand-assets/flexible-ingredients#c1-color-and-texture-style-1) can now be consumed directly from grommet-theme-hpe.

These assets may be seen commonly throughout marketing contexts and should be used more sparingly within platform. However, there are appropriate use cases, such as [Call to action cards](https://design-system.hpe.design/components/card/call-to-action-card), where the incorporation of bolder, vibrant elements like these can inspire and entice the user.

Read [Brand Central color and texture](https://brandcentral.hpe.com/brand-central/content/distinctive-brand-assets/flexible-ingredients#c1-color-and-texture-style-1) notes.

<img width="282" alt="pink, yellow, orange colored datawave slices" src="https://user-images.githubusercontent.com/12522275/194670543-8ab59d6a-4811-4175-82ec-33883e8913b8.png">

### Increased rounding on buttons and inputs

The use of rounded, soft corners helps convey that an element is interactive as well as creates a more human and approachable feeling.

Buttons will now use `6px` rounding for sizes small and medium, `8px` for large, and `10px` for xlarge compared to the previous `4px`, `6px`, and `8px` values respectively.

<img width="675" alt="button-sizes-rounding" src="https://user-images.githubusercontent.com/12522275/194670569-f21ba6c5-3dc9-4238-8f7b-f5e7cdbdd02c.png">

FormFields and inputs will also receive the `6px` rounding to align with button treatment. CheckBoxes will receive `4px` rounding to maintain the proportional difference in rounding that currently exists between CheckBoxes and other interactive elements.

<img width="422" alt="signup-form" src="https://user-images.githubusercontent.com/12522275/194670574-ba6ce77f-1581-414e-88dd-0deb77169ed1.png">

### NEW Dark mode palette

To better mirror the light mode experience, the dark mode colors have shifted to a more neutral palette.  All Grommet applications automatically support both light and dark modes.

Dark theme mode can be used in the product space for accessibility and low light situations. The v3 deep grey/blue color aligned with Brand's previous standards, but over the years we've found that it didn’t blend with operating system settings for dark modes, there were a lot of color conflicts with the cooler hue of the blueish text being blended with artwork or other interface components, and the text was quite muddy if you compare old to new. The change now aligns our light and dark themes to be more complimentary and increases accessibility. This also brings more seamless alignment with events, [hpe.com](http://hpe.com/), and other HPE experiences. The change allows us to more holistically blend our various elements with our palette of colors and content going forward.

NOTE: It will be quite apparent if your implementation has instances where HEX or custom color values were used instead of HPE theme color names. Clean those instances up so that you get the full advantage of the theme and your users get a clean, seamless experience.

To view an application in dark mode, apply `themeMode=”dark”` to the Grommet tag of the application:

```
<Grommet theme={hpe} themeMode=”dark”>
…
```

The [HPE Design System site](https://design-system.hpe.design/) is available in dark mode by using the theme toggle on the far right of the site header.

<img width="1660" alt="site-darkmode" src="https://user-images.githubusercontent.com/12522275/194670586-1d8dbcd8-3543-463d-91d5-df1724ad7980.png">
