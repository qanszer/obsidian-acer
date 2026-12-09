
2025-09-14  18:15

Tags:  [[Coding]], [[CSS]], [[The Odin Project]]

---

# CSS Cheat Sheet
[https://htmlcheatsheet.com/css/](https://htmlcheatsheet.com/css/)

### Overview Guide

```CSS
color
background-color
font-family
font-size
font-weight (boldness)
text-align (horizontal)
```

```CSS
class="placeholder"
.placeholder
  
id="placeholder"
#placeholder 
/* avoid using id too much */
  
chain selectors
.first-class.second-class
.first-class#1st-id
  
descendant combinator
.parent-class .child-class
```

```CSS

#p1 {background-color: #ff0000;}   /* red hex */
#p1a {background-color: #ff000080;}   /* red transparency */

#p1 {background-color: rgb(255, 0, 0);}   /* red rgb */
#p1 {background-color: rgba(255, 0, 0, 0.3);}   /* red with opacity rgba */

#p1 {background-color: hsl(120, 100%, 50%);}   /* green hsl */
#p1 {background-color: hsla(120, 100%, 50%, 0.3);}   /* green with opacity */

#p1 {background-color: blue;}

The **currentcolor** keyword refers to the value of the color property of an element:
#myDIV {
  color: blue; /* Blue text color */
  border: 10px solid currentcolor; /* Blue border color */
}

```

**display: inline-block** = width, height, and padding are respected

![[Pasted image 20250918000330.png]]

![[Pasted image 20250929160323.png]]

### Alignment

![[Pasted image 20250929184104.png]]

justify-content: primary axis
align-items: cross axis

- `justify` — to position something along the _primary axis_.
    
- `align` — to position something along the _cross axis_.
    
- `content` — a group of “stuff” that can be distributed.
    
- `items` — single items that can be positioned individually.


**For space between flex items:**
gap


### Opacity

```css
opacity: 0;
opacity: 0.33;
opacity: 90%;
opacity: 1;
```

- When you use `opacity` you make the element and everything inside it transparent, whereas using RGB or hex with an alpha parameter only makes the color you are specifying transparent.
- To change the opacity of a background only, use the [`background`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background) property with a [color value](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value) that allows for an alpha channel.

Opacity alone should not be used to provide information to screen readers. Use the HTML [`hidden`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/hidden) attribute, CSS [`visibility`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/visibility), or CSS [`display`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/display) style properties. It's best to avoid using [`aria-hidden`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-hidden) attribute, but if the element is hidden with opacity, then hide it from screen readers as well.

**Transition animation**

```css
.card {
  transition:
    opacity 5s,
    display 5s;
  background-color: orange;

  transition-behavior: allow-discrete;
  @starting-style {
    opacity: 0;
  }
}

.card.hidden {
  display: none;
  opacity: 0;
}
```

**Accessibility for Color Contrast**
[Color contrast checker](https://webaim.org/resources/contrastchecker/)

To style elements based on user's operating systems transparency preferences, use the [`prefers-reduced-transparency`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-transparency) media query. The following example demonstrates how to use the `prefers-color-scheme` media query to specify the desired `opacity` based on the user's preferences.

```css
.element {
  opacity: 0.5;
}

@media (prefers-reduced-transparency) {
  .element {
    opacity: 1;
  }
}
```

### Background

`background` is a shorthand for the following properties:
- [`background-attachment`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background-attachment)
- [`background-clip`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background-clip)
- [`background-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background-color)
- [`background-image`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background-image)
- [`background-origin`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background-origin)
- [`background-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background-position)
- [`background-repeat`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background-repeat)
- [`background-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background-size)

While there is no order requirement for the other background properties, the following order is recommended for consistency and legibility; remember that none of the values are required:

`<bg-image> <bg-position> / <bg-size> <repeat-style> <attachment> <bg-clip> <bg-origin> <'background-color'>`

```css
background: green;
background: content-box radial-gradient(crimson, skyblue);
background: no-repeat url("/shared-assets/images/examples/lizard.png");
background: left 5% / 15% 60% repeat-x
  url("/shared-assets/images/examples/star.png");
background:
  center / contain no-repeat
    url("/shared-assets/images/examples/firefox-logo.svg"),
  #eeeeee 35% url("/shared-assets/images/examples/lizard.png");
```

The following `background` explicitly sets all the default values in this order:
```css
background: none 0% 0% / auto auto repeat scroll border-box padding-box
  transparent;
```

### Border

The `border` shorthand is especially useful when you want all four borders to be the same. To make them different from each other, however, you can use the longhand [`border-width`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border-width), [`border-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border-style), and [`border-color`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border-color) properties, which accept different values for each side. Alternatively, you can target one border at a time with the physical (e.g., [`border-top`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border-top) ) and logical (e.g., [`border-block-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border-block-start)) border properties.

```css
border: solid;
border: dashed red;
border: 1rem solid;
border: thick double #32a1ce;
border: 4mm ridge rgb(211 220 50 / 0.6);
```

Borders and [outlines](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/outline) are very similar. However, outlines differ from borders in the following ways:

- Outlines never take up space, as they are drawn outside of an element's content.
- According to the spec, outlines don't have to be rectangular, although they usually are.

### Border-radius

The `border-radius` property is specified as:

- one, two, three, or four [`<length>`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/length) or [`<percentage>`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/percentage) values. This is used to set a single radius for the corners.
- followed optionally by "/" and one, two, three, or four `<length>` or `<percentage>` values. This is used to set an additional radius, so you can have elliptical corners.

```css
border-radius: 30px;
border-radius: 25% 10%;
border-radius: 10% 30% 50% 70%;

border-radius: 10% / 50%;
border-radius: 10px 100px / 120px;
border-radius: 50% 20% / 10% 40%;
```

The `border-radius` property does not apply to table elements when [`border-collapse`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border-collapse) is `collapse`.

```css
/* cool random example */
div {
  box-shadow: 1px 1px 3px gray;
  border-radius: 0 20% 50px 30%;
  corner-shape: superellipse(0.5) bevel notch squircle;
}
```

### Box-shadow
[Box-shadow generator](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Backgrounds_and_borders/Box-shadow_generator)

Specify a single box-shadow using:

- Two, three, or four [`<length>`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/length) values.
    - If only two values are given, they are interpreted as `<offset-x>` and `<offset-y>` values.
    - If a third value is given, it is interpreted as a `<blur-radius>`.
    - If a fourth value is given, it is interpreted as a `<spread-radius>`.
- Optionally, the `inset` keyword.
- Optionally, a [`<color>`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/box-shadow#color) value.

To specify multiple shadows, provide a comma-separated list of shadows.

```css
box-shadow: 10px 5px 5px red;
box-shadow: 60px -16px teal; 
box-shadow: 12px 12px 2px 1px rgb(0 0 255 / 0.2);
box-shadow: inset 5em 1em gold;
box-shadow:
  3px 3px red,
  -1em 0 0.4em olive;
```

```css
/* example with 3 shadows*/
blockquote {
  padding: 20px;
  box-shadow:
    inset 0 -3em 3em rgb(0 200 0 / 30%),
    0 0 0 2px white,
    0.3em 0.3em 1em rgb(200 0 0 / 60%);
}
```

### Overflow

```css
/* Keyword values */
overflow: visible;
overflow: hidden;
overflow: clip;
overflow: scroll;
overflow: auto;

/* Two-value syntax: horizontal | vertical */
overflow: hidden visible;
```

[`visible`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow#visible)
Overflow content is not clipped and may be visible outside the element's padding box. The element box is not a [scroll container](https://developer.mozilla.org/en-US/docs/Glossary/Scroll_container). This is the default value.

[`hidden`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow#hidden)
Overflow content is clipped at the element's padding box, hiding the clipped content. When overflowing, the element box is a [scroll container](https://developer.mozilla.org/en-US/docs/Glossary/Scroll_container) with no scroll bars; scrolling is still possible via other methods including tabbing to hidden focusable elements, properties such as [`scrollLeft`](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollLeft "scrollLeft") property, and methods like [`scrollTo()`](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollTo "scrollTo()").

[`clip`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow#clip)
Overflow content is clipped at the element's _overflow clip edge_ defined by the [`overflow-clip-margin`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow-clip-margin) property. The element box is not a scroll container, clipped content is not visible, and programmatic scrolling is not supported.

[`scroll`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow#scroll)
Overflow content is clipped at the element's padding box. Whether overflowing or not, the element box is always a scroll container displaying scroll bars.

[`auto`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow#auto)
Overflow content is clipped at the element's padding box. When overflowing, the element box is a scroll container displaying scroll bars.

[`overlay`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow#overlay)
Its use in new code is discouraged. A legacy alias for `auto`, defined in the specification for web compatibility. Originally implemented as a non-standard value to render scrollbars on top of content rather than taking up space. 

**Accessibility**
In some browsers, scrolling content areas are not keyboard-focusable, so they cannot be scrolled by a keyboard-only user. To ensure all keyboard-only users can scroll the container, enable the element to receive focus by setting [`tabindex="0"`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/tabindex) on the container. To give screen reader users context when the container receives focus, set an appropriate [WAI-ARIA role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles) on the container, such as `role="region"`, and an accessible name using the [`aria-label`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) or [`aria-labelledby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) attribute.

### Add font:

```css
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Geist">
```


### Vertically center an element on the left:

```css
.toolbar {
	position: fixed;
	left: 0;
	top: 50%;
	transform: translateY(-50%);
}
```


### Keep aspect ratio

```css
/* full-width * aspect-ratio */
.full-width {
  width: 100vw;
  height: calc(100vw * (9/16));
}
```


### Text Styles

```css
font-style: italic;
letter-spacing: 0.5rem;
line-height: 1.5;
text-transform: uppercase;
text-shadow: ;

/* ellipsis (...) for overflowing text */
.overflowing {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```


### Darken a color

**Method 1** - best approach for modern browsers and actually changes the color

```css
:root { 
	--color: #3498db; /* Can be hex, rgb, or hsl */ /* 
	
	Mixes 80% of your color with 20% black to make it 20% darker */ 
	--dark: color-mix(in srgb, var(--color), black 20%);
}
```

**Method 2** - does not change the color value itself

```css
.button { background-color: var(--primary-color); } 

/* Dim the whole element to 85% brightness on hover */ 
.button:hover { filter: brightness(0.85); }
```


### Light/Dark Theme

#### Method 1 - Manual Button
[Live preview](https://codepen.io/TheOdinProjectExamples/pen/PojVRMb)

```html
<div class="container">
  <p>You're now viewing this example with the <span class='theme-name'>dark</span> theme!</p>
  <button class="theme-toggle">Toggle Theme</button>
</div>
```

```css
:root.dark {
  --border-btn: 1px solid rgb(220, 220, 220);
  --color-base-bg: rgb(18, 18, 18);
  --color-base-text: rgb(240, 240, 240);
  --color-btn-bg: rgb(36, 36, 36);
}

:root.light {
  --border-btn: 1px solid rgb(36, 36, 36);
  --color-base-bg: rgb(240, 240, 240);
  --color-base-text: rgb(18, 18, 18);
  --color-btn-bg: rgb(220, 220, 220);
}

body,
.theme-toggle {
  color: var(--color-base-text);
}

body {
  background-color: var(--color-base-bg);
  padding: 10px;
}

.container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

p {
  font-size: 1.5rem;
}

.theme-toggle {
  background-color: var(--color-btn-bg);
  border: var(--border-btn);
  font-size: 1.125rem;
  padding: 10px 20px;
}

.theme-toggle:hover {
  cursor: pointer;
}

.theme-toggle:focus {
  outline: var(--border-btn);
}
```

```js
function setTheme() {
  const root = document.documentElement;
  const newTheme = root.className === 'dark' ? 'light' : 'dark';
  root.className = newTheme;
  
  document.querySelector('.theme-name').textContent = newTheme;
}

document.querySelector('.theme-toggle').addEventListener('click', setTheme)
```

#### Method 2 - User's Operating System Setting
[Live preview](https://codepen.io/TheOdinProjectExamples/pen/powGZzE)

```html
<div class="container">
  <p>Based on your theme setting in your OS or user agent, you're now viewing this example with the <span class='theme-name'></span> theme!</p>
</div>
```

```css
:root {
  --border-btn: 1px solid rgb(36, 36, 36);
  --color-base-bg: rgb(240, 240, 240);
  --color-base-text: rgb(18, 18, 18);
  --color-btn-bg: rgb(220, 220, 220);
  --theme-name: "light";
}

@media (prefers-color-scheme: dark) {
  :root {
    --border-btn: 1px solid rgb(220, 220, 220);
    --color-base-bg: rgb(18, 18, 18);
    --color-base-text: rgb(240, 240, 240);
    --color-btn-bg: rgb(36, 36, 36);
    --theme-name: "dark";
  }
}

body {
  background-color: var(--color-base-bg);
  color: var(--color-base-text);
  padding: 10px;
}

.container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

p {
  font-size: 1.5rem;
}

.theme-name::after {
  content: var(--theme-name);
}
```


### Grid
[More info](https://www.theodinproject.com/lessons/node-path-intermediate-html-and-css-positioning-grid-elements#introduction)

Massive reference: [A Complete Guide to CSS Grid Layout | CSS-Tricks](https://css-tricks.com/complete-guide-css-grid-layout/)

```css
.container {
  display: grid;
  grid-template-columns: 50px 50px;
  grid-template-rows: 50px 50px;
  grid-auto-rows: 50px;
}
```

```css
grid-template-columns: 50px 50px;
grid-template-rows: 50px 50px;

/* or */

grid-template: 50px 50px / 50px 50px;
```

```css
column-gap: 10px;
row-gap: 10px;

/* or */

gap: 10px;
```

```css
grid-column-start: 1;
grid-column-end: 6;
grid-row-start: 1;
grid-row-end: 3;

/* or */

grid-column: 1 / 6;
grid-row: 1 / 3;

/* or */

grid-area: 1 / 1 / 3 / 6;
```

Naming method example for grid areas:

```html
<div class="container">
  <div class="room" id="living-room">Living Room</div>
  <div class="room" id="kitchen">Kitchen</div>
  <div class="room" id="bedroom">Bedroom</div>
  <div class="room" id="bathroom">Bathroom</div>
  <div class="room" id="closet">Closet</div>
</div>
```

```css
.container {
  display: inline-grid;
  grid-template: 40px 40px 40px 40px 40px / 40px 40px 40px 40px 40px;
  background-color: lightblue; 
  grid-template-areas:
    "living-room living-room living-room living-room living-room"
    "living-room living-room living-room living-room living-room"
    "bedroom bedroom bathroom kitchen kitchen"
    "bedroom bedroom bathroom kitchen kitchen"
    "closet closet . . ."    
}

.room {
  border: 1px solid;
  font-size: 50%;
  text-align: center;
}

#living-room {
   grid-area:  living-room;
}
#kitchen {
  grid-area: kitchen;
}
#bedroom {
  grid-area: bedroom;
}
#bathroom {
  grid-area: bathroom;
}
#closet {
  grid-area: closet;
}
```


---

# CSS Good Practices


## General Good Practices


**System Font Stack:**

```css
html {
  font-family: system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
}
```


Avoid using id too much


Combine selectors of common properties:
```css
.class1, class.2 {
	color: white;
	text-align: center:
}
```

If you wanted to adjust the size of the image without causing it to lose its proportions, you would use a value of “auto” for the height property and adjust the width value:
```css
img {
  height: auto;
  width: 500px;
}
```

Order of values:
padding: (top/bottom)px (left/right)px (bottom)px (right)px;

Remove link underline:
```css
text-decoration: none;
```

Ensures container takes full viewport height:
```css
min-height: 100vh; 
```

For max size:
```css
width: 100vw;
height: 100vh;
```

Vertically center inline texts like header links:
do 
```css
align-items: center; 
```
on the main navbar container


For unordered lists (ul) :
```css
ul {
	list-style-type: none;
	padding: 0;
	margin: 0;
	gap: 20px;
}
```

To avoid a container shrinking by itself:
```css
flex-shrink: 0;
```

Take up whole space:
```css
width: 100%;
```


For non-moving background:
```css
background: url() no-repeat center center fixed;
background-size: cover;
```


Center horizontally:
```css
.container {
	width: 980px; 
	margin: 0 auto;
}
```

In this example, two things are done to center this element horizontally within the available space:

- The element is given a specified width
- The left and right margins are set to `auto`


---

## CSS Resets

The purpose of CSS Resets is to match the styling for all browsers, while at the same time improve the defaults of the styling.

#### 1 - Personal

```css
html {
	box-sizing: border-box;
	scroll-behavior: smooth;
}

*, *::before, *::after {
	box-sizing: inherit;
}

* {
	margin: 0px;
	padding: 0px;
}

a {
	text-decoration: none;
	cursor: pointer;
	user-select: none;
}

ul {
	list-style-type: none;
	padding: 0;
	margin: 0;
}

body {
	display: flex;
	flex-direction: column;
	height: 100vh;
}

[id] { 
	scroll-margin-top: 150px; 
}

::selection {
	background-color: ;
	color: ;
}
```

#### 2 - Matt Brictson + Personal (preferred)

```css
:root {
	
}

/*! modern-normalize v3.0.1 | MIT License | https://github.com/sindresorhus/modern-normalize */

*,
::before,
::after {
    box-sizing: border-box;
}

html {
    font-family:
        system-ui,
        'Segoe UI',
        Roboto,
        Helvetica,
        Arial,
        sans-serif,
        'Apple Color Emoji',
        'Segoe UI Emoji'; 
    line-height: 1.15; 
    -webkit-text-size-adjust: 100%; 
    tab-size: 4; 
}

body {
    margin: 0;
}

b,
strong {
    font-weight: bolder;
}

code,
kbd,
samp,
pre {
    font-family:
        ui-monospace,
        SFMono-Regular,
        Consolas,
        'Liberation Mono',
        Menlo,
        monospace; 
    font-size: 1em; 
}

small {
    font-size: 80%;
}

sub,
sup {
    font-size: 75%;
    line-height: 0;
    position: relative;
    vertical-align: baseline;
}

sub {
    bottom: -0.25em;
}

sup {
    top: -0.5em;
}

table {
    border-color: currentcolor;
}

button,
input,
optgroup,
select,
textarea {
    font-family: inherit;
    font-size: 100%; 
    line-height: 1.15; 
    margin: 0;
}

button,
[type='button'],
[type='reset'],
[type='submit'] {
    -webkit-appearance: button;
    cursor: pointer;
}

legend {
    padding: 0;
}

progress {
    vertical-align: baseline;
}

::-webkit-inner-spin-button,
::-webkit-outer-spin-button {
    height: auto;
}

[type='search'] {
    -webkit-appearance: textfield; 
    outline-offset: -2px;
}

::-webkit-search-decoration {
    -webkit-appearance: none;
}

::-webkit-file-upload-button {
    -webkit-appearance: button; 
    font: inherit; 
}

summary {
    display: list-item;
}

/* Matt Brictson CSS Reset */

:root {
  line-height: 1.5;
}

h1, h2, h3, h4, h5, figure, p, ol, ul {
  margin: 0;
}

ol[role="list"], ul[role="list"] {
  list-style: none;
  padding-inline: 0;
}

h1, h2, h3, h4, h5 {
  font-size: inherit;
  font-weight: inherit;
}

img {
  display: block;
  max-inline-size: 100%;
}

/* ================================ */
/* ================================ */
/* ================================ */
/* ================================ */
/*         MAIN CUSTOM CSS          */
/* ================================ */
/* ================================ */
/* ================================ */
/* ================================ */

html {
	font-size: clamp(1rem, 0.75rem + 1.5vw, 2rem);
}

::selection {
	background-color: ;
	color: white;
}

a {
	text-decoration: none;
	cursor: pointer;
}

[id] {
	scroll-margin-top: 150px;
}
```

#### 3 - Josh Comeau

```js
/*
  Josh's Custom CSS Reset
  https://www.joshwcomeau.com/css/custom-css-reset/
*/

*, *::before, *::after {
  box-sizing: border-box;
}

*:not(dialog) {
  margin: 0;
}

@media (prefers-reduced-motion: no-preference) {
  html {
    interpolate-size: allow-keywords;
  }
}

body {
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}

input, button, textarea, select {
  font: inherit;
}

p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}

p {
  text-wrap: pretty;
}
h1, h2, h3, h4, h5, h6 {
  text-wrap: balance;
}

#root, #__next {
  isolation: isolate;
}
```


---

## Web Fonts

### Nuance

Manual method (self-hosting) is only faster if your site uses a Content Delivery Network (CDN) and HTTP/2. Otherwise the automatic method beats self-hosting.
[More info](https://web.dev/articles/font-best-practices#use_self-hosted_fonts)

*Checking via Command Line (cURL):*
- Open your terminal or command prompt.
- Run the command: `curl -I --http2 https://<your-github-username>.github.io/<repo-name>/`
- If it says `HTTP/2 200`, your site is successfully running HTTP/2.
- If it says `via: 1.1 varnish`, your site is successfully running CDN.

### 1 - Manual Method
For production sites where every millisecond matters
[More info](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling/Web_fonts#generating_the_required_code)

- Find a free font distributor and download there: This is a site that makes free fonts available for download (there may still be some license conditions, such as crediting the font creator). Examples include [Font Squirrel](https://www.fontsquirrel.com/ "External link (opens in new tab)"), [DaFont](https://www.dafont.com/ "External link (opens in new tab)"), and [Everything Fonts](https://everythingfonts.com/ "External link (opens in new tab)").
- Unzip them and choose 1 file from each font's directory to convert on [Transfonter Webfont Generator](https://transfonter.org/ "External link (opens in new tab)"). Click *Add fonts* button and choose each selected font file. Click *Convert* and then *Download*.
- Unzip the downloaded file on the repo directory (with the html and css). Rename the unzipped file to `fonts`.
- Copy the css files inside the `fonts` directory to your main css file and adjust the url with `fonts/`:
```css
/* only use woff2 */
@font-face {
	font-family: 'Vogue';
	src: url('fonts/Vogue-Regular.woff2') format('woff2'),
	font-weight: normal;
	font-style: normal;
	font-display: swap;
}
```
- Add this to html inside `<head` and before your main css `<link>` element (adjust href as needed):
```html
<link rel="preload" href="fonts/Vogue-Regular.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="fonts/AltoneTrial-Regular.woff2" as="font" type="font/woff2" crossorigin>
```
- Use it normally on your font stacks
```css
html {
	font-family: "Vogue", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
}
```

### 2 - Automatic Method
For small projects where convenience matters
[More info](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling/Web_fonts#using_an_online_font_service)

- Go to [Google Fonts](https://fonts.google.com/). Find your selected font and click *Get font*. Click *Get embed code*.
- Copy the `<link>` elements before your main css `<link>` element
- Use it normally on your font stacks
```css
html {
	font-family: "Google Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
}
```


### Font Best Practices
https://web.dev/articles/font-best-practices

- Two approaches can be combined: for example, use `font-display: swap` for branding and other visually distinctive page elements. Use `font-display: optional` for fonts used in body text.
```css
html {
	font-family: "Google Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
	font-display: optional;
}

h1, h2, h3 {
	font-family: "Vogue", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
	font-display: swap;
}
```

- When possible, replace icon fonts with SVGs, which is also better for accessibility. Newer versions of popular icon fonts typically support SVG. For more information on switching to SVGs, see [Font Awesome](https://fontawesome.com/v5.15/how-to-use/on-the-web/advanced/svg-sprites) and [Material Icons](https://google.github.io/material-design-icons/#svg).


---

## Typography

### Scaling and Clamping Text

Ideal way to scale text based on viewer width:
```css
html {
    font-size: clamp(1rem, 0.75rem + 1.5vw, 2rem);
}
```
- 1st value is min size
- 2nd value is same as `calc()`
- 3rd value is max size

### Line Length

In his classic book [_The Elements of Typographic Style_](http://webtypography.net/2.1.2), Robert Bringhurst had this to say on line length (or measure):

> Anything from 45 to 75 characters is widely regarded as a satisfactory line length for a single-column page set in a serifed text face in a text size. The 66-character line (counting both letters and spaces) is widely regarded as ideal. For multiple column work, a better average is 40 to 50 characters.

```css
article {
  max-inline-size: 66ch;
}
```
- Using `ch` units for width will cause new lines to wrap at the 66th character at that font size.

### Line Height

Use unitless values for your `line-height` declarations. This ensures that the line height is relative to the `font-size`.
```css
line-height: 24px; /*  wrong  */
line-height: 1.5;  /* correct */
```

Shorter lines of text can have larger `line-height` values. But if you use large `line-height` values for long lines of text, it's hard for the reader's eye to move from the end of one line to the start of the next line.
```css
article {
  max-inline-size: 66ch;
  line-height: 1.65;
}
blockquote {
  max-inline-size: 45ch;
  line-height: 2;
}
```

### The Perfect Width

According to [The Elements of Typographic Style](http://webtypography.net/2.1.2#:%7E:text=%E2%80%9CAnything%20from%2045%20to%2075,is%2040%20to%2050%20characters.%E2%80%9D) by Robert Bringhurst, "anything from 45 to 75 characters is widely regarded as a satisfactory length of line for a single-column page set in a serifed text face in a text size."

To ensure that your text blocks stay between 45 and 75 characters wide, use `clamp()` and the `ch` (0-width [character advance](https://developer.mozilla.org/docs/Web/CSS/length)) unit:
```css
p {
  width: clamp(45ch, 50%, 75ch);
}
```

## Fluid typography

To enable [fluid typography](https://www.smashingmagazine.com/2016/05/fluid-typography/), [Mike Riethmeuller](https://twitter.com/mikeriethmuller) popularized a technique that uses the `clamp()` function to set a minimum font size, maximum font size, and allow scaling between those sizes.
```css
p {
  font-size: clamp(1.5rem, 5vw, 3rem);
}
```

**Warning:** Limiting maximum font sizes using `max()` or `clamp()` can cause a WCAG failure under [1.4.4 Resize text (AA)](https://www.w3.org/WAI/WCAG21/quickref/?showtechniques=144#resize-text), because it might prevent users from scaling the text to 200% of its original size. Make sure to [test the results with zoom](https://adrianroselli.com/2019/12/responsive-type-and-zoom.html).

### Hierarchy

Remember to prioritize hierarchy as you build your user interfaces for better clarity and page flow. A great way to do this is with [a typography scale built into your design system](https://material.io/design/typography/the-type-system.html#type-scale).

### Variable Fonts

If you are using lots of different weights or styles of the same typeface, you may end up using lots of separate font files—a separate font file for each weight or style.

[Variable fonts](https://web.dev/articles/variable-fonts) solve this problem by using one file. Instead of having separate files for regular, bold, extra bold, and other variants, a variable font file is responsive. It contains all the information it needs to be displayed across a spectrum of weights or styles.

If you're styling elements using the `system-ui` value for `font-face` property, you might get all the benefits of variable fonts without downloading any font files. [More and more system fonts are now variable fonts](https://web.dev/blog/more-variable-font-options-in-chromium-83).


---

## Advanced Selectors


### Check Browser Support
[Website link](https://www.css3.info/selectors-test/)

### Specificity Value (Importance)
[More info](https://css-tricks.com/specifics-on-css-specificity/#aa-calculating-css-specificity-value)

### Pseudo Classes
[More info](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Pseudo-classes)

[`:focus`](https://css-tricks.com/almanac/pseudo-selectors/f/focus/) applies to an element that is currently selected by the user either through selecting it with their cursor or using their keyboard.

[`:hover`](https://css-tricks.com/almanac/pseudo-selectors/h/hover/) will affect anything under the user’s mouse pointer. It can be used to give extra oomph to buttons and links to highlight that they’re interactable, or to trigger a drop-down menu.

[`:active`](https://css-tricks.com/almanac/pseudo-selectors/a/active/) applies to elements that are currently being clicked, and is especially useful for giving your user feedback that their action had an effect. This is a great one to give your buttons and other interactive elements more ‘tactile’ feedback.


To implement your own custom styling for links, take advantage of the [`:link`](https://css-tricks.com/almanac/pseudo-selectors/l/link/) and [`:visited`](https://css-tricks.com/almanac/pseudo-selectors/v/visited/) pseudo-classes. A simplified version of default browser styling might look something like this:

```css
/* This rule will apply to all links */
a {
	text-decoration: underline;
}

/* This will apply to unvisited links */
a:link {
	color: blue;
}

/* And you guessed it, this applies to all links the user has clicked on */
a:visited {
	color: purple;
}
```


[`:root`](https://css-tricks.com/almanac/pseudo-selectors/r/root/) is a special class that represents the very top level of your document - the one element that has no parents. Generally when working with the web, this is equivalent to the `html` element, but there are a [few subtle differences between `:root` and `html`](https://stackoverflow.com/questions/15899615/whats-the-difference-between-css3s-root-pseudo-class-and-html).

`:root` is generally the place where you will place your ‘global’ CSS rules that you want available everywhere - such as your custom properties and CSS variables, or rules such as `box-sizing: border-box;`.

[`:first-child`](https://css-tricks.com/almanac/pseudo-selectors/f/first-child/) and [`:last-child`](https://css-tricks.com/almanac/pseudo-selectors/l/last-child/) will match elements that are the first or last sibling.

Similarly, [`:empty`](https://css-tricks.com/almanac/pseudo-selectors/e/empty/) will match elements that have no children at all, and [`:only-child`](https://css-tricks.com/almanac/pseudo-selectors/o/only-child/) will match elements that don’t have any siblings.

For a more dynamic approach we can use [`:nth-child`](https://css-tricks.com/almanac/pseudo-selectors/n/nth-child/). This is a flexible pseudo-class with a few different uses.

```css
.myList:nth-child(5) {/* Selects the 5th element with class myList */}

.myList:nth-child(3n) { /* Selects every 3rd element with class myList */}

.myList:nth-child(3n + 3) { /* Selects every 3rd element with class myList, beginning with the 3rd */}

.myList:nth-child(even) {/* Selects every even element with class myList */}
```


### Pseudo Elements
[More info](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)

[`::marker`](https://css-tricks.com/almanac/pseudo-selectors/m/marker/) allows you to customize the styling of your `<li>` elements’ bullets or numbers.

[`::first-letter`](https://css-tricks.com/almanac/pseudo-selectors/f/first-letter/) and [`::first-line`](https://css-tricks.com/almanac/pseudo-selectors/f/first-line/) allow you to (you guessed it!) give special styling to the first letter or line of some text.

[`::selection`](https://css-tricks.com/almanac/pseudo-selectors/s/selection/) allows you to change the highlighting when a user selects text on the page.

Check the link above for more elements.


### Attribute Selectors
[More info](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors)

- `[attribute]` - This general selector will select anything where the given attribute exists. Its value doesn’t matter.
- `selector[attribute]` - Optionally we can combine our attribute selectors with other types of selectors, such as class or element selectors.
- `[attribute="value"]` - To get really specific, we can use `=` to match a specific attribute with a specific value.

```css
[src] {
/* This will target any element that has a src attribute. */
}

img[src] {
/* This will only target img elements that have a src attribute. */
}

img[src="puppy.jpg"] {
/* This will target img elements with a src attribute that is exactly "puppy.jpg" */
}
```


- `[attribute^="value"]` - `^=` Will match strings from the start.
- `[attribute$="value"]` - `$=` Will match strings from the end.
- `[attribute*="value"]` - `*=` The wildcard selector will match anywhere inside the string.

```css
[class^='aus'] {
  /* Classes are attributes too!
    This will target any class that begins with 'aus':
    class='austria'
    class='australia'
  */
}

[src$='.jpg'] {
  /* This will target any src attribute that ends in '.jpg':
  src='puppy.jpg'
  src='kitten.jpg'
  */
}

[for*='ill'] {
  /* This will target any for attribute that has 'ill' anywhere inside it:
  for="bill"
  for="jill"
  */
}
```


### Game for Practice
https://flukeout.github.io/

Try it out to practice selector methods. You have to follow the instructions on the header. Hints are given on the right side of the page.


---

## Responsiveness

#### Fonts:

Use `rem` or `em` (most responsive)

```css
/* ✓ Best - scales with user preferences */
body { font-size: 16px; }  /* Base size */
h1 { font-size: 2.5rem; }   /* 40px */
h2 { font-size: 2rem; }     /* 32px */
p { font-size: 1rem; }      /* 16px */

/* Good alternative */
h1 { font-size: clamp(1.5rem, 5vw, 3rem); }  /* Fluid sizing */
```

**Why `rem`?**

- Scales with root font size
- Respects user's browser settings
- Easy to adjust everything at once


#### **Containers/Widths:**

Use `%`, `max-width`, or `vw`

```css
/* ✓ Best for containers */
.container {
    width: 90%;           /* Responsive to parent */
    max-width: 1200px;    /* Don't get too wide */
    margin: 0 auto;       /* Center it */
}

/* Full width sections */
.hero {
    width: 100%;
    max-width: 100vw;
}
```


#### **Heights:**

Use `vh` for full-screen, `auto` for content-based

```css
/* ✓ Full viewport height */
.hero {
    min-height: 100vh;  /* At least full screen */
}

/* ✓ Let content determine height */
.card {
    height: auto;
}

/* ❌ Avoid fixed pixel heights */
.section {
    height: 500px;  /* Won't adapt well */
}
```


### **Spacing (padding/margin):**

Use `rem` or `%`

```css
/* ✓ Best - scales with font size */
.card {
    padding: 2rem;      /* 32px if base is 16px */
    margin: 1.5rem 0;
}

/* Good for responsive spacing */
.section {
    padding: 5% 10%;    /* Relative to container */
}

/* ❌ Avoid fixed pixels for large spacing */
.hero {
    padding: 100px;  /* Too rigid */
}
```

## Manage padding

You can also use `max()` to set a minimum padding size. This example comes from [CSS Tricks](https://css-tricks.com/using-max-for-an-inner-element-max-width/), where reader Caluã de Lacerda Pataca shared this idea: Let an element have additional padding at larger screen sizes, but keep a minimum padding at smaller screen sizes. To do this, use `calc()` or `max()` and subtract the minimum padding from both sides of the element: `calc((100vw - var(--contentWidth)) / 2)`, or `max(2rem, 50vw - var(--contentWidth) / 2)`. In your style sheet, it should look like this:

```css
footer {
  padding: var(--blockPadding) max(2rem, 50vw - var(--contentWidth) / 2);
}
```


### **Media queries:**

Use `em` for breakpoints

```css
/* ✓ Use em for media queries (more reliable) */
@media (max-width: 48em) {  /* 768px */
    .navbar {
        flex-direction: column;
    }
}

@media (max-width: 64em) {  /* 1024px */
    .container {
        width: 95%;
    }
}
```


### Unexpected shrink problem

If one div child shrinked because of `align-items: center`, add `width: 100%` to the child



---

# References

https://www.theodinproject.com/lessons/foundations-intro-to-css