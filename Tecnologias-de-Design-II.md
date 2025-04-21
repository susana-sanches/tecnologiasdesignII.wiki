# HTML

HTML stands for Hyper Text Markup Language. <br>
HTML is the standard markup language for creating Web pages. <br>
HTML describes the structure of a Web page.

## Syntax

### Tag
In HTML, a tag is used to define elements on a webpage. It is enclosed within angle brackets `< >`. <br>
Tags can be used to define content, structure, and various other elements of a page. <br>
Each HTML tag typically consists of an opening tag, content, and a closing tag.<br>
[W3Schools' tag reference](https://www.w3schools.com/tags/default.asp)

### Element
The HTML element is everything from the start tag to the end tag: `<tagname> Content goes here... </tagname>` <br>
HTML elements can be nested (this means that elements can contain other elements).

### Attribute
All HTML elements can have attributes. <br>
Attributes provide additional information about elements. <br>
Attributes are always specified in the start tag. <br>
Attributes usually come in name/value pairs like: `name="value"`

## Semantics

There are two types of tags, semantic and non-semantic. <br>
A **non-semantic element** tells nothing about its content: `<div>` and `<span>`. <br>
A **semantic element** clearly defines its content: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`,`<img>`, etc. <br>

### Struture

`<header>` specifies a header for a document or section. [Read mode](https://www.w3schools.com/tags/tag_header.asp) <br>
`<nav>` defines navigation links. [Read more](https://www.w3schools.com/tags/tag_nav.asp) <br>
`<main>` specifies the main content of a document. [Read more](https://www.w3schools.com/tags/tag_main.asp)<br>
`<article>` defines independent, self-contained content. [Read more](https://www.w3schools.com/tags/tag_article.asp)<br>
`<section>` defines a section in a document. [Read more](https://www.w3schools.com/tags/tag_section.asp)<br>
`<aside>` defines content aside from the page content. [Read more](https://www.w3schools.com/tags/tag_aside.asp)<br>
`<footer>` defines a footer for a document or section. [Read more](https://www.w3schools.com/tags/tag_footer.asp)

### Text

`<p>` Defines a paragraph. It's used to wrap text in a block-level container.<br>
`<br>` Inserts a line break, moving the following content to the next line.<br>
`<h1>` to `<h6>` Define headings of different levels, from `<h1>` (largest/most important) to `<h6>` (smallest/least important). <br>
`<em>` Emphasizes text, typically displayed in italics, indicating the text should be stressed.<br>
`<strong>` Indicates strong emphasis, typically displayed in bold.<br>
`<pre>` Displays preformatted text, preserving whitespace and line breaks.<br>
`<code>` Represents inline code or programming syntax, often displayed in a monospaced font.<br>
`<blockquote>` Defines a block of text that is a quotation, usually indented. <br>
`<ol>` Defines an ordered (numbered) list.<br>
`<ul>` Defines an unordered (bulleted) list.<br>
`<li>` Defines a list item, used inside both `<ol>` and `<ul>` to create individual items in the list.

### Links
`<a>` Defines a hyperlink. Used to link to other pages, files, or locations.<br>
**Absolute Link** `<a href="https://www.example.com">`: A complete URL pointing to a resource on the web.<br>
**Relative Link** `<a href="about.html">`: A link that points to a file within the same website or directory, useful for navigating locally.

### Media
`<img>` Embeds an image into the webpage. It requires a src attribute to define the image source.<br>
`<video>` Embeds a video, allowing you to specify the video source with the src attribute and optional controls like play, pause, etc. <br>
`<audio>` Embeds an audio file, with attributes for controlling playback like `controls`, `src`, etc.

## Basic structure

All HTML documents must start with a document type declaration: `<!DOCTYPE html>`. <br>
The HTML document itself begins with `<html>` and ends with `</html>`. <br>
The visible part of the HTML document is between `<body>` and `</body>`.

````
<!DOCTYPE html>

<html>
  <head>
    <title>HTML Tutorial</title>
  </head>

  <body>
    <h1>This is a heading</h1>
    <p>This is a paragraph.</p>
 </body>
</html>
````

The `<!DOCTYPE html>` declaration defines that this document is an HTML5 document, and helps browsers to display web pages correctly. <br>
The `<html>` element is the root element of an HTML page. <br>
The `<head>` element contains meta information about the HTML page. <br>
The `<title>` element specifies a title for the HTML page (which is shown in the browser's title bar or in the page's tab). <br>
The `<body>` element defines the document's body, and is a container for all the visible contents, such as headings, paragraphs, images, hyperlinks, tables, lists, etc. <br>
The `<h1>` element defines a large heading. <br>
The `<p>` element defines a paragraph. <br>

# CSS

## Syntax
A CSS rule consists of the following elements:<br>
**Selector** (which elements to target)<br>
**Declaration** (what styles to apply)<br>
**Property** (style type)<br>
**Value** (style setting)

## Selectors
### Simple Selectors:
**Type** `p`: Targets HTML elements by their tag name. <br>
**Class** `.button`: Targets elements with a specific class attribute.<br>
**ID** `#header`: Targets a unique element with a specific id attribute.<br>
**Universal** `*`: Targets all elements in the document.

### Combinator Selectors:
**Descendant** `div p`: Selects an element that is nested inside another element, at any level.<br>
**Child** `ul > li`: Selects an element that is a direct child of another element.<br>
**Adjacent Sibling** `h1 + p`: Selects an element that immediately follows a specific element.<br>
**General Sibling** `h1 ~ p`: Selects all elements that are siblings (same level) and follow a specific element.

### Pseudo-class Selectors:
`:hover` Targets an element when the user hovers over it.
```
a:hover {
  color: red;
}
```
`:first-child` Targets the first child of a parent element.
```
p:first-child {
  font-weight: bold;
}
```
`:nth-child())` Targets elements based on their position in a group, such as every `nth` child or specific positions like `odd` or `even`.
```
li:nth-child(2) {
  background-color: yellow;
}
```

### Attribute Selectors:
Selects elements by attributes `[type="text"]`.

## Box model
**Content**: The element's actual content (text, images).<br>
**Padding**: Space around the content.<br>
**Border**: Surrounds the padding.<br>
**Margin**: Space outside the border, separating elements.

## Layout

### Flow
Flow (also known as normal document flow) is the default layout model, where elements are arranged in the document based on their HTML structure. Block-level elements are stacked vertically, and inline elements flow horizontally within their parent containers.

**Block-level elements** (e.g., `<div>`, `<p>`, `<h1>`) take up the full width of their parent container and start on a new line.<br>
**Inline elements** (e.g., `<span>`, `<a>`) take up only the space they need and do not start on a new line.

Key display Values:<br>
`display: block;`
Makes the element a block-level element, meaning it will take up the full width available (by default) and start on a new line.<br>
`display: inline;`
Makes the element an inline element, meaning it only takes up as much width as necessary and does not cause line breaks.<br>
`display: none;`
Completely removes the element from the layout, meaning it does not take up any space or affect the flow of other elements.

### Flex
Flexbox is a one-dimensional layout model that allows you to align items horizontally or vertically within a container. It provides a more efficient way to lay out, align, and distribute space among elements in a container, even when the sizes of the elements are unknown or dynamic.

Key properties:<br>
`display: flex;` defines a flex container.<br>
`justify-content` aligns items along the main axis (horizontal by default).<br>
`align-items` aligns items along the cross axis (vertical by default).<br>
`flex-direction` defines the direction of the items (row, column, etc.).<br>
`flex-wrap` controls whether items should wrap to the next line.

Example of a basic flex layout:
```
.container {
  display: flex;
  justify-content: space-between; /* Distribute items evenly with space between */
  align-items: center; /* Align items vertically in the center */
}
```
```
<div class="container">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

### Grid
CSS Grid is a two-dimensional layout model, allowing you to design both rows and columns simultaneously. It gives you more control over both the horizontal and vertical alignment of elements, and it's perfect for creating complex layouts, such as websites with multiple columns and rows.

Key properties:<br>
`display: grid;` Defines a grid container.<br>
`grid-template-columns` Defines the number and size of columns.<br>
`grid-template-rows` Defines the number and size of rows.<br>
`grid-gap (or gap)` Defines the space between rows and columns.

Example of a basic grid layout:
```
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 equal-width columns */
  grid-gap: 20px; /* Space between grid items */
}
```
```
<div class="container">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
  <div>Item 4</div>
</div>
```

## Units
### px (pixels)
The `px` unit is an absolute unit, meaning it is fixed in size and does not change based on the parent element or viewport size.
It is commonly used for precise control over element dimensions and is ideal for designs that do not need to adapt to varying screen sizes.
```
width: 200px; /* Fixed width of 200 pixels */
```

### em
The `em` unit is relative to the font-size of the current element. For example, 2em means 2 times the size of the current font.
```
font-size: 2em; /* 2 times the font size of the parent */
```

### rem
The `rem` unit is relative to the font-size of the root element (<html>), typically 16px by default.
```
font-size: 1.5rem; /* 1.5 times the root font size (usually 16px) */
```

### vw (viewport width)
The `vw` unit is relative to 1% of the width of the viewport (the visible area of the browser window).
```
width: 50vw; /* 50% of the viewport width */
```

### vh (viewport height)
The `vh` unit is relative to 1% of the height of the viewport.
```
height: 100vh; /* 100% of the viewport height */
```

### vmin (viewport minimum)
The `vmin` unit is relative to 1% of the smaller dimension of the viewport, either the width or the height, whichever is smaller.
```
width: 10vmin; /* 1% of the smaller dimension (width or height) */
```

### vmax (viewport maximum)
The `vmax` unit is relative to 1% of the larger dimension of the viewport, either the width or the height, whichever is larger.
```
width: 10vmax; /* 1% of the larger dimension (width or height) */
```

### % (percentage)
The `%` unit is relative to the parent element's size. For example, `50%` width would be `50%` of the parent element's width.
```
width: 50%; /* 50% of the parent element's width */
```

## Media Queries
Media queries allow you to apply CSS styles based on the characteristics of the device or viewport, such as its width, height, or orientation. They're essential for building responsive web designs that adjust to different screen sizes and devices.

### Basic Syntax
A media query looks like this:
```
@media (condition) {
  /* CSS rules to apply */
}
```
You can use media queries to target different screen sizes, adjusting the design accordingly.

### Common Breakpoints
**Mobile** (Up to 600px): Typically for smartphones.<br>
**Tablet** (601px - 1024px): For tablets and small laptops.<br>
**Desktop** (1025px and above): For larger screens like desktops and widescreen monitors.

```
/* Default styles (Mobile-first) */
body {
  font-size: 14px;
  padding: 10px;
}

/* Tablet styles (601px and above) */
@media (min-width: 601px) {
  body {
    font-size: 16px;
    padding: 15px;
  }
}

/* Desktop styles (1025px and above) */
@media (min-width: 1025px) {
  body {
    font-size: 18px;
    padding: 20px;
  }
}
```

## Typography
Typography in CSS refers to the styles and properties used to define how text appears on a web page. This includes controlling text styles, alignment, font families, and more. Here, we'll look at key properties that help style text and fonts.

### Text Color
The color property sets the color of the text.
```
color: #333333; /* Dark gray */
```

### Text Alignment
The text-align property controls the alignment of the text within its container.<br>
Common values: `left`, `right`, `center`, `justify`.
```
text-align: center;
```

### Text Decoration
The text-decoration property is used to set decorative effects on text, like `underline`, `overline`, and `strike-through`.
```
text-decoration: underline; /* Adds an underline */
```

### Text Transformation
The text-transform property controls the case of the text. Common values include `uppercase`, `lowercase`, and `capitalize`.
```
text-transform: uppercase; /* Transforms text to uppercase */
```

### Text Spacing
The following properties control the spacing between letters, words, and lines of text:

**letter-spacing**: Adjusts the spacing between characters.<br>
**word-spacing**: Adjusts the spacing between words.<br>
**line-height**: Adjusts the spacing between lines of text.
```
letter-spacing: 1px; /* Increases space between letters */
word-spacing: 5px; /* Increases space between words */
line-height: 1.6; /* Adjusts line height */
```

### Text Shadow
The text-shadow property adds shadow effects to text. You can specify the horizontal and vertical offsets, blur radius, and color of the shadow.
```
text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3); /* Horizontal, vertical, blur radius, color */
```

### Font Family
The font-family property specifies the type of font to use. You can list multiple fonts in a comma-separated list, starting with the preferred font.<br>
When the preferred font is unavailable the browser will load the fallback font next in line.
```
font-family: "Helvetica", "Arial", sans-serif; /* First choice is Helvetica, fallback to Arial */
```

### Font Style
The font-style property controls the style of the font, such as italic or normal.<br>
Common values: `normal`, `italic`, `oblique`.
```
font-style: italic; /* Italicized text */
```

### Font Size
The font-size property defines the size of the font. It can be specified in various units, such as `px`, `em`, `%`, `rem`, etc.
```
font-size: 16px; /* 16px font size */
```

## Color
In CSS, colors can be defined in various formats. These formats allow you to apply color to text, borders, backgrounds, and other elements of your web page. <br>

### RGB (Red, Green, Blue)
The rgb() function defines a color using the red, green, and blue components.
````
color: rgb(255, 0, 0); /* Red */
````
The values for each component range from 0 to 255, where 0 represents no color and 255 represents full intensity.

### RGBA (Red, Green, Blue, Alpha)
Similar to RGB but with an additional alpha value that controls transparency.
```
color: rgba(255, 0, 0, 0.5); /* Red with 50% transparency */
```
The alpha value ranges from 0 (fully transparent) to 1 (fully opaque).

### Hexadecimal (Hex)
Colors can be represented using hexadecimal values, a common format for web colors.
```
color: #FF0000; /* Red */
```
Hex values are written as #RRGGBB, where each pair of characters represents the intensity of red, green, and blue, respectively, in hexadecimal format (00-FF).

### HSL (Hue, Saturation, Lightness)
The hsl() function defines a color based on its hue, saturation, and lightness.
```
color: hsl(0, 100%, 50%); /* Red */
```
The hue is an angle (0-360°), saturation and lightness are percentages.

### Named Colors
CSS also supports predefined color names.
```
color: red;
```
<br>

**Note:** When selecting colors, it’s important to ensure sufficient contrast between text and background for accessibility. Tools like the [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/) can be used to evaluate color combinations.

## Background
The background property in CSS is used to define the background of an element. This property is a shorthand for setting multiple background-related properties in one line.

### Background Color
The background color of an element can be set using the background-color property or as part of the background shorthand.
```
background-color: #f0f0f0; /* Light gray */
```
You can also use color values like rgb(), hex, etc., for background colors.

### Background Image
You can add an image as a background using the background-image property.
```
background-image: url('path/to/image.jpg');
```

### Background Position
This property controls the position of a background image.
```
background-position: center center; /* Centers the image */
```

### Background Repeat
By default, a background image will repeat if it doesn’t cover the whole area. You can control this behavior with background-repeat.
```
background-repeat: no-repeat; /* Prevents the image from repeating */
```

### Background Size
This property allows you to control the size of the background image.
```
background-size: cover; /* Ensures the image covers the entire element */
```

### Multiple Backgrounds
CSS allows you to set multiple background images for an element. You can separate them with commas.
```
background: url('image1.jpg'), url('image2.jpg');
```
<br>

**Note:** You can use the background shorthand to set multiple background properties at once.
```
background: #f0f0f0 url('image.jpg') no-repeat center center;
```
