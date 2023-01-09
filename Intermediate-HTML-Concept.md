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
