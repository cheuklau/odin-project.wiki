## Introduction

### HTML Elements Reference 

- [Source](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)

#### Main root

- `<html>` = HTML doc root (root element)

#### Document Metadata

- Info about the page
- Styles, scripts, data to help software use and render the page
- `<base>` = base URL for all relative URLs in doc
- `<head>` = machine-readable info on doc
- `<link>` = relationships between doc and external resource e.g., CSS, site icons, etc
- `<meta>` = metadata that cannot be represented by other HTML meta-related elements
- `<style>` = style info for a doc e.g., CSS
- `<title>` = doc title

#### Sectioning Root

- `<body>` = content of HTML doc

#### Content Sectioning

- Allows you to organize content into logical pieces
- `<address>` - enclosed HTML provides contact info
- `<article>` - self-contained composition in a doc e.g., forum post, magazine article, etc
- `<aside>` - portion of doc indirectly related to main content
- `<footers>` - contains info about author, copyright, etc
- `<header>` - intro content e.g., logo, search form, etc
- `<h1>` to `<h6>` - levels of section headings
- `<main>` - dominant content of `body` of doc
- `<nav>` - section whose purpose is to provide nav links
- `<section>` - generic standalone section of doc

#### Text Content

- Organize blocks of content placed in `<body>`
- `<blockquote>` = encloses text in an extended quotation
- `<dd>` = description for `<dt>`
- `<div>` = generic container for flow content
- `<dl>` = description list
- `<dt>` = term in a description `<dl>` element
- `<figcaption>` = caption or legend for a `<figure>`
- `<figure>` = self-contained content with optional caption
- `<hr>` = thematic break between paragraph-level elements
- `<li>` = item in a list
- `<menu>` = semantic alternative to `<ul>`
- `<ol>` = ordered list
- `<p>` = paragraph
- `<pre>` = preformatted (monospaced) text
- `<ul>` = unordered list

#### Inline Text Semantics

- `<a>` = HTML element (anchor) with its `<href>` attribute creates a hyperlink to web pages, files, etc
- `<abbr>` = abbreviation or acroynm
- `<b>` = bold 
- `<bdi>` = treat text in isolation from surrounding text
- `<bdo>` = overrides current directionality of text
- `<br>` = line break
- `<cite>` = reference to a cited creative work
- `<code>` = short fragment of computer code
- `<data>` = links content with a machine-readable translation
- `<dfn>` = context of a definition phrase or sentence
- `<em>` = emphasis
- `<i>` = italics
- `<kbd>` = span of inline text denoting user input
- `<mark>` = text marked or highlighted for reference
- `<q>` = short inline quotation
- `<rp>` = fallback parentheses for browsers that do not support `<ruby>`
- `<rt>` = Ruby text component of `<ruby>`
- `<ruby>` = annotations adjacent to base text for pronunciation of East Asian characters
- `<s>` = strikethrough
- `<samp>` = sample (or quoted) output typically monospaced
- `<small>` = small print e.g., copyright text
- `<span>` = generic inline container 
- `<strong>` = strong importance, typically rendered as bold
- `<sub>` = subscript
- `<sup>` = superscript
- `<time>` = represents specific period in time
- `<u>` = underline
- `<var>` = name of a variable in math or code context
- `<wbr>` = word break

#### Image and Multimedia

- `<area>` = area inside image map with clickable areas
- `<audio>` = embed sound content
- `<img>` = embed an image
- `<map>` = used with `<area>` to define image map
- `<track>` = child of media elements 
- `<video>` = embed a media player supporting video playback

#### Embedded Content

- `<embed>` = embeds external content
- `<iframe>` = nested browsing context
- `<object>` = external resource
- `<picture>` = zero or more `<source>` elements and one `<img>` to offer alternatives of an image
- `<portal>` = embeds another HTML page into current one
- `<source>` = multiple media resources

#### SVG and MathML

- `<svg>` = defines a new coordinate system and viewport
- `<math>` = top-level element in MathML

#### Scripting

- Creates dynamic content and web applications
- `<canvas>` = element with canvas scripting API 
- `<noscript>` = section of HTML to be inserted if a script type on the page is unsupported
- `<script>` = embed executable code or data

#### Demarcating Edits

- `<del>` = range of text that has been deleted from a document
- `<ins>` = range of text that has been added to a document

#### Table Content

- `<caption>` = column within a table used for defining common semantics on all common cells
- `<col>` = group of columns in a table
- `<colgroup>` = tabular data
- `<table>` = encapsulates set of table rows
- `<td>` = cell of a table that contains data
- `<tfoot>` = set of rows summarizing columns of the table
- `<th>` = cell as header of a group of table cells
- `<thead>` = head of columns
- `<tr>` = a row of cells in a table

#### Forms

- `<button>` = interactive element activate by a user with a mouse, keyboard, finger, voice command etc
- `<datalist>` = set of `option` that represent permissible options available to choose from
- `<fieldset>` = group several controls as well as `label`
- `<form>` = interactive controls for submitting information
- `<input>` = create interactive controls for web-based forms in order to accept data from a user
- `<label>` = caption for an item in a user interface
- `<legend>` = caption for content of `fieldset`
- `<meter>` = scalar value within a known range of fractional value
- `<optgroup>` = creates a grouping of options within `select`
- `<option>` = item contained in `select`, `optgroup` or `datalist`
- `<output>` = site or app can inject results of a calculation
- `<progress>` = indicator showing progress of a task
- `<select>` = control that provides a menu of options
- `<textarea>` = multiline plain-text editing control for users to enter a sizeable amount of free-form text

#### Interactive Elements

- `<details>` = disclosure widget in which information is visible only when the widget is toggled to an open state
- `<dialog>` = dialog box or other interactive component
- `<summary>` = specifies a summary for `details`

#### Web Components

- `<slot>` = placeholder inside web component that you can fill with your own markup
- `<template>` = holds HTML that is not to be rendered immediately when a page is loaded

### CSS Cheat Sheet

- [Source](https://websitesetup.org/wp-content/uploads/2019/11/wsu-css-cheat-sheet-gdocs.pdf)

#### Backgrounds

- `background`
- `background-image`
- `background-position`
- `background-size`
- `background-repeat`
- `background-attachment`
- `background-origin`
- `background-clip`
- `background-color`

#### Border

- `border`
- `border-width`
- `border-style`
- `border-color`
- `border-bottom`
- `border-left`
- `border-left-style`
- `border-right-color`
- `border-right-width`
- `border-top-width`
- `border-break`
- `border-bottom-color`
- `border-bottom-style`
- `border-left-color`
- `border-left-width`
- `border-right-style`
- `border-top`
- `border-top-color`
- `border-top-style`
- `box-shadow`
- `border-collapse`
- `border-image`
- `border-right`
- `border-radius`
- `border-top-right-radius`
- `border-bottom-right-radius`
- `border-bottom-left-radius`

#### Box Model

- `float`
- `height`
- `max-height`
- `max-width`
- `min-height`
- `width`
- `margin`
- `margin-bottom`
- `margin-left`
- `margin-right`
- `margin-top`
- `padding`
- `padding-bottom`
- `padding-left`
- `padding-right`
- `padding-top`
- `display`
- `overflow`
- `overflow-style`
- `overflow-x`
- `visibility`
- `clear`

#### Font

- `font`
- `font-size-adjust`
- `font-family`
- `font-style`
- `font-variant`
- `font-size`
- `font-weight`

#### Text

- `direction`
- `hanging-punctuation`
- `letter-spacing`
- `text-outline`
- `unicode-bidi`
- `white-space`
- `white-space-collapse`
- `punctuation-trim`
- `text-align
- `text-align-last`
- `text-decoration`
- `text-shadow`
- `word-break`
- `word-wrap`
- `text-emphasis`
- `text-indent`
- `text-justify`
- `text-transform`
- `text-wrap`
- `word-spacing`

#### Column

- `column-count`
- `column-fill`
- `column-gap`
- `column-rule`
- `column-rule-style`
- `columns`
- `column-rule-width`
- `column-span`
- `column-width`

#### Colors

- `color`
- `opacity`

#### Table

- `border-collapse`
- `empty-cells`
- `border-spacing`
- `table-layout`
- `caption-style`

#### Speech

- `cue`
- `cue-before`
- `mark`
- `mark-before`
- `mark-after`
- `voice-pitch-range`
- `voice-stress`
- `voice-volume`
- `cue-after`
- `pause`
- `pause-before`
- `phonemes`
- `voice-duration`
- `voice-family`
- `voice-rate`
- `voice-pitch`
- `caption-side`
- `rest`
- `rest-before`
- `rest-after`
- `speak`

#### List and Markers

- `list-style`
- `list-style-image`
- `list-style-type`
- `marker-offset`

#### Animations

- `animations`
- `animation-name`
- `animation-duration`
- `animation-timing-function`
- `animation-delay`
- `animation-iteration-count`
- `animation-direction`
- `animation-play-state`
- `rotation`

#### Transitions

- `transitions`
- `transitions-delay`
- `transitions-duration`
- `transitions-property`
- `transition-timing-function`

#### UI

- `appearance`
- `cursor`
- `icon`
- `nav-index`
- `nav-up`
- `nav-right`
- `nav-down`
- `nav-left`
- `resize`

#### Outline

- `outline`
- `outline-offset`
- `outline-style`
- `outline-width`

#### 2D/3D Transform

- `backface-visibility`
- `perspective`
- `perspective-origin`
- `transform`
- `transform-origin`
- `transform-style`

#### Generated Content

- `bookmark-label`
- `bookmark-level`
- `bookmark-target`
- `border-length`
- `content`
- `counter-reset`
- `crop`
- `display`
- `float-offset`
- `hyphenate-after`
- `counter-increment`
- `hyphenate-lines`
- `hyphenate-resource`
- `hyphens`
- `image-resolution`
- `hyphenate-before`
- `hyphenate-character`
- `marks`
- `move-to`
- `page-policy`
- `quotes`
- `string-set`
- `text-replace`

#### Line Box

- `adjustment-adjust`
- `alignment-baseline`
- `baseline-shift`
- `dominant-baseline`
- `drop-initial-after-align`
- `drop-initial-after-adjust`
- `drop-initial-before-align`
- `drop-initial-before-adjust`
- `drop-initial-value`
- `drop-initial-size`
- `inline-box-align`
- `line-height`
- `line-stacking`
- `line-stacking-strategy`
- `line-stacking-ruby`
- `line-stacking-shift`
- `line-stacking`
- `text-height`
- `vertical-align`

#### Hyperlink

- `target`
- `target-name`
- `target-new`
- `target-position`

#### Positioning

- `bottom`
- `right`
- `clip`
- `top`
- `left`
- `z-index`
- `position`

#### Ruby

- `ruby-align`
- `ruby-overhang`
- `ruby-position`
- `ruby-span`

#### Paged Media

- `fit`
- `fit-position`
- `orphans`
- `image-orientation`
- `page`
- `page-break-after`
- `page-break-before`
- `page-break-inside`
- `size`
- `windows`