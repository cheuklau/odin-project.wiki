## Default Styles

- Browsers insert default CSS into every webpage
- Chrome's default HTML [stylesheet](https://chromium.googlesource.com/chromium/blink/+/refs/heads/main/Source/core/css/html.css)
- Many developers start projects with a CSS reset that undoes a browser's default
- [Meyer's reset](https://meyerweb.com/eric/tools/css/reset/)
- [Normalize.css](https://nicolasgallagher.com/about-normalize-css/)

## CSS Units

- Absolute units
  - `px` (pixel) should be only absolute unit used for web projects
  - `in` and `cm` used more for print setting
- Relative units
  - `1em` = `font-size` of an element
    - Example: If an element's `font-size: 16px` then setting its width to `4em` would make its width `64px`
  - `1rem` = `font-size` of the root element
    - We should always use `rem` to avoid confusion of changing element `font-size`
- Viewport units
  - `vh` and `vw` relate to size of viewport
    - Example: `1vh` is 1% of the viewport height and `vw` is 1% of the viewport width

## CSS Values and Units

- [Source](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Values_and_units)
- Numerics
  - `<integer>`
  - `<number>`
  - `<dimension>`
  - `<percentage>`
- Lengths
  - Absolute: `<cm>`, `<mm`>, `<in>`, etc
  - Relative: `<em>`, `<rem>`, `<vw>`, `<vh>`, etc
- Color
  - Keywords e.g., `green`, `blueviolet`
  - Hexadecimal RGB values e.g., `#128a7d`
  - RGB and RGBA values e.g., `rgb(2, 121, 139)`
- Images
  - `url()`, `linear-gradient()`
- Position
  - `top`, `left`, `bottom`, `right`, `center`
- Strings and Identifiers
  - Identifiers are not quoted e.g., `<color>` keywords like `red`
  - Strings are double-quoted
- Functions
  - Exist as property values
  - `rgb()`, `hsl()`, `url()`, etc
  
## CSS Units: em, rem, and px

- [Source](https://codyloyd.com/2021/css-units/)
- Use `rem` for font-sizes and `px` for everything else

## Fun with Viewport Units

- [Source](https://css-tricks.com/fun-viewport-units/)
- Viewport units
  - `vw`, `vh`, `vmin`, `vmax`
  - Used everywhere lengths are acceptable e.g., font sizes, positioning, margins, padding, shadows, borders, etc
- Responsive typography
  - Font sizes scale too quickly if we just use viewport units
  - Use `calc()` e.g., `calc(16px+0.5vw)` to set a minimum font size of `16px`
- Full-height layouts
  - Set `height: 100vh` on body 
- Sticky footers
  - Set `min-height: 100vh` on body for footer to stay in place
- Fluid aspect ratios
  - Constrain height-to-width ratio of an element e.g., for embedded content like videos
