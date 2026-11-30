# Easy - Mixin Library

This Library is a collection of often used convenience functions, style shortcuts, best practices and local style resets.

## How to use
Include the Library in your central SCSS File:

```scss
// SCSS
@use "imx-easy-mixins/scss";
@forward "imx-easy-mixins/scss";

// SCSS with as prefix
@use "imx-easy-mixins/scss" as easy-*;
@forward "imx-easy-mixins/scss" as easy-*;
```

### Add global variables
The Easy Library will make use of a lot of variables in its mixins and functions.
You can either use the preset from the get go. Or you define your own values inside the @use/@forward import:

```scss
@forward "imx-easy-mixins/scss" as easy-* with (
  $easy-fonts: (
    display: Arial,
    copy: sans-serif,
  )
);
```

## List of Variables
Easy Variables is split into two groups:

#### $easy-breakpoints-media
Here we define our set of breakpoint variables that will be used in the breakpoints mixins.
This set is split into a min and a max group. You can define as much or less breakpoint areas as you like. The labels you choose here, will be used in the breakpoints mixins.
```scss
$easy-breakpoints-media: (
  min: (
    ty: -1px,
    sm: 600.1px,
    md: 800.1px,
    lg: 1300.1px
  ),
  max: (
    ty: 600px,
    sm: 800px,
    md: 1300px,
    lg: -1px
  )
)
```

#### $easy-breakpoints-container
This is the same as the media breakpoints. But this values will be used by the container breakpoints mixin instead.


#### $easy-fonts
Here you define your font families for display/title texts and copy texts:
```scss
$easy-fonts: (
  display: Arial,
  copy: sans-serif,
)
```

#### $easy-sizes
For the usage of the size mixins, you will use the values that are defined here.
Currently, we support to sets of variables:
##### typo:
will be used for size calculations that base on typo sizes (like font-size or line-height).
##### dimension:
used for all non typo sizes (like width and height), as well as for margins, gaps and paddings. 
```scss
$easy-sizes: (
  typo: (
    project: var(--easy-sizes-fontFactor, 2),
    brand: var(--easy-sizes-fontFactor, 2),
  ),
  dimension: (
    project: var(--easy-sizes-dimensionFactor, 5),
    brand: var(--easy-sizes-dimensionFactor, 5),
  )
)
```
In both groups we define a project and a brand value. The project value should be the same for all brands and is used to establish a common baseline for calculations.
The brand value is the calculation base of sizes from your Figma Variable set.

#### $easy-transition
The transition helper function will use the variables set here, to achieve a homogeneous animation style for transitions through a project or brand.
```scss
$easy-transition: (
  timing: var(--easy-transition-timing, 0.3s),
  easing: var(--easy-transition-easing, ease-in-out),
)
```

### CSSCustom Props
Those Variables can either be set in the import. Or you define CSSCustomProps that will then be used inside the Easy Library.
#### typo:
* --easy-font-display-family - your display text font family
* --easy-font-copy-family - your copy text font family

#### dimension:
* --easy-sizes-project-typo - project base factor for typo sizes
* --easy-sizes-brand-typo - brand factor for typo sizes
* --easy-sizes-project-dimension - project base factor for dimension sizes 
* --easy-sizes-brand-dimension - brand factor for dimension sizes

#### transition
* --easy-transition-timing - global timing value
* --easy-transition-easing - global easing value

## Anatomy of the Library
The Easy Library curates functions and mixins split by typical useCases:

### Border
Adds convenience mixins to set equal borders horizontal or vertical.
Will be forwarded with the border-* prefix.
```scss
.myElement {
  @include easy-border-vertical(10px black solid);
}
```

### Margin
Adds convenience mixins to set equal margins horizontal or vertical.
Will be forwarded with the margin-* prefix.
```scss
.myElement {
  @include easy-margin-vertical(10px);
}
```

### Padding
Adds convenience functions to set equal paddings horizontal or vertical.
Will be forwarded with the padding-* prefix.
```scss
.myElement {
  @include easy-padding-vertical(10px);
}
```

### Flex
Adds convenience mixins to set comman flex behaviors as a shorthand.
Will be forwarded with the flex-* prefix.
```scss
.myElement {
  // adds a block flexBox with flex-direction: column and a row-gap: 10px
  @include easy-flex-block-vertical(10px);
  
  // adds an inline flexBox with flex-direction: row-reversed and a column-gap: 10px
  @include easy-flex-inline-horizontal(10px, true);
}
```

### Breakpoints
Adds convenience mixins to define media/container queries with abstract breakpoint areas instead of actual numeric sizes.
The mixin takes to params for the start/min breakpoint area and the end/max breakpoint area.
Uses the $easy-breakpoints-media variable set.
Will be forwarded with the breakpoints-* prefix.
```scss
.myElement {
  // creates a media query that styles are included from ty to sm breakpoint group
  @include easy-breakpoints-media(ty, sm){}  
  
  // creates a container query inside the container-name containerName that styles are included from ty to sm breakpoint group
  @include easy-breakpoints-container(containerName, ty, sm){}
}
```

### Size
Adds functions that can be used to use more abstract size values derived from the figma designsystem that is based on base values and factor values.
You just provide the actual px value from your Figma Design. The function will then calculate it back to the shared factor of the project and then create a brand specific value with the brand factor in mind.
Will be forwarded with the size-* prefix.
```scss
.myElement {
  gap: easy-size-dimension(25);
  font-size: easy-size-typo(12);
}
```

### IsInSite
Adds mixins brand guard your styles by creating style queries that will look for specific values of he cssCustomProp --project-site
Will be forwarded with the isInSite-* prefix.
```scss
.myElement {
  // styles will only apply for brand_1 and brand_2
  @include easy-isInSite-whitelist(brand_1 brand_2) {
    // brand specific styles
  }
  
  // styles will apply for all but brand_1 and brand_2
  @include easy-isInSite-blacklist(brand_1 brand_2) {
    // brand specific styles
  }
}
```

### Grid
Adds a grid mixin you can use to fast create layout grids with one line of code.
Will be forwarded with no prefix.
```scss
.global-grid {
  @include easy-grid(1280, 1280, 1920px, 0, grid-item-lg, 12);
}
```

### Font Functions
In cooperation with the $easy-fonts variable set, we have the two font functions that will be used to define the textStyles of a project.
```scss
@mixin title-h1($fontWidth: 900, $fontStyle: normal) {
  font: easy-font-display($fontWidth, $fontStyle, var(--size-map-article-title-h1-fontsize), var(--size-map-article-title-h1-lineheight));
}

@mixin copy-default($fontWidth: 400, $fontStyle: normal) {
  font: easy-font-text($fontWidth, $fontStyle, var(--size-map-article-copy-default-fontsize), var(--size-map-article-copy-default-lineheight));
}
```


### Functions
#### ClampMe
This is a wrapper for the css clamp function. But other than the build in clamp, here you can define specific start and stop values. The clamp will calculate the growth to match the defined area perfect.
```scss
.myElement {
  font-size: easy-clampMe(10, 20, 360, 1920);
}
```

#### Rem
Convenience function to create rem values shorthanded.
```scss
.myElement {
  gap: easy-rem(10);
}
```

### Local CSS Resets
instead of reseting CSS useragent styles on a global level, we can reset elements localy when needed. This way we gain more control over the scale of css resets with fewer surprises. 
```scss
button: { @include easy-stripTheButton; }
ul: { @include easy-stripTheList; }
input: { @include easy-stripTheInput; }
```

### Helper
#### Figure
will set commonly used styles for figure elements that will also set styles for picture and img elements inside.
```scss
figure {
  @include easy-figure;
}
```
#### Transition
set multiple transitions with this onliner.
Will use the $easy-transition variable set.
```scss
.myElement {
  @include easy-transition(color opacity, 1s, ease-out);
}
```
#### ColorSwap
swaps the prefered-color-sheme. What should be dark will be light and vice versa.
```scss
.myElement {
  @include easy-colorSwap();
}
```

## The Less Library
As of current state, the Less Library is a legacy collection and only provides a fraction of the whole SCSS Library: