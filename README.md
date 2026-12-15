# Web Development Cheat Sheet

A quick reference for building a website from scratch with **HTML, CSS and JavaScript**. No frameworks or build tools required.

> **Competition rules:** Use this reference during the challenge only if personal notes and pre-prepared (including AI-generated) reference materials are permitted. Internet access alone does not establish that permission. Disable AI coding assistants and avoid AI-generated search answers if AI is prohibited.

## Contents

- [1. Getting started](#1-getting-started)
- [2. HTML](#2-html)
- [3. CSS](#3-css)
- [4. Layout: Flexbox and Grid](#4-layout-flexbox-and-grid)
- [5. Responsive design](#5-responsive-design)
- [6. JavaScript](#6-javascript)
- [7. Useful recipes](#7-useful-recipes)
- [8. Debugging and common mistakes](#8-debugging-and-common-mistakes)
- [9. Competition checklist](#9-competition-checklist)
- [10. Documentation and search queries](#10-documentation-and-search-queries)

## 1. Getting started

| Language | Responsibility | File |
| --- | --- | --- |
| HTML | Content, structure and meaning | `index.html` |
| CSS | Appearance, spacing and layout | `style.css` |
| JavaScript | Behaviour and interactions | `script.js` |

### Project structure

```text
my-website/
├── index.html
├── style.css
├── script.js
└── images/
    └── photo.jpg
```

Open `index.html` in a browser. Save changes (`Ctrl+S`) and refresh (`Ctrl+R`). A local development server is useful for features such as `fetch()`, but not required for basic pages.

### HTML boilerplate

In VS Code, type `!` in an HTML file and accept the Emmet suggestion to generate the basic document structure (if permitted).

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Website</title>
    <link rel="stylesheet" href="style.css">
    <script src="script.js" defer></script>
</head>
<body>
    <h1>Welcome!</h1>
    <p>My first website.</p>
</body>
</html>
```

- `head` contains metadata, the tab title and resource links; `body` contains page content.
- `viewport` enables the intended mobile viewport sizing.
- `defer` runs an external classic script after the HTML is parsed.
- Use `lang="cs"` for a Czech-language page.

## 2. HTML

### Essential elements

| Element | Purpose | Example |
| --- | --- | --- |
| `h1`–`h6` | Headings, in logical order | `<h1>Title</h1>` |
| `p` | Paragraph | `<p>Hello</p>` |
| `strong` | Important text | `<strong>Important</strong>` |
| `em` | Emphasis | `<em>Really</em>` |
| `div` | Generic block container | `<div class="card">...</div>` |
| `span` | Generic inline container | `<span class="price">100 Kč</span>` |
| `a` | Link | `<a href="about.html">About</a>` |
| `img` | Image | `<img src="photo.jpg" alt="A mountain">` |
| `br`, `hr` | Line break, thematic divider | `<br>` / `<hr>` |
| `button` | Action control | `<button type="button">Click</button>` |
| `input` | Input field | `<input type="text">` |
| `ul`, `ol`, `li` | Unordered/ordered list and item | `<ul><li>Item</li></ul>` |
| `label` | Accessible form label | `<label for="email">Email</label>` |
| `form` | Group of form controls | `<form>...</form>` |
| `textarea` | Multiline input | `<textarea rows="4"></textarea>` |
| `select`, `option` | Dropdown | `<select><option>One</option></select>` |
| `details`, `summary` | Native expandable section | `<details><summary>More</summary>Text</details>` |

Void elements (`img`, `input`, `br`, `hr`, `meta`, `link`) have no closing tag. Nest elements correctly: `<p><strong>Text</strong></p>`.

### Attributes

```html
<p id="intro" class="description highlighted">Hello</p>
```

| Attribute | Meaning |
| --- | --- |
| `id` | Unique identifier within a page |
| `class` | Reusable styling/behaviour identifier; multiple classes separated by spaces |
| `href` | Link destination |
| `src` | Resource location |
| `alt` | Text alternative for images (empty for purely decorative images) |
| `type` | Kind of input or button |
| `name` | Name used when submitting a form |
| `value` | Input's initial value or submitted option value |
| `placeholder` | Input hint, not a replacement for a label |
| `required` | Requires a valid non-empty field where applicable |
| `disabled` | Disables an applicable form control |

### Semantic page structure

```html
<header>
    <h1>My Website</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#contact">Contact</a>
    </nav>
</header>
<main>
    <section id="home">
        <h2>About</h2>
        <p>Welcome to my website.</p>
    </section>
    <section id="contact">
        <h2>Contact</h2>
        <a href="mailto:hello@example.com">Email us</a>
    </section>
</main>
<footer>© My Website</footer>
```

`header` = introductory content; `nav` = navigation; `main` = primary content; `section` = thematic group; `article` = self-contained content; `aside` = related content; `footer` = closing information. CSS controls their visual layout.

### Links and paths

```html
<a href="https://example.com">External website</a>
<a href="about.html">Another page</a>
<a href="#contact">Jump to an element with id="contact"</a>
<a href="https://example.com" target="_blank" rel="noopener">New tab</a>
<img src="images/photo.jpg" alt="Forest trail">
```

`./` means the current directory; `../` means its parent. Prefer relative paths for portable projects (especially GitHub Pages project sites). Match file names and capitalization exactly.

### Forms

```html
<form id="contact-form">
    <label for="email">Email</label>
    <input id="email" name="email" type="email" required>

    <label for="message">Message</label>
    <textarea id="message" name="message" required></textarea>

    <button type="submit">Send</button>
</form>
```

A form does not automatically send email or save data. It requires a backend, a permitted third-party service or client-side handling. Inside a form, set `type="button"` for buttons that should not submit it.

### Tables

```html
<table>
    <caption>Prices</caption>
    <thead><tr><th scope="col">Product</th><th scope="col">Price</th></tr></thead>
    <tbody><tr><td>Book</td><td>100 Kč</td></tr></tbody>
</table>
```

Use tables for tabular data, not general page layout. HTML comments: `<!-- comment -->`.

## 3. CSS

### Syntax and selectors

```css
p { color: gray; }             /* element */
.card { background: white; }   /* class */
#intro { font-size: 20px; }    /* ID */
nav a { color: white; }        /* descendant */
nav > a { padding: 8px; }     /* direct child */
.card.active { opacity: 1; }  /* both classes */
h1, h2 { line-height: 1.2; }   /* either selector */
button:hover { color: blue; } /* pointer hover */
button:focus-visible { outline: 2px solid blue; }
```

CSS declaration syntax: `property: value;`. Comments: `/* comment */`.

When rules conflict, CSS uses the cascade (including importance, specificity and source order). For ordinary author rules in the same layer, IDs outrank classes, which outrank element selectors; equally specific later rules win. Avoid using `!important` as a default fix.

### Essential properties

| Property | Example | Purpose |
| --- | --- | --- |
| `color` | `#172033` | Text color |
| `background` | `#f5f7fb` | Background |
| `font-family` | `Arial, sans-serif` | Typeface |
| `font-size` | `1rem` | Text size |
| `font-weight` | `700` | Weight |
| `line-height` | `1.5` | Line spacing |
| `text-align` | `center` | Inline content alignment |
| `text-decoration` | `none` | Underline etc. |
| `width` / `max-width` | `100%` / `1100px` | Element width / limit |
| `min-height` | `100vh` | Minimum height |
| `margin` | `16px auto` | Outside spacing |
| `padding` | `12px 24px` | Inside spacing |
| `border` | `1px solid #ddd` | Border |
| `border-radius` | `12px` | Rounded corners |
| `box-shadow` | `0 4px 16px #0002` | Shadow |
| `display` | `flex`, `grid`, `none` | Layout / visibility |
| `gap` | `16px` | Space between layout items |
| `overflow` | `auto` | Overflow behaviour |
| `object-fit` | `cover` | Image fitting |
| `opacity` | `0.5` | Whole-element opacity |
| `cursor` | `pointer` | Pointer appearance |
| `transition` | `background 0.2s` | Smooth property change |
| `transform` | `translateY(-2px)` | Visual transformation |

### Box model

```text
+----------------- MARGIN -----------------+
|  +-------------- BORDER --------------+  |
|  |  +----------- PADDING ----------+  |  |
|  |  |           CONTENT            |  |  |
|  |  +------------------------------+  |  |
|  +------------------------------------+  |
+------------------------------------------+
```

- Padding = inside border; margin = outside border; gap = spacing between flex/grid items.
- `box-sizing: border-box` makes the declared width include padding and border.
- Shorthand order: top, right, bottom, left (clockwise). Two values = vertical, horizontal.

```css
* { box-sizing: border-box; }
body {
    margin: 0;
    font-family: system-ui, sans-serif;
    line-height: 1.5;
    color: #172033;
    background: #f5f7fb;
}
img { max-width: 100%; height: auto; }
```

### Units and colors

| Unit | Meaning |
| --- | --- |
| `px` | CSS pixels |
| `%` | Relative to a property-dependent reference (often parent width) |
| `rem` | Root font size; commonly 16px by default |
| `em` | Relative to font size (for `font-size`, relative to inherited font size) |
| `vw`, `vh` | Percentage of viewport width / height |
| `fr` | Fraction of available Grid track space |

Colors: `red`, `#2563eb`, `rgb(37, 99, 235)`, `rgba(0, 0, 0, 0.2)`.

### CSS variables

```css
:root {
    --primary: #2563eb;
    --surface: #ffffff;
    --radius: 12px;
}
.card {
    background: var(--surface);
    border-radius: var(--radius);
}
a { color: var(--primary); }
```

### Display and positioning

| Value | Meaning |
| --- | --- |
| `display: block` | Starts a new line; usually fills available width |
| `display: inline` | Flows within text |
| `display: inline-block` | Inline placement with controllable width and height |
| `display: none` | Removes element from layout |
| `position: relative` | Normal flow; establishes a positioning reference for absolute descendants |
| `position: absolute` | Out of normal flow; positioned relative to its containing block |
| `position: fixed` | Usually positioned relative to viewport |
| `position: sticky` | Sticks at a specified offset within its scrolling context |

```css
.parent { position: relative; }
.badge { position: absolute; top: 8px; right: 8px; }
nav { position: sticky; top: 0; z-index: 10; }
```

Avoid using absolute positioning for entire layouts. Use Flexbox or Grid instead.

## 4. Layout: Flexbox and Grid

### Flexbox (one main dimension)

Apply the layout to the **parent**; its direct children become flex items.

```css
.container {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
    flex-wrap: wrap;
}
```

| Property | What it controls |
| --- | --- |
| `flex-direction: row / column` | Main axis |
| `justify-content: center` | Align items along main axis |
| `justify-content: space-between` | Spread items along main axis |
| `align-items: center` | Align items along cross axis |
| `align-items: stretch` | Stretch eligible items along cross axis |
| `flex-wrap: wrap` | Allow items to flow onto more lines |
| `gap: 16px` | Item spacing |
| `flex: 1` | Item grows/shrinks to share available space |

```text
ROW (default):    justify-content →   align-items ↓
COLUMN:           justify-content ↓   align-items →
```

Center content both horizontally and vertically:

```css
.center {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
```

### Grid (rows and columns)

```css
.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
}
```

Automatic responsive columns:

```css
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 240px), 1fr));
    gap: 16px;
}
```

Center a single item in a grid:

```css
.center { display: grid; place-items: center; min-height: 100vh; }
```

## 5. Responsive design

### Center a page container

```css
.container {
    width: 90%;
    max-width: 1100px;
    margin-inline: auto;
}
```

### Mobile-first media queries

```css
.cards {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
}
@media (min-width: 600px) {
    .cards { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 900px) {
    .cards { grid-template-columns: repeat(3, 1fr); }
}
```

For desktop-first rules, use `@media (max-width: 600px)`. Avoid fixed widths wider than a phone. Keep `meta viewport`, make images fluid, and test using browser responsive mode.

## 6. JavaScript

JavaScript is case-sensitive. Use the browser Console to test short expressions.

### Variables, types and operators

```js
const name = "Alex";       // string, binding cannot be reassigned
let score = 0;             // number, can be reassigned
const isReady = true;      // boolean
const items = ["A", "B"]; // array
const user = { name: "Alex", age: 18 }; // object
score += 1;
console.log(`Hello ${name}, score: ${score}`);
```

`const` prevents reassignment, not mutation of arrays or objects. Use `===` and `!==` for strict comparisons; `=` assigns a value.

| Operator | Meaning |
| --- | --- |
| `+ - * / %` | Arithmetic; `%` remainder |
| `===` / `!==` | Strict equal / not equal |
| `> >= < <=` | Comparisons |
| `&&` / `\|\|` / `!` | AND / OR / NOT |
| `+=` / `++` | Add and assign / increment |

### Conditions, loops and functions

```js
if (score >= 10) {
    console.log("You won!");
} else if (score > 0) {
    console.log("Keep going");
} else {
    console.log("Start playing");
}

for (const item of items) {
    console.log(item);
}

function add(a, b) {
    return a + b;
}
console.log(add(2, 3)); // 5
```

### DOM: select elements and change the page

```html
<h1 id="heading">Welcome</h1>
<button id="btn" type="button">Change heading</button>
```

```js
const heading = document.getElementById("heading");
const button = document.querySelector("#btn");
button.addEventListener("click", () => {
    heading.textContent = "Hello!";
});
```

| Method / property | Purpose |
| --- | --- |
| `document.getElementById("id")` | Select one element by ID (no `#`) |
| `document.querySelector(".card")` | First matching CSS selector |
| `document.querySelectorAll(".card")` | All matching elements |
| `.textContent = "Text"` | Replace text safely |
| `.value` | Read or set input value |
| `.style.color = "red"` | Change inline CSS |
| `.classList.add("active")` | Add a class |
| `.classList.remove("active")` | Remove a class |
| `.classList.toggle("active")` | Toggle a class |
| `.classList.contains("active")` | Check for a class |
| `.hidden = true` | Hide an element (normally) |
| `document.createElement("li")` | Create an element |
| `.append(element)` | Insert a child |
| `.remove()` | Remove element |
| `.addEventListener("click", fn)` | Respond to an event |

Use `textContent` for user-provided text. Do not insert untrusted content with `innerHTML`.

### Events

| Event | When it occurs |
| --- | --- |
| `click` | Activation/click |
| `input` | User changes an input value |
| `change` | Value change is committed |
| `submit` | Form submission |
| `keydown` | Key is pressed |
| `DOMContentLoaded` | HTML parsing and deferred scripts complete |

```js
const form = document.querySelector("#contact-form");
form.addEventListener("submit", (event) => {
    event.preventDefault(); // don't navigate/reload
    const email = document.querySelector("#email").value;
    console.log(email);
    // Demo only; no message is actually sent.
});
```

### Arrays, numbers, timing and storage

```js
const fruits = ["Apple", "Pear"];
fruits.push("Orange");
console.log(fruits.length); // 3
console.log(fruits[0]);     // Apple (index starts at 0)

const input = document.querySelector("#quantity");
// input values are strings; check emptiness before conversion
if (input && input.value.trim() !== "") {
    const number = Number(input.value);
    if (Number.isFinite(number)) console.log(number * 2);
}

setTimeout(() => console.log("After 1 second"), 1000);
const timer = setInterval(() => console.log("Tick"), 1000);
clearInterval(timer); // stop repeating

localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme");
```

`localStorage` stores strings in the browser, not a server. Use `JSON.stringify()` / `JSON.parse()` for structured data; do not store passwords or secrets there. Storage behaviour with `file://` URLs is not guaranteed; use a local server for reliable testing.

JavaScript comments: `// single line` or `/* multi-line */`.

## 7. Useful recipes

These are independent examples. Combine the relevant HTML, CSS and JavaScript with your own project; do not paste every example into one file indiscriminately.

### Navigation bar

```html
<nav class="navbar">
    <a class="brand" href="#home">My Site</a>
    <div class="links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
    </div>
</nav>
```

```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 16px;
    padding: 16px 5%;
    background: #172033;
}
.links { display: flex; flex-wrap: wrap; gap: 16px; }
.navbar a { color: white; text-decoration: none; }
.navbar a:hover { text-decoration: underline; }
.brand { font-weight: bold; }
```

Give each linked section a matching ID, such as `id="about"`.

### Card with an image

```html
<article class="card">
    <img src="images/photo.jpg" alt="A mountain landscape">
    <div class="card-content">
        <h2>Explore nature</h2>
        <p>Discover new places.</p>
        <a href="about.html">Learn more</a>
    </div>
</article>
```

```css
.card {
    background: white;
    border-radius: 12px;
    box-shadow: 0 4px 16px #0002;
    overflow: hidden;
}
.card img { display: block; width: 100%; aspect-ratio: 16 / 9; object-fit: cover; }
.card-content { padding: 20px; }
.card h2 { margin-top: 0; }
```

### Hero section and gradient

```css
.hero {
    background: linear-gradient(135deg, #172033, #2563eb);
    color: white;
    padding: 80px 20px;
    text-align: center;
}
.hero h1 { font-size: clamp(2rem, 5vw, 4rem); }
```

`clamp(minimum, preferred, maximum)` makes a value fluid within limits.

### Styled button and hover effect

```css
button, .button {
    display: inline-block;
    border: 0;
    border-radius: 8px;
    padding: 12px 24px;
    background: #2563eb;
    color: white;
    font: inherit;
    text-decoration: none;
    cursor: pointer;
    transition: background 0.2s, transform 0.2s;
}
button:hover, .button:hover {
    background: #1d4ed8;
    transform: translateY(-2px);
}
button:focus-visible, .button:focus-visible {
    outline: 3px solid #f59e0b;
    outline-offset: 3px;
}
```

Use a real `button` for an action and an `a` element for navigation. Do not rely on hover for essential functionality on touchscreens.

### Show / hide content

```html
<button id="toggle" type="button" aria-controls="panel" aria-expanded="false">Show details</button>
<p id="panel" hidden>Extra information.</p>
```

```js
const toggle = document.querySelector("#toggle");
const panel = document.querySelector("#panel");
toggle.addEventListener("click", () => {
    panel.hidden = !panel.hidden;
    toggle.setAttribute("aria-expanded", String(!panel.hidden));
    toggle.textContent = panel.hidden ? "Show details" : "Hide details";
});
```

For simpler expandable content, use native HTML `details` and `summary` instead.

### Dark mode toggle

```html
<button id="theme-toggle" type="button">Toggle dark mode</button>
```

```css
:root { --bg: #f5f7fb; --text: #172033; --surface: #fff; }
:root.dark { --bg: #111827; --text: #f9fafb; --surface: #1f2937; }
body { background: var(--bg); color: var(--text); }
.card { background: var(--surface); }
```

```js
const root = document.documentElement;
root.classList.toggle("dark", localStorage.getItem("theme") === "dark");
document.querySelector("#theme-toggle").addEventListener("click", () => {
    const dark = root.classList.toggle("dark");
    localStorage.setItem("theme", dark ? "dark" : "light");
});
```

This example assumes browser storage is available and the page is served over HTTP(S).

### Counter

```html
<p id="count" aria-live="polite">0</p>
<button id="increment" type="button">+1</button>
```

```js
let count = 0;
document.querySelector("#increment").addEventListener("click", () => {
    count++;
    document.querySelector("#count").textContent = count;
});
```

### Native popup dialog

```html
<button id="open-dialog" type="button">Open</button>
<dialog id="popup">
    <h2>Hello!</h2>
    <p>This is a popup.</p>
    <form method="dialog"><button>Close</button></form>
</dialog>
```

```js
document.querySelector("#open-dialog").addEventListener("click", () => {
    document.querySelector("#popup").showModal();
});
```

```css
dialog { border: 0; border-radius: 12px; padding: 24px; max-width: 90%; }
dialog::backdrop { background: #0008; }
```

## 8. Debugging and common mistakes

### Browser developer tools

On desktop, press `F12` or `Ctrl+Shift+I` (Windows/Linux), or use the browser menu. On macOS, the equivalent is typically `Cmd+Option+I`.

| Tab / feature | Use |
| --- | --- |
| Elements / Inspector | Inspect HTML, CSS and box model; temporarily edit styles |
| Console | Read JavaScript errors and run commands |
| Network | Find missing images, stylesheets and scripts (404 errors) |
| Device toolbar | Test phone/tablet screen widths |
| Application / Storage | Inspect local storage |

Inspector edits are temporary. Apply working changes to your source files and save them.

### Troubleshooting table

| Problem | Check |
| --- | --- |
| CSS not applying | `<link>` path; correct file name; missing `}`; matching selector; cascade |
| JS not working | `<script>` path; `defer`; Console errors; correct IDs; case sensitivity |
| `Cannot read properties of null` | Element doesn't exist or script runs too early |
| Image not showing | `src` path and capitalization; actual image format; Network tab |
| Button reloads page | Set `type="button"`, or handle the form `submit` event |
| Flexbox not working | Apply `display: flex` to parent, not individual child |
| Flexbox alignment wrong | Main and cross axes change with `flex-direction` |
| Content overflowing | Fixed widths, long text, missing wrap, oversized images |
| Box too wide | Use `box-sizing: border-box` and check padding/borders |
| Link jumps nowhere | `href="#name"` must match an element with `id="name"` |
| Page looks old after edit | Save file and refresh; try hard reload (`Ctrl+Shift+R`) |
| Works locally but not on GitHub Pages | Case-sensitive paths; avoid root-relative asset paths on project sites |

Debug one problem at a time: reproduce → inspect → change one thing → test again.

### Easy-to-confuse syntax

| Remember | Not this |
| --- | --- |
| `.card` for class, `#card` for ID | `card` for a class |
| `padding` inside; `margin` outside | Reversing them |
| `display: flex;` | `position: flex;` |
| `border-radius: 8px;` | `corner-radius` |
| `button:hover` | `button.hover` (a class selector) |
| `@media (max-width: 600px)` | `@screen` |
| `document.getElementById("btn")` | Passing `"#btn"` to `getElementById` |
| `document.querySelector("#btn")` | Forgetting the selector prefix |
| `.textContent = "Hello"` | Calling `.textContent()` |
| `score === 5` | `score = 5` in a comparison |
| `<img src="photo.jpg" alt="...">` | `<img href="photo.jpg">` |

## 9. Competition checklist

### Build in this order

1. Read the brief and identify required content, functionality and submission format.
2. Create the files, connect CSS and JS, confirm the page loads.
3. Build the complete semantic HTML structure and required content.
4. Add typography, colors, spacing and the main layout.
5. Make the layout responsive; add only useful interactions.
6. Test all links/buttons/forms and inspect the Console.
7. Verify the final submission opens correctly from its own folder.

### Final checks

- [ ] All required features from the brief are implemented.
- [ ] Page title, language and viewport metadata are correct.
- [ ] Headings are meaningful and in logical order.
- [ ] Text is readable, contrast is sufficient, design is consistent.
- [ ] Layout works on both mobile and desktop, without unintended horizontal scroll.
- [ ] Images have appropriate alt text; interactive controls have accessible names.
- [ ] Keyboard navigation and visible focus work.
- [ ] Buttons and links behave as intended; demo forms don't claim to send real data.
- [ ] No unexpected errors in the browser Console or missing local assets.
- [ ] No unnecessary frameworks, credentials, or personal data in submitted files.
- [ ] External code, fonts, assets and references comply with the challenge rules.

**Design defaults:** use a consistent spacing scale (8, 16, 24, 32px), one or two typefaces, one accent color, readable body text, a constrained content width and clear visual hierarchy. Finish required features before optional animations.

## 10. Documentation and search queries

Use regular documentation and existing non-AI references. Follow the event's rules for copying code, using libraries and bringing notes.

| Resource | Best for |
| --- | --- |
| [W3Schools HTML](https://www.w3schools.com/html/) | Beginner syntax and examples |
| [W3Schools CSS](https://www.w3schools.com/css/) | Styling reference |
| [W3Schools JavaScript](https://www.w3schools.com/js/) | Basic scripting |
| [W3Schools How To](https://www.w3schools.com/howto/) | Specific UI components |
| [MDN Web Docs](https://developer.mozilla.org/en-US/) | Detailed web-platform reference |
| [MDN CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference) | CSS properties and syntax |
| [CSS-Tricks Flexbox guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) | Layout diagrams and terminology |
| [Flexbox Froggy](https://flexboxfroggy.com/) | Flexbox practice |
| [Stack Overflow](https://stackoverflow.com/) | Specific errors and troubleshooting |
| [HTML validator](https://validator.w3.org/) | Checking HTML markup |
| [Google Fonts](https://fonts.google.com/) | Fonts, if allowed |
| [Lucide](https://lucide.dev/icons/) | Icons, if allowed |
| [Coolors](https://coolors.co/) | Color palettes, if allowed |

### Search phrases

| Goal | Search query |
| --- | --- |
| Find an HTML tag | `MDN HTML [tag]` |
| Connect CSS | `HTML link external stylesheet` |
| Center a div | `CSS flexbox center div` |
| Create columns | `CSS grid responsive auto fit minmax` |
| Make a navigation bar | `W3Schools responsive navbar` |
| Style cards | `CSS card layout example` |
| Make rounded corners | `CSS border radius MDN` |
| Add hover effects | `CSS hover transition example` |
| Make a mobile layout | `CSS media query max width` |
| Handle button clicks | `MDN addEventListener click` |
| Get an input value | `JavaScript input value MDN` |
| Toggle a theme | `JavaScript classList toggle` |
| Create a popup | `MDN HTML dialog showModal` |
| Fix an error | Search its exact Console error text + `JavaScript` |

---

**Last-minute memory aid:** HTML = structure, CSS = appearance, JS = behaviour. Class = `.`, ID = `#`, padding = inside, margin = outside, Flexbox = parent layout, `justify-content` = main axis, `align-items` = cross axis, `:hover` = pointer hover, `@media` = conditional styles, `addEventListener` = interaction, `F12` = debugging.
