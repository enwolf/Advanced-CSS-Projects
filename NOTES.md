# Advanced CSS Course Notes

Course-wide learning notes from **Advanced CSS and Sass: Flexbox, Grid, Animations and More!**

These notes focus on CSS concepts, design principles, and development practices that apply across the course projects rather than implementation details specific to one project.

The course organizes good HTML/CSS development around three main pillars:

## Three Pillars of Good HTML and CSS

### 1. Responsive Design

Building layouts that adapt properly to different screen sizes and devices.

Topics include:

- Fluid layouts
- Media queries
- Responsive images
- Correct units
- Desktop-first vs. mobile-first design

### 2. Maintainable and Scalable Code

Writing HTML and CSS that remains understandable, reusable, and manageable as a project grows.

Topics include:

- Clean code
- Easy-to-understand code
- Designing for growth
- Reusable code
- How to organize files
- How to name classes
- How to structure HTML

### 3. Web Performance

Building pages efficiently so they load and run well.

Topics include:

- Fewer HTTP requests
- Less code
- Compressing code
- Using a CSS preprocessor
- Using fewer images where appropriate
- Compressing images

## How the Browser Processes HTML and CSS

### High-Level Model

```text
HTML
 ↓
Parse HTML
 ↓
DOM
  \
   \
    +----> Render Tree ----> Layout / Visual Formatting ----> Rendered Page
   /
  /
CSS
 ↓
Parse CSS
 ↓
Cascade
 ↓
Process Final CSS Values
 ↓
CSSOM
```

- **DOM** = browser representation of the HTML structure.
- **CSSOM** = browser representation of the processed CSS.
- DOM + CSSOM are used to create the **render tree**.
- The render tree is then used for layout and visual rendering.

### Loading CSS

When the HTML parser encounters:

```html
<link rel="stylesheet" href="css/style.css">
```

the browser can begin loading and parsing the CSS while HTML parsing continues.

```text
HTML parsing
     ↓
Find stylesheet
     ↓
Load / parse CSS
```

HTML and CSS processing can therefore overlap rather than happening as two completely separate steps.

### The Cascade

Multiple CSS declarations can apply to the same property:

```css
p {
    color: blue;
}

.text {
    color: red;
}
```

The **cascade** determines which declaration wins.

Factors include:

- source of the declaration
- specificity
- source order
- other cascade rules

Mental model:

> **Cascade = decide which CSS value wins.**

### Processing Final CSS Values

After the cascade determines which declaration wins, the browser still has to turn that winning CSS value into something it can actually use for layout and rendering.

For many layout-related properties, this means resolving percentages and CSS units into concrete usable measurements, often CSS pixel values.

Different values need different information from the current page before they can be resolved:

- `%` depends on another relevant dimension, such as the size of a containing block.
- `em` depends on a font size.
- `rem` depends on the root element's font size.
- `vh` and `vw` depend on the viewport dimensions.
- `px` is already expressed as a CSS pixel, so it does not need the same kind of relative calculation.
- inherited values may depend on values coming from parent elements.
- some values depend on the surrounding layout and available space.

The browser resolves these values using the context of the current page so they can be used for layout and rendering.

For example:

```css
margin-left: 50%;
```

`50%` is not one fixed number of pixels. The browser has to calculate what `50%` means based on the relevant containing block and available space.

```text
Cascade
   ↓
margin-left: 50% wins
   ↓
Browser evaluates what 50% means in the current layout
   ↓
Concrete usable value
   ↓
For example: 320px
```

That final pixel amount can change depending on the available space, so the same `50%` declaration may produce a different result on a phone, tablet, laptop, or desktop.

Not every CSS value literally becomes pixels, but for many layout calculations the browser eventually needs concrete dimensions and positions it can use to draw the page.

Mental model:

> **Cascade = which value wins.**  
> **Final value processing = turn that winning value into something the browser can actually use for layout and rendering.**

### CSSOM

**CSSOM** stands for **CSS Object Model**.

```text
HTML → DOM
CSS  → CSSOM
```

- **DOM** = page structure.
- **CSSOM** = processed styling information.

CSSOM was a new term even though the DOM was already familiar.

### Render Tree

```text
DOM + CSSOM
     ↓
 Render Tree
     ↓
 Layout
     ↓
 Rendered Page
```

The render tree combines the relevant page structure and styling information needed to visually lay out and render the page.

### CSS Processing Pipeline

```text
Load CSS
   ↓
Parse CSS
   ↓
Resolve conflicts with the cascade
   ↓
Process final CSS values
   ↓
CSSOM
   ↓
Combine with DOM
   ↓
Render Tree
   ↓
Layout / Rendering
```

### How the Cascade Chooses a Winning CSS Declaration

The **cascade** is the process the browser uses to resolve conflicts when more than one CSS declaration applies to the same property on the same element.

A useful mental model is:

```text
Multiple declarations apply
        ↓
Browser needs a winner
        ↓
Cascade resolves the conflict
        ↓
1. Importance
        ↓
2. Specificity
        ↓
3. Source Order
```

Each step is only needed if the previous step does not already determine a winner.

---

#### 1. Importance

The browser first compares the **importance** of the competing declarations.

The course presents the basic importance order as:

```text
Highest priority
      ↓
User !important declarations
Author !important declarations
Author declarations
User declarations
Default browser declarations
      ↓
Lowest priority
```

**Author declarations** are the CSS written for the website.

`!important` can be added to a declaration to give it a higher level of importance:

```css
.button {
    background-color: blue !important;
}
```

This can allow that declaration to beat a normal declaration with a more specific selector:

```css
#nav .pull-right .button {
    background-color: green;
}
```

Even though the second selector is more specific, the first declaration is `!important`, so importance is resolved before specificity is considered.

Mental model:

> **Importance is checked before asking which selector is more specific.**

---

#### 2. Specificity

If competing declarations have the same importance, the browser compares their **specificity**.

Specificity measures how specifically a selector identifies an element.

The course represents specificity using four values:

```text
(Inline, IDs, Classes, Elements)
```

The categories are compared from strongest to weakest:

```text
Highest weight
     ↓
Inline styles
IDs
Classes, pseudo-classes, attributes
Elements, pseudo-elements
     ↓
Lowest weight
```

A useful way to visualize the specificity of several selectors is:

```text
+--------------------------------+--------+-----+---------+----------+----------------+
| Selector                       | Inline | IDs | Classes | Elements | Specificity    |
+--------------------------------+--------+-----+---------+----------+----------------+
| .button                        |   0    |  0  |    1    |    0     | (0, 0, 1, 0)   |
+--------------------------------+--------+-----+---------+----------+----------------+
| nav#nav div.pull-right .button |   0    |  1  |    2    |    2     | (0, 1, 2, 2)   |
+--------------------------------+--------+-----+---------+----------+----------------+
| a                              |   0    |  0  |    0    |    1     | (0, 0, 0, 1)   |
+--------------------------------+--------+-----+---------+----------+----------------+
| #nav a.button:hover            |   0    |  1  |    2    |    1     | (0, 1, 2, 1)   |
+--------------------------------+--------+-----+---------+----------+----------------+
```

The simplest examples show how the score is built:

- `.button` contains one class, giving `(0, 0, 1, 0)`.
- `a` contains one element selector, giving `(0, 0, 0, 1)`.

More complex selectors are counted the same way.

For example:

```css
nav#nav div.pull-right .button
```

contains:

- 0 inline styles
- 1 ID: `#nav`
- 2 classes: `.pull-right` and `.button`
- 2 elements: `nav` and `div`

giving:

```text
(0, 1, 2, 2)
```

Another selector:

```css
#nav a.button:hover
```

contains:

- 0 inline styles
- 1 ID: `#nav`
- 2 class-level selectors: `.button` and `:hover`
- 1 element: `a`

giving:

```text
(0, 1, 2, 1)
```

The specificity values should be treated as a **comparison structure**, not as numbers that are simply added together.

The browser compares the values from left to right:

```text
Inline
  ↓ tie?
IDs
  ↓ tie?
Classes
  ↓ tie?
Elements
```

For example:

```text
              Inline   IDs   Classes   Elements
                 ↓      ↓       ↓         ↓
First:          (0,     1,      2,        2)
Second:         (0,     1,      2,        1)
                 =      =       =         ↑
                                      2 wins
```

So:

```text
(0, 1, 2, 2)  ← wins
(0, 1, 2, 1)
```

The first three categories are tied, so the browser reaches the element count. Because `2` is greater than `1`, the first selector has the higher specificity.

Mental model:

> **Specificity is compared category by category from strongest to weakest, not by adding everything into one total score.**

---

#### 3. Source Order

If two declarations have the **same importance and the same specificity**, the browser finally uses **source order** as the tiebreaker.

```text
Same importance?
       ↓
Same specificity?
       ↓
Compare source order
       ↓
Later declaration wins
```

For example:

```css
.button {
    color: blue;
}

.button {
    color: red;
}
```

Both declarations have the same importance and specificity, so:

```css
color: red;
```

wins because it appears later in the source code.

---

#### Cascade Decision Mental Model

```text
Multiple declarations affect the same property
                    ↓
             Compare importance
                    ↓
               Same level?
                    ↓
            Compare specificity
                    ↓
               Same specificity?
                    ↓
            Compare source order
                    ↓
          Later declaration wins
```

Or more simply:

> **Importance → Specificity → Source Order**

This explains why CSS rules sometimes appear to "override" one another: the browser is following a defined conflict-resolution process rather than choosing randomly.

> **Modern CSS note:** This is the core cascade model being taught in the course. Modern CSS also includes additional cascade features such as cascade layers, plus special precedence rules for animations and transitions. Those can be added to these notes when they become relevant.

#### Cascade and Specificity Summary

Key practical rules from the cascade and specificity model:

- `!important` gives a declaration very high priority, but it should generally be used as a **last resort** rather than as the normal way to solve specificity problems.
- Prefer writing selectors with the appropriate specificity instead of fighting the cascade with `!important`.
- Inline styles have very high specificity compared with normal stylesheet rules. Since we rarely write inline styles, this usually matters less in practice than it first sounds.
- Specificity categories do **not** combine into one total number:
  - 1 ID beats any number of classes.
  - 1 class beats any number of element selectors.
- The universal selector `*` adds no specificity:

```text
* → (0, 0, 0, 0)
```

- Prefer using clear specificity rather than relying on source order to make rules work.
- Source order should mainly act as the final tiebreaker when importance and specificity are equal.

A useful overall mental model is:

```text
Write selectors deliberately
        ↓
Let specificity express which rule should win
        ↓
Use source order only when specificity is tied
        ↓
Avoid !important unless there is a strong reason
```

> **Modern CSS note:** The course recommends loading your own stylesheet after third-party stylesheets so your rules can override equally specific rules through source order. That still works, but modern CSS also provides **cascade layers (`@layer`)**, which can give much more explicit control over stylesheet priority without depending entirely on load order.

##### Practical Specificity Example: When `:hover` Still Loses

A pseudo-class such as `:hover` does not automatically override the element's normal styling.

For example:

```css
#nav div.pull-right a.button {
    background-color: orangered;
}

#nav a.button:hover {
    background-color: yellow;
}
```

When the button is hovered, **both selectors match**.

Their specificity values are:

```text
#nav div.pull-right a.button
(0, 1, 2, 2)

#nav a.button:hover
(0, 1, 2, 1)
```

The hover selector includes `:hover`, which counts at the class/pseudo-class level, but the normal selector contains one additional element selector (`div`).

The first three specificity categories are tied:

```text
              Inline   IDs   Classes   Elements
Normal:         0       1       2         2
Hover:          0       1       2         1
                =       =       =         ↑
                                      Normal wins
```

So even while the button is hovered, the `orangered` declaration still wins.

The hover rule can be made more specific:

```css
#nav div.pull-right a.button:hover {
    background-color: green;
}
```

Its specificity becomes:

```text
(0, 1, 3, 2)
```

which is more specific than the normal rule:

```text
Normal: (0, 1, 2, 2)
Hover:  (0, 1, 3, 2)  ← wins
```

Mental model:

> **A state such as `:hover` does not automatically win. It still participates in the cascade like any other selector and must have enough specificity to override the competing declaration.**

## CSS Value Processing

Before a CSS value is actually rendered on the page, it can pass through several processing stages.

```text
Declared value
      ↓
Cascaded value
      ↓
Specified value
      ↓
Computed value
      ↓
Used value
      ↓
Actual value
```

## CSS Value Processing — Key Rules

- Every CSS property has an **initial value**, used when nothing is declared and no value is inherited.
- Browsers provide a root `font-size` for the page, commonly `16px`.
- Percentages and relative units are resolved using the value they depend on.
- `%` used for `font-size` is relative to the **parent's computed `font-size`**.
- In the course's length example, `%` is measured relative to the **parent's computed width**.
- `em` used for `font-size` is relative to the **parent's computed `font-size`**.
- `em` used for lengths is relative to the **current element's computed `font-size`**.
- `rem` is relative to the **document root's computed `font-size`**.
- `vh` and `vw` are based on percentages of the viewport's height and width.

A compact reference:

```text
% font-size  → parent's computed font-size
% length     → parent's computed width in the course example

em font-size → parent's computed font-size
em length    → current element's computed font-size

rem          → root computed font-size

vh           → viewport height
vw           → viewport width
```

> **Mental model:** A relative unit does not tell the browser a complete size by itself. It tells the browser **which other measurement to use as the reference for calculating that size**.

### 3. Specified Value

The **specified value** is the value the property will use after accounting for things such as defaulting when there is no cascaded value.

Every CSS property has an **initial value** that can be used if nothing is declared and there is no inherited value.

```text
+------------------+-----------------+-------------------+----------------+-------------------+---------------------+
| Processing Stage | Paragraph Width | Paragraph Padding | Root Font Size | Section Font Size | Paragraph Font Size |
+------------------+-----------------+-------------------+----------------+-------------------+---------------------+
| Declared         | 140px / 66%     | --                | --             | 1.5rem            | --                  |
| Cascaded         | 66%             | --                | 16px default   | 1.5rem            | --                  |
| Specified        | 66%             | 0px initial       | 16px           | 1.5rem            | 24px inherited      |
| Computed         | 66%             | 0px               | 16px           | 24px              | 24px                |
| Used             | 184.8px         | 0px               | 16px           | 24px              | 24px                |
| Actual           | 185px           | 0px               | 16px           | 24px              | 24px                |
+------------------+-----------------+-------------------+----------------+-------------------+---------------------+
```

This demonstrates several different parts of value processing at once:

- the cascade chooses `66%` instead of `140px`
- undeclared padding falls back to its initial value of `0px`
- the browser supplies a default root font size of `16px`
- `1.5rem` becomes `24px`
- the paragraph inherits the `24px` font size
- the percentage width remains `66%` until layout provides enough information
- the used width becomes `184.8px`
- the browser ultimately renders approximately `185px`

> **Mental model:** CSS values move from **what was written → what wins → what value applies → what that value means → what fits the layout → what can actually be rendered**.

## CSS Inheritance

Inheritance allows certain CSS property values to pass from **parent elements to their children**, which helps reduce repetition and makes CSS easier to maintain.

Properties related to text commonly inherit, including:

- `font-family`
- `font-size`
- `color`

The value that gets inherited is the property's **computed value**, not necessarily the value originally written in the CSS.

For example:

```css
body {
    font-size: 1.5rem;
}
```

If `1.5rem` computes to `24px`, child elements that inherit the font size receive the computed `24px` value.

Inheritance normally applies when the child does not declare its own value for that property.

Two useful keywords can control this behavior:

```css
color: inherit;
```

- `inherit` forces the property to use the value from its parent.

```css
color: initial;
```

- `initial` resets the property to its defined initial value.

> **Mental model:** Inheritance lets children reuse certain computed values from their parents unless they are given their own value.

## Box Model: `content-box` vs `border-box`

The `box-sizing` property determines whether the declared width and height of an element describe only its content area or also include its padding and borders.

![Comparison of content-box and border-box sizing](notes-assets/box-sizing.svg)

### `content-box` — Default Sizing Model

With the default `content-box` model, the declared width applies only to the content area. Padding and borders are added outside that width.

```text
declared width
= content width

total box width
= left border + left padding + content width + right padding + right border
```

For example:

```css
box-sizing: content-box;
width: 300px;
padding: 20px;
border: 5px solid;
```

The horizontal dimensions become:

```text
  5px  left border
 20px  left padding
300px  content
 20px  right padding
  5px  right border
-----
350px  total box width
```

The element's total width is therefore larger than its declared width.

### `border-box` — Inclusive Sizing Model

With `border-box`, the declared width includes the content, padding, and borders.

Using the same CSS declarations:

```css
box-sizing: border-box;
width: 300px;
padding: 20px;
border: 5px solid;
```

The meaning of the declared width changes:

```text
declared width
= content width + horizontal padding + horizontal borders
```

Instead of adding the padding and borders to the declared width, the browser subtracts them from the available content space:

```text
 300px  declared box width
- 40px  horizontal padding (20px × 2)
- 10px  horizontal borders (5px × 2)
------
 250px  available content width
```

The element's total width remains `300px`, but its content area becomes smaller to accommodate the padding and borders.

An important distinction is that `border-box` does **not** remove or reduce padding and borders in this example. It includes them within the declared width rather than adding them on top of it.

### Quick Comparison

Both examples use identical width, padding, and border declarations. Only the `box-sizing` property changes.

| Measurement            |   `content-box`   |   `border-box`    |
|:-----------------------|:-----------------:|:-----------------:|
| **Declared width**     |       300px       |       300px       |
| Content width          |       300px       |       250px       |
| Padding (left + right) |  20 + 20 = 40px   |  20 + 20 = 40px   |
| Border (left + right)  |   5 + 5 = 10px    |   5 + 5 = 10px    |
| **Total box width**    |     **350px**     |     **300px**     |


### Horizontal and Vertical Calculations

Remember that padding and borders contribute to both sides of a dimension:

```text
Horizontal:
    left padding + right padding
    left border  + right border

Vertical:
    top padding + bottom padding
    top border  + bottom border
```

The same box-sizing principles apply to both `width` and `height`.

Margins remain outside the border box in both sizing models and are not included in the declared width or height.

### Why Prefer `border-box`?

When designing layouts, it is generally easier to work with predictable element dimensions.

For example, if a column is intended to occupy `300px` of horizontal space, adding padding or borders should not unexpectedly increase its overall width.

With `border-box`, the browser adjusts the available content space instead.

This makes calculating column widths, spacing, and component dimensions considerably more intuitive.

### Mental Model

```text
content-box
    "Make my CONTENT this wide."

    Declared width + padding + borders
    = total box width


border-box
    "Make my WHOLE BOX this wide."

    Declared width - padding - borders
    = available content width
```

> **Mental model:** With `content-box`, the declared width determines the content width, and the box grows around it. With `border-box`, the declared width determines the box width, and the available content space adjusts to fit inside it.

## BEM Naming

BEM stands for:

```text
Block
Element
Modifier
```

The naming pattern is:

```text
block
block__element
block--modifier
```

Examples from Natours:

```text
header
→ block

header__logo-box
→ element inside the header block

btn
→ block

btn--white
→ modified version of the button block
```

> **Mental model:** `__` means “belongs to this block,” while `--` means “variation of this block.”

### Course Naming Caveat

The course uses:

```text
heading-primary--main
heading-primary--sub
```

for the two parts of the main heading.

In stricter BEM terminology, `--` usually means a **modifier**, while `__` usually means an **element that belongs to the block**.

So a stricter BEM interpretation might use:

```text
heading-primary__main
heading-primary__sub
```

The course convention is still useful for learning the overall BEM structure, so it makes sense to follow the project as taught while keeping that distinction in mind.

## Sass and SCSS

**Sass** is a CSS preprocessor that adds features on top of regular CSS to make stylesheets easier to organize, reuse, and maintain.

Some of the features Sass provides include:

- variables
- nesting
- operators
- partials and modules
- mixins
- functions
- extends
- control logic

The browser does **not** understand Sass directly. Sass code is processed first and compiled into normal CSS that the browser can use.

```text
SCSS
 ↓
Sass compiler
 ↓
CSS
 ↓
Browser
```

The course uses **SCSS**, which is the CSS-like syntax for Sass and uses `.scss` files.

For example, SCSS can contain:

```scss
$color-primary: #f9ed69;

nav {
    background-color: $color-primary;
}
```

Sass then generates ordinary CSS from it.

> **Mental model:** Sass gives us additional tools for writing and organizing CSS; the final result is still regular CSS that gets sent to the browser.

### How SCSS Compiles to CSS

SCSS is not sent directly to the browser. Sass processes it first and outputs normal CSS.

For example:

```scss
$color-primary: #f9ed69;

nav {
    background-color: $color-primary;

    &::after {
        content: "";
        clear: both;
        display: table;
    }
}
```

compiles to:

```css
nav {
    background-color: #f9ed69;
}

nav::after {
    content: "";
    clear: both;
    display: table;
}
```

A few important transformations happen during compilation:

```text
$variable
→ replaced with its value

nested selector
→ expanded into a normal CSS selector

&
→ represents the current parent selector

Sass function
→ calculated before the final CSS is produced
```

For example:

```scss
.btn-main {
    &:link {
        background-color: $color-secondary;
    }
}
```

becomes:

```css
.btn-main:link {
    background-color: #f08a5d;
}
```

> **Mental model:** SCSS gives us extra syntax for organizing and generating CSS, but the browser still receives ordinary CSS.

### Mixins, Extends, and Functions

Sass provides several different ways to reuse code.

#### Mixins

A mixin stores a reusable group of CSS declarations:

```scss
@mixin style-link-text($color) {
    text-decoration: none;
    text-transform: uppercase;
    color: $color;
}
```

It can then be inserted with:

```scss
@include style-link-text($color-text-dark);
```

Mixins can also accept parameters, allowing the same reusable styles to be customized with different values.

```text
@mixin
→ reusable CSS declarations

@include
→ insert those declarations here
```

#### Placeholders and `@extend`

A placeholder selector begins with `%`:

```scss
%btn-placeholder {
    padding: 10px;
    display: inline-block;
    width: $width-button;
}
```

Other selectors can reuse it with:

```scss
@extend %btn-placeholder;
```

Unlike a mixin, `@extend` does not simply copy the declarations into each selector. Sass combines selectors in the generated CSS so they share the same rule.

The `%` placeholder itself does not produce CSS unless something extends it.

```text
%mixin-like placeholder
        ↓
     @extend
        ↓
selectors share the generated CSS rule
```

#### Functions

A Sass function calculates and returns a value:

```scss
@function divide($a, $b) {
    @return $a / $b;
}
```
> **Modern Sass note:** The course uses the older `/` syntax for division, but modern Sass uses `math.div()` instead. This requires loading Sass's math module with `@use "sass:math";`, for example `@return math.div($a, $b);`.

That returned value can then be used inside another declaration:

```scss
margin: divide(60, 2) * 1px;
```

```text
mixin
→ produces CSS declarations

extend
→ shares an existing set of declarations between selectors

function
→ returns a value
```

> **Mental model:** Use a mixin when you want to insert reusable CSS, `@extend` when selectors should share a common rule, and a function when you need Sass to calculate and return a value.

### Local Sass / npm Setup

The course project now uses Sass installed locally through npm.

The course originally uses the older `node-sass` package, but this project uses the current `sass` package instead:

```powershell
npm install sass --save-dev
```

This adds Sass as a development dependency in `package.json`.

```text
package.json
→ records the dependency

node_modules/
→ contains the installed packages locally

package-lock.json
→ records the exact dependency versions
```

`node_modules/` is ignored by Git because it can be recreated with:

```powershell
npm install
```

The Sass compiler is run through an npm script:

```json
"compile:sass": "sass Natours/sass/main.scss Natours/css/style.css --watch"
```

Because `package.json` lives at the `Advanced-CSS-Projects` repo root, the paths include the `Natours/` directory.

```text
Natours/sass/main.scss
        ↓
      Sass
        ↓
Natours/css/style.css
```

`--watch` compiles immediately and then keeps running, recompiling the CSS whenever the SCSS changes.

```powershell
npm run compile:sass
```

> **Mental model:** npm manages the Sass tool; the npm script tells Sass which SCSS file to watch and which CSS file to generate.

### Restarting the Natours Development Setup

If VS Code, the terminals, or the computer are restarted, both the Sass watcher and live server need to be started again.

First open the repo root:

```powershell
cd "C:\Users\robin\Visual Studio Code Workspace\Advanced-CSS-Projects"
```

Then use two terminals.

**Terminal 1 — Sass compiler:**

```powershell
npm run compile:sass
```

This watches:

```text
Natours/sass/main.scss
        ↓
compiles changes
        ↓
Natours/css/style.css
```

**Terminal 2 — Live server:**

```powershell
npm start
```

This serves the Natours project and reloads the browser when files change.

```text
Terminal 1
Sass watcher
→ SCSS changes become CSS

Terminal 2
Live server
→ browser reloads when the generated CSS or HTML changes
```

Both commands should be run from:

```text
C:\Users\robin\Visual Studio Code Workspace\Advanced-CSS-Projects
```

There is no need to reinstall the packages after a normal restart. If `node_modules/` is ever missing, run:

```powershell
npm install
```

first to restore the dependencies from `package.json` / `package-lock.json`.

> **Mental model:** Sass updates the CSS; live-server updates the browser. Both processes need to be running while developing Natours.

`live-server` is also installed as a local development dependency:

```powershell
npm install live-server --save-dev
```

Rather than installing it globally, the project runs it through the `start` npm script:

```json
"start": "live-server Natours"
```

This keeps the development tooling attached to the project instead of installing it system-wide.

## Sass Architecture and Partials

Sass allows a stylesheet to be divided into smaller files organized by responsibility rather than keeping everything in one large stylesheet.

### Sass Partials

A **partial** is a Sass file intended to be included as part of a larger stylesheet rather than compiled into its own CSS file.

Partials use a leading underscore:

```text
_variables.scss
_mixins.scss
_functions.scss
```

### Importing Partials

When importing a partial, Sass allows both the leading `_` and the `.scss` extension to be omitted:

```scss
@import "abstracts/variables";
```

This imports:

```text
abstracts/_variables.scss
```

### Main Sass Entry Point

A project can use one main Sass file as the **entry point** for the stylesheet. This file imports the smaller partials, which Sass then combines when compiling the final CSS.

```text
Sass partials
     ↓
main.scss
     ↓
compiled style.css
     ↓
browser
```

This allows the Sass source to remain separated into smaller, more manageable files while the browser receives a single compiled CSS file.

### Organizing Sass by Responsibility

Sass files can be grouped into directories according to what they are responsible for. For example:

```text
sass/
├── abstracts/
│   ├── _functions.scss
│   ├── _mixins.scss
│   └── _variables.scss
├── base/
│   ├── _base.scss
│   ├── _animations.scss
│   ├── _typography.scss
│   └── _utilities.scss
├── components/
├── layout/
├── pages/
└── main.scss
```

This keeps related Sass code together and makes the overall stylesheet architecture easier to understand and maintain.

### `@import` vs Modern Sass

The course uses Sass `@import` to combine partials:

```scss
@import "abstracts/variables";
@import "base/base";
@import "pages/home";
```

`@import` is an older Sass approach. Modern Sass uses `@use` and `@forward` for managing Sass modules and dependencies.

The important architectural idea is:

> **Break the Sass source into smaller files organized by responsibility, then use a main entry point to assemble the stylesheet that gets compiled for the browser.**

### Sass Comment Styles

Sass supports two comment styles with different compilation behavior:

```scss
// Sass-only comment
/* Comment preserved in compiled CSS */
```

- `//` comments are removed when Sass compiles the file. Use these for source-code notes, explanations, learning notes, and other comments intended only for the Sass source.
- `/* ... */` comments are preserved in the generated CSS. Use these only when a comment is intentionally meant to remain in the compiled stylesheet.

**Mental model:**

> `//` → for us and the Sass source  
> `/* ... */` → for the generated CSS too

For this project, most explanatory comments should use `//` so they do not clutter the compiled CSS.

## Component-Oriented CSS Architecture

**Date:** December 12, 2026

### Thinking in Components

Rather than approaching a website as a collection of individually
styled elements, we can approach it as a collection of reusable
UI components.

A component defines a consistent appearance and behaviour that can
be reused throughout a website without duplicating its styling.

For example, once a card component has been designed, creating
additional cards should primarily involve changing their content
rather than writing additional CSS.

This encourages:

- Reusability
- Consistency
- Maintainability
- Separation of concerns
- Reduced code duplication

### Separation of Responsibilities

Different architectural layers should have distinct responsibilities.

| Layer | Responsibility |
| :--- | :--- |
| Page | Page-specific presentation and section styling |
| Layout | Positioning, alignment, and distribution of components |
| Components | Reusable appearance and behaviour |
| Typography | Consistent text styling |
| Utilities | Small, reusable styling adjustments |
| Variables | Centralized design values |

A reusable component should not unnecessarily depend on its
surrounding layout.

For example, a card component should ideally work within a float-based
grid, Flexbox, or CSS Grid without requiring its internal styling
to be rewritten.

> **Mental model:** The layout determines where a component belongs.
> The component determines how it looks and behaves.

### Parallels with Object-Oriented Programming

Although CSS is not an object-oriented programming language,
component-oriented CSS shares several familiar design principles.

| Programming Concept | CSS Architectural Parallel |
| :--- | :--- |
| Class definition | Reusable component styling |
| Object instance | Individual HTML component |
| Composition | Combining component, typography, and utility classes |
| Encapsulation | Organizing related styles within a dedicated partial |
| Separation of concerns | Independent layout and component responsibilities |
| Centralized configuration | Shared Sass variables |

These are conceptual parallels rather than literal equivalents.

CSS classes are not programming classes, and Sass partials provide
organizational separation rather than enforced encapsulation.

However, the underlying design philosophy is similar: define reusable
solutions, minimize unnecessary dependencies, and centralize shared
decisions.

### Centralized Design Configuration

Sass variables allow shared design values to be defined in one place
and reused throughout multiple components.

```scss
$color-primary: #55c57a;
$color-primary-light: #7ed56f;
$color-primary-dark: #28b485;
```

Instead of independently defining colours throughout the stylesheet,
components reference these shared values.

This creates a more consistent design and makes site-wide changes
considerably easier to maintain.

---

## Thinking in Property Interactions

**Date:** December 12, 2026

Understanding individual CSS properties is important, but many
visual effects emerge from the interaction of multiple properties.

For example, gradient-coloured text requires three properties
working together:

```scss
background-image: linear-gradient(to right, #7ed56f, #28b485);
background-clip: text;
color: transparent;
```

| Property | Contribution |
| :--- | :--- |
| `background-image` | Creates the gradient |
| `background-clip` | Restricts the background to the glyph shape |
| `color` | Removes the original text fill to reveal the gradient |

Other examples include:

- Positioning through `position: relative` and `position: absolute`.
- Animating state changes through `transition` and `transform`.
- Combining multiple background layers with transparent colours.
- Counteracting parent transformations with child transformations.

When investigating unexpected CSS behaviour, consider not only
individual property values but also how those properties interact
with one another and with surrounding elements.

> **Mental model:** Learn properties individually, but design and
> debug their behaviour collectively.

---

## Float Layout Mechanics and Grid Math

Float-based layout is an older approach to building page and component layouts. It is useful to understand because it appears in legacy CSS, even though modern layouts would usually use **Flexbox** or **CSS Grid** instead.

A floated element still uses the normal CSS box model, but its participation in normal document flow changes.

When child elements are floated, they do not contribute to the parent's height through normal flow in the usual way. This can cause the parent to appear collapsed.

A traditional solution is the **clearfix** pattern, which adds a cleared pseudo-element after the floated children so the parent contains the float layout correctly.

### Grid Gutters and Column Widths

For this style of equal-width grid, where one gutter sits between each adjacent pair of columns:

```text
number of gutters = number of columns - 1
```

For example:

```text
2 columns → 1 gutter
3 columns → 2 gutters
4 columns → 3 gutters
```

A single equal-width column can therefore be calculated as:

```text
(full row width - total gutter width) / number of columns
```

For a three-column layout:

```text
100% row width
- 2 gutters
÷ 3
=
width of one column
```

CSS `calc()` is useful here because it can combine relative values such as percentages with fixed or relative length values such as `rem`.

```css
calc((100% - 6rem) / 2)
```

The same idea can be expressed with Sass variables:

```scss
calc((100% - #{$gutter-horizontal}) / 2)
```

### Columns Spanning Multiple Grid Units

A column that spans several grid units must include both:

```text
the single-column widths being spanned
+
the gutters contained inside that span
```

For example:

```text
2-of-3
=
2 single-column widths
+
1 internal gutter
```

```text
3-of-4
=
3 single-column widths
+
2 internal gutters
```

General mental model:

```text
multi-column span
=
number of single-column widths
+
gutters contained between those columns
```

This is why a wider column cannot simply multiply the single-column width. The gutters that would normally separate those grid units must also be included in the final width.

### Useful Selectors from the Float Grid

#### `:not()`

The `:not()` pseudo-class excludes elements that match another selector.

For example:

```css
.row:not(:last-child)
```

selects `.row` elements that are **not** the last child of their parent.

This is useful for applying spacing between rows without adding unnecessary spacing after the final one.

The same pattern can be used for columns:

```scss
&:not(:last-child) {
    margin-right: $gutter-horizontal;
}
```

This adds a horizontal gutter after each column except the final child.

#### Attribute Selectors

Attribute selectors can target elements based on the value of one of their HTML attributes.

For example:

```css
[class^="col-"]
```

targets elements whose `class` attribute begins with:

```text
col-
```

This works well with a consistent grid naming convention such as:

```text
col-1-of-2
col-1-of-3
col-2-of-3
col-1-of-4
col-2-of-4
col-3-of-4
```

The `^=` operator means:

```text
starts with
```

Another related operator is:

```text
$=
```

which means:

```text
ends with
```

Using an attribute selector allows shared grid-column behavior to be defined once instead of repeating it for every individual column class.

### Sass Interpolation Inside `calc()`

Sass interpolation can be used to insert a Sass value into a CSS expression:

```scss
#{$gutter-horizontal}
```

For example:

```scss
calc((100% - 2 * #{$gutter-horizontal}) / 3)
```

The interpolation syntax:

```scss
#{}
```

has one job here:

> **Insert the Sass value into the generated CSS expression.**

It is **not** mathematical grouping.

The parentheses are what group the mathematical expression:

```scss
(
    (100% - 2 * #{$gutter-horizontal})
    / 3
)
```

Mental model:

```text
#{...}       → Sass interpolation / insert a value

(...)        → mathematical grouping
```

> **Modern Sass note:** The interpolation used here reflects the older Sass style taught by the course. Modern Dart Sass can generally use Sass variables directly inside calculations without `#{}` interpolation. The interpolation syntax is still useful to understand because it appears frequently in older Sass code.

### Modern CSS Note

Floats are still valid CSS and remain useful for their original purpose, such as allowing text to flow around content.

Using floats to build entire page or component layouts is now largely a **legacy layout technique**.

Modern layout would usually use:

```text
Flexbox
or
CSS Grid
```

The float-based grid remains useful to understand because it demonstrates:

- how floats affect normal flow
- why clearfix exists
- how gutters affect layout math
- how multi-column spans are calculated
- how `calc()` can combine different CSS units
- how pseudo-classes and attribute selectors can reduce repeated CSS

## Git Workflow and Best Practices

*Originally documented 2026-10-10 — expanded 2026-12-12*

Git is not simply a tool for uploading files to GitHub. It maintains a history of the project, allowing individual changes to be reviewed and earlier versions of the project to be recovered.

A well-maintained Git history should communicate:

- What changed.
- Why the change was made.
- Which changes belong together.
- How the project evolved over time.

### Commit Message Convention

For substantial commits, use a concise subject line followed by a more detailed body describing the meaningful changes.

- Keep the subject focused on the overall unit of work rather than listing individual files.

- Prefer the imperative mood when writing commit subjects, using verbs such as `Add`, `Implement`, `Update`, `Fix`, `Refactor`, or `Document`.

- Use specific body bullets that explain what was actually added, changed, or cleaned up.

- When the commit body is long enough that bullets wrap onto multiple lines, leave a blank line between bullet points to make the message easier to scan.

- Shorter commits do not need the extra spacing or the same level of detail.

- Prefer describing the feature or project milestone first, then mention supporting file-level changes where useful.

Example:

```text
Complete About section text layout and supporting styles

- Update index.html with the About section heading, two-column grid layout,
  text content, and Learn more link

- Add the supporting typography, text-button, utility, and section styles

- Regenerate the compiled CSS and source map
```

Other examples from the Natours project:

```text
Add About section photo composition structure

Implement interactive photo composition styling

Document About section photo composition and hover effects

Expand CSS box-sizing documentation with visual reference
```

Each subject describes a meaningful unit of work rather than simply identifying which files were modified.

> **Mental model:** The subject tells us what the commit accomplishes. The body provides the supporting details and reasoning.

### Git Working Tree, Staging Area, and Repositories

Git maintains several distinct states that changes pass through during development.

```text
Working Tree
     |
     | git add
     v
Staging Area (Index)
     |
     | git commit
     v
Local Repository
     |
     | git push
     v
Remote Repository (GitHub)
```

| State              | Description                                  |
| :----------------- | :------------------------------------------- |
| Working tree       | Files currently being edited                 |
| Staging area       | Changes selected for the next commit         |
| Local repository   | Commit history stored locally                |
| Remote repository  | Published commit history on GitHub           |

#### Working Tree

The working tree contains the files currently available in the project directory.

When a tracked file is edited, Git recognizes that it differs from its previously committed or staged version.

These changes are initially **unstaged**.

New files that Git has not yet been instructed to track are considered **untracked**.

#### Staging Area

The staging area, also called the **index**, contains the snapshot of changes selected for the next commit.

For example:

```powershell
git add Natours/index.html
```

This stages the current contents of `index.html` without automatically staging other modified files.

Staging allows related changes to be grouped deliberately, even when several unrelated files have been modified during the same development session.

If a file is edited again after staging, those additional edits remain unstaged until the file is staged again.

#### Local Repository

Creating a commit records the staged snapshot in the local Git repository.

```powershell
git commit -m "Add About section photo composition structure"
```

Once committed, those changes are part of the local project history.

They are no longer considered staged changes awaiting a commit.

A commit does not automatically publish changes to GitHub.

#### Remote Repository

Pushing publishes local commits to the remote repository.

```powershell
git push
```

Several local commits can be created before performing a single push.

Git preserves each individual commit and its message when the commits are published.

> **Mental model:** Staging selects changes, committing records them in local history, and pushing publishes that history.

### Atomic Commits and Dependency Awareness

An **atomic commit** represents one logical, self-contained unit of work.

Whenever practical, each commit should leave the project in a coherent, independently buildable state.

The goal is not necessarily to make every commit as small as possible. The goal is to group changes according to their purpose and dependencies.

Before creating a commit, consider:

- Do the selected changes accomplish one logical task?
- Does any changed file depend on another file that has not been included?
- Can the project still compile at this point in its history?
- Are generated files consistent with their corresponding source files, where those generated files are tracked?
- Does the commit message accurately describe the selected changes?

#### Practical Example — Natours Photo Composition

During development of the About section, the following files were changed or added:

```text
Natours/
├── index.html
├── sass/
│   ├── main.scss
│   └── components/
│       └── _compositions.scss
└── css/
    ├── style.css
    └── style.css.map
```

The new composition partial was referenced from `main.scss`:

```scss
@import "components/compositions";
```

This creates a dependency between `main.scss` and `_compositions.scss`.

If the import is committed before the partial exists in the repository, that historical version of the project cannot successfully compile Sass.

Although the next commit may resolve the problem, the intermediate commit remains incomplete.

```text
Commit 1
    main.scss imports _compositions.scss
                        |
                        v
                  Partial missing

                  Compilation fails


Commit 2
    _compositions.scss is added
                        |
                        v
                  Dependency resolved

                  Compilation succeeds
```

A better way to group these changes would be:

| File                 | Commit 1 | Commit 2 |
| :------------------- | :------: | :------: |
| `index.html`         |    ✓     |          |
| `main.scss`          |          |    ✓     |
| `_compositions.scss` |          |    ✓     |
| `style.css`          |          |    ✓     |
| `style.css.map`      |          |    ✓     |

**Commit 1 — HTML structure**

```text
Add About section photo composition structure
```

Introduces the required HTML elements and BEM classes without introducing a missing Sass dependency.

**Commit 2 — Styling implementation**

```text
Implement interactive photo composition styling
```

Introduces the Sass partial, its import, the component styling, and the regenerated CSS and source map together.

Both commits remain independently buildable, even though the first does not yet contain the completed visual styling.

Alternatively, all five files could be included in a single atomic commit representing the complete photo composition feature.

Neither approach is inherently wrong. The appropriate grouping depends on whether the intermediate state is useful and coherent.

#### Documentation Dependencies

The same principle applies to documentation.

When a Markdown file references a newly created SVG illustration, the Markdown changes and the SVG should normally be committed together.

For example:

```text
Natours/NOTES.md
Natours/notes-assets/composition-hover.svg
```

These belong together because the documentation depends on the illustration.

Course-wide documentation and its corresponding illustration can form a separate commit:

```text
NOTES.md
notes-assets/box-sizing.svg
```

#### Why Independently Buildable Commits Matter

Each commit represents a historical snapshot of the project.

Developers may return to earlier commits to:

- Investigate when a bug was introduced.
- Review the implementation of a particular feature.
- Compare historical versions of the project.
- Reproduce previous behavior.
- Use tools such as `git bisect` to locate problematic changes.

Keeping commits coherent and buildable makes these activities considerably easier.

> **Mental model:** Group files according to their purpose and dependencies, not simply according to their file type.

### Inspecting Working Tree and Staged Changes

Git provides several commands for inspecting changes before creating a commit.

#### Overall Repository Status

```powershell
git status
```

Displays information such as:

- The currently checked-out branch.
- Staged changes.
- Unstaged changes.
- Untracked files.
- Whether the local branch is ahead of or behind its upstream branch.

A more compact version is:

```powershell
git status --short
```

#### Review Unstaged Code Changes

```powershell
git diff
```

Displays changes between the working tree and the staging area.

These are tracked changes that have not yet been staged.

Untracked files are not included in the normal `git diff` output.

To display only the affected filenames:

```powershell
git diff --name-only
```

#### Review Staged Code Changes

```powershell
git diff --staged
```

Displays changes currently staged for the next commit, compared with the latest local commit.

The following command is equivalent:

```powershell
git diff --cached
```

The `--staged` and `--cached` options are synonyms in this context.

#### List Staged Files

```powershell
git diff --staged --name-only
```

Displays only the filenames containing staged changes.

To include the type of change:

```powershell
git diff --staged --name-status
```

#### File Change Status Codes

| Code | Meaning  |
| :--: | :------- |
| `A`  | Added    |
| `M`  | Modified |
| `D`  | Deleted  |
| `R`  | Renamed  |
| `C`  | Copied   |

The `git status --short` command can also display `??` for untracked files.

#### Unstage a File Without Discarding Its Changes

```powershell
git restore --staged Natours/index.html
```

Removes the changes to the specified file from the staging area while preserving the working-tree contents.

The file can then be staged again when preparing a different commit.

> **Mental model:** Staging determines what goes into the next commit. Unstaging changes that selection without deleting the work.

### Inspecting Local Commit History

#### View Recent Commits

```powershell
git log --oneline
```

Displays an abbreviated commit hash and subject for each commit.

To limit the output to the last four commits:

```powershell
git log --oneline -4
```

#### View the Files Included in Recent Commits

```powershell
git log --oneline --name-status -4
```

Displays the last four commits together with the files added, modified, deleted, or otherwise changed by each commit.

#### Inspect the Latest Commit

```powershell
git show HEAD
```

Displays the latest commit message and its changes.

For a shorter summary:

```powershell
git show --stat HEAD
```

`HEAD` normally identifies the commit currently checked out in the local repository.

### Reviewing Local Commits Before Pushing

It is possible to have a completely clean working tree while still having several local commits waiting to be pushed.

For example:

```text
On branch main
Your branch is ahead of 'origin/main' by 4 commits.

nothing to commit, working tree clean
```

This means that:

- All current changes have been committed locally.
- No changes remain staged or unstaged.
- Four local commits are not present in the recorded remote-tracking branch.

The working tree being clean does **not** mean that everything has been published to GitHub.

#### Refresh Remote-Tracking Information

```powershell
git fetch origin
```

Updates the local repository's information about the remote repository without merging remote changes into the current branch.

For the following examples:

```text
HEAD
    Current local commit

origin/main
    Locally recorded position of the remote main branch
```

Fetching first ensures that the comparison uses current remote-tracking information rather than an outdated snapshot.

#### List All Unpublished File Changes

```powershell
git diff --name-only origin/main HEAD
```

Displays the filenames that differ between the remote-tracking branch and the current local commit.

To include their modification status:

```powershell
git diff --name-status origin/main HEAD
```

Example:

```text
M       NOTES.md
M       Natours/NOTES.md
M       Natours/css/style.css
M       Natours/css/style.css.map
M       Natours/index.html
A       Natours/notes-assets/composition-hover.svg
A       Natours/sass/components/_compositions.scss
M       Natours/sass/main.scss
A       notes-assets/box-sizing.svg
```

This provides a consolidated view of the net differences between the two committed snapshots.

It does not identify which individual commit changed each file.

If the same file was modified in several commits, it normally appears only once in this consolidated comparison. Changes that were subsequently reversed may not appear at all.

#### View Individual Unpublished Commits

```powershell
git log --oneline origin/main..HEAD
```

Displays commits reachable from the current local commit that are not reachable from `origin/main`.

#### View Unpublished Commits and Their Associated Files

```powershell
git log --oneline --name-status origin/main..HEAD
```

This is particularly useful when reviewing how changes have been grouped before pushing.

Example from the Natours project:

```text
9d9a3d0 Expand CSS box-sizing documentation with visual reference
M       NOTES.md
A       notes-assets/box-sizing.svg

3ce4b44 Document About section photo composition and hover effects
M       Natours/NOTES.md
A       Natours/notes-assets/composition-hover.svg

cd97108 Implement interactive photo composition styling
M       Natours/css/style.css
M       Natours/css/style.css.map
A       Natours/sass/components/_compositions.scss

3ec3bbf Add About section photo composition structure
M       Natours/index.html
M       Natours/sass/main.scss
```

This makes it possible to verify that each commit contains the intended files and that unrelated changes have not been accidentally grouped together.

The commits are displayed in reverse chronological order by default, with the newest commit first.

#### Consolidated Comparison vs Individual Commit History

| Command                         | Purpose                           |
| :------------------------------ | :-------------------------------- |
| `git diff`                      | Inspect unstaged changes          |
| `git diff --staged`             | Inspect changes staged for commit |
| `git diff origin/main HEAD`     | Compare two committed snapshots   |
| `git log origin/main..HEAD`     | Inspect unpublished commit history |

The examples using `origin/main` assume that the local `main` branch is being compared with the corresponding remote-tracking branch.

If the local and remote branches have diverged, the snapshot comparison may also reflect remote-side changes. Check `git status` after fetching before interpreting the differences or pushing.

> **Mental model:** A diff answers what differs between two states. A log answers which commits make up the history between those states.

### Recommended Commit and Push Workflow

A deliberate workflow for grouping and publishing changes:

```text
Make changes
     |
     v
Inspect working tree
     |
     v
Identify logical groups and dependencies
     |
     v
Stage the files for one commit
     |
     v
Review staged changes
     |
     v
Create descriptive commit
     |
     v
Repeat for remaining changes
     |
     v
Fetch and review unpublished commits
     |
     v
Push to GitHub
     |
     v
Verify repository status
```

The most important checks are performed before committing and before pushing.

Before committing:

```powershell
git diff --staged --name-status
```

Before pushing:

```powershell
git fetch origin
```

```powershell
git status
```

```powershell
git log --oneline --name-status origin/main..HEAD
```

Publish the commits:

```powershell
git push
```

Verify the final state:

```powershell
git status
```

For a successfully synchronized branch with no remaining local changes, the expected output is:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### Git Command Quick Reference

The following commands are collected here for convenient reference and copying.

#### Repository Status

```powershell
git status
```

```powershell
git status --short
```

#### Unstaged Changes

View actual changes:

```powershell
git diff
```

List affected files:

```powershell
git diff --name-only
```

#### Staged Changes

View actual changes:

```powershell
git diff --staged
```

List staged filenames:

```powershell
git diff --staged --name-only
```

List staged filenames and modification status:

```powershell
git diff --staged --name-status
```

#### Commit History

View recent commits:

```powershell
git log --oneline -4
```

View recent commits and their associated files:

```powershell
git log --oneline --name-status -4
```

Inspect the latest commit:

```powershell
git show HEAD
```

#### Unpublished Changes

Refresh remote-tracking information:

```powershell
git fetch origin
```

List all changed files compared with the remote-tracking branch:

```powershell
git diff --name-status origin/main HEAD
```

List unpublished commits:

```powershell
git log --oneline origin/main..HEAD
```

List unpublished commits and their associated files:

```powershell
git log --oneline --name-status origin/main..HEAD
```

#### Publish Commits

```powershell
git push
```

### Git Aliases

Git aliases allow frequently used commands to be assigned shorter, more memorable names.

This is particularly useful for longer commands that are inconvenient to type manually.

Aliases can be configured globally for the current user or locally for an individual repository.

#### Global Aliases

The `--global` option makes an alias available across the user's local Git repositories.

For example, the following alias could be created to inspect unpublished commits and their associated files:

```powershell
git config --global alias.unpushed "log --oneline --name-status origin/main..HEAD"
```

Once configured, the equivalent command becomes:

```powershell
git unpushed
```

Another alias could provide a consolidated list of unpublished file changes:

```powershell
git config --global alias.pending "diff --name-status origin/main HEAD"
```

The equivalent command would then be:

```powershell
git pending
```

These particular aliases assume that the branch being compared is `origin/main`.

They do not automatically refresh remote-tracking information, so `git fetch origin` may still be necessary before using them.

#### Repository-Specific Aliases

To limit an alias to the current repository, use `--local` instead of `--global`:

```powershell
git config --local alias.unpushed "log --oneline --name-status origin/main..HEAD"
```

This can be useful for commands that depend on a particular project's branch names or repository structure.

#### View Configured Aliases

```powershell
git config --get-regexp "^alias\."
```

#### Remove a Global Alias

```powershell
git config --global --unset alias.unpushed
```

#### Alias Convention

Aliases should make frequently used commands easier to access without obscuring their purpose.

The original commands should remain documented so that the underlying Git behavior is understood.

The aliases above are proposed workflow improvements and are not necessarily configured on the development machine yet.

> **Mental model:** An alias is a shortcut to an existing Git command, not a new Git operation.

### Overall Git Workflow Mental Model

```text
Working tree
    What am I currently changing?

Staging area
    What am I including in my next commit?

Local repository
    What have I recorded in project history?

Remote repository
    What history have I published?
```

Good Git practices involve more than recording changes.

They involve creating a meaningful, understandable, and reliable development history that can be reviewed and revisited throughout the lifetime of a project.

> **Mental model:** Write commits for the developer who may need to understand your work six months from now — including your future self.