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

### CSS Values and Units

- [Source](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Values_and_units)
- 