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

## More Text Styles

- If you use `font-family` to change to a font like `impact` and those are not on user's browser then a fallback will be displayed
- Common to see long stacks of fonts listed on projects
```html
body {
  font-family: system-ui, Roboto, Helvetica;
}
```
- Get fonts not installed on a user's computer from an online font library e.g., Google Fonts
- Copy snippet from those libraries and import
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="stylesheet">
```
- Alternatively at the top of CSS file
```html
@import url('https://fonts.googleapis.com/css2?family=Roboto&display=swap');
```
- Can also download fonts from the web and define a custom font using `@font-face` rule
```html
@font-face {
  font-family: my-cool-font;
  src: url(../fonts/the-font-file.woff);
}

h1 {
  font-family: my-cool-font, sans-serif;
}
```
- Use `letter-spacing` to adjust space between letters in a word
- Use `line-height` to adjust space between lines in wrapped text.
- Use `text-shadow` to add shadow around text in selected element
- Use `text-overflow` to truncate overflowing text with an ellipsis
```html
.overflowing {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```
