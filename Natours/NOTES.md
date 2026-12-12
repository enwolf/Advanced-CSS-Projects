# Natours Project Learning Notes

Learning notes for the Natours project from the Udemy course **Advanced CSS and Sass: Flexbox, Grid, Animations and More!**

These notes focus on:

- Modern CSS concepts and layout techniques
- Why specific CSS approaches work
- Useful mental models and implementation details
- Differences between older course techniques and current CSS practices
- Git/project setup details worth remembering

The goal is to preserve useful learning breadcrumbs without turning this file into a full CSS reference.

## Project Start

### Basic CSS Reset

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;

}
```

- CSS length values of `0` do not require a unit. For example, `margin: 0` is equivalent to `margin: 0px`.
- Non-zero length values still require a unit, such as `10px`, `2rem`, or `50%`.
- `box-sizing: border-box` changes how an element's width and height are calculated.
- By default, CSS uses `content-box`, where the declared `width` and `height` apply only to the content. Padding and borders are added outside those dimensions.
- With `border-box`, padding and borders are included inside the declared `width` and `height`, which makes element sizing easier to predict.
- Putting `box-sizing: border-box` in the reset applies this sizing model across the whole page from the start, so adding padding or borders later does not unexpectedly make elements larger than the dimensions you set.

For example, with:

```css
width: 300px;
padding: 20px;
border: 5px solid black;
```

`content-box` produces a total width of `350px`, while `border-box` keeps the entire element at `300px`.

### Base Typography

```html
<link href="https://fonts.googleapis.com/css?family=Lato:100,300,400,700,900" rel="stylesheet">
```

- This allows us to use the Lato font from Google Fonts.

```css
body {
    font-family: "Lato", sans-serif;
    font-weight: 400;
    font-size: 16px;
    line-height: 1.7;
    color: #777;
}
```

- The `body` rule is being used to establish the default typography and text appearance for the whole site.
- `font-family` tells the browser which typeface should be used for text.
- It is set on `body` because `body` contains almost all of the visible content on the page. Setting the common typography here avoids repeating the same declarations on every heading, paragraph, link, and other text element.
- `font-family`, `font-weight`, `font-size`, `line-height`, and `color` are inherited properties. Child elements inside `body` will normally inherit these values unless another CSS rule overrides them.
- `"Lato"` can be used because it is loaded in `index.html` through the Google Fonts `<link>` above. That link downloads the font and makes it available for the CSS to use.
- The values `100`, `300`, `400`, `700`, and `900` specify which Lato font weights are being loaded. These control how thin or bold the text appears: `100` is very thin, `300` is light, `400` is normal, `700` is bold, and `900` is very bold.
- `font-weight: 400` sets the default text weight to Lato's normal weight.
- `font-size: 16px` establishes the default text size used by elements that inherit it.
- `line-height: 1.7` is unitless and means the line height is `1.7` times the element's font size. With a `16px` font size, that works out to `27.2px`.
- Because the line height is unitless, an element that later uses a different font size can still calculate its line height proportionally.
- `color: #777` establishes the default text color for elements that inherit it.
- `sans-serif` is the fallback font family. If Lato cannot be loaded, the browser will use an available sans-serif font instead.

### Viewport Height (`vh`)

`vh` is a relative CSS length unit based on the height of the browser's visible viewport.

```css
.header {
    height: 95vh;
}
```

- `vh` stands for **viewport height**.
- `1vh` equals `1%` of the viewport's height.
- `95vh` makes the element `95%` as tall as the visible browser window.
- Unlike a fixed value such as `950px`, a `vh` value changes as the viewport height changes, making it useful for large responsive sections such as hero headers.


### Clipping an Element with `clip-path`

```css
clip-path: polygon(0 0, 100% 0, 100% 75vh, 0 100%);
```

- `clip-path` defines which part of an element remains visible. Anything outside the defined shape is clipped away.
- `polygon()` creates that visible shape by defining a series of points around the element.
- Each point is written as an `x y` coordinate, measured from the element's top-left corner.
- The browser connects the points in the order they are written and then connects the final point back to the first point to form the completed shape.

The four points used here are:

1. `0 0` — top-left corner.
2. `100% 0` — top-right corner.
3. `100% 75vh` — right side of the header, `75vh` down from the top of the viewport.
4. `0 100%` — bottom-left corner of the header.

This produces a shape roughly like:

```text
0 0 -------------------- 100% 0
|                              |
|                              |
|                              |
|                        100% 75vh
|                         /
|                      /
|                   /
0 100% ------------
```

The last two points create the diagonal bottom edge. The right side ends higher at `75vh`, while the left side extends all the way to the bottom of the header.

Because the header itself is `95vh` tall, the point at `75vh` is above the bottom of the header. The area beneath that diagonal line is still part of the element, but `clip-path` prevents it from being visible.

That last distinction is important: clip-path isn't resizing the header or cutting the actual element apart. It is defining a visible mask over it.

#### Header Text Structure

```html
<div class="text-box">
    <h1 class="heading-primary">
        <span class="heading-primary-main">Outdoors</span>
        <span class="heading-primary-sub">is where life happens</span>
    </h1>
</div>
```

- `.text-box` wraps the entire heading, so positioning `.text-box` moves the main heading and subheading together as one unit.
- `<h1>` provides the semantic main heading for the page.
- The two `<span>` elements allow the two pieces of the heading to be styled independently while still belonging to the same `<h1>`.

#### Centering the Text Box

```css
.text-box {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}
```

- `top: 50%` and `left: 50%` move the **top-left corner** of `.text-box` to the center of its containing element.
- At this point the box itself is not centered — only its top-left corner is.
- `transform: translate(-50%, -50%)` then moves `.text-box` left by `50%` of **its own width** and up by `50%` of **its own height**.
- Because `.text-box` contains the entire `<h1>`, this centers the whole heading group together.

A useful mental model is:

**Move the element's corner to the center, then pull the element back by half of its own size.**

#### Main and Subheading Layout

```css
.heading-primary-main,
.heading-primary-sub {
    display: block;
}
```

- `<span>` elements are inline by default, so without `display: block` the two spans would normally continue on the same line when space allows.
- Setting each span to `display: block` makes each one take its own line.
- This lets `"Outdoors"` and `"is where life happens"` remain part of the same `<h1>` while being laid out and styled separately.

### CSS Animations with `@keyframes`

CSS animations are created in two parts:

1. Define what the animation does using `@keyframes`.
2. Apply that animation to an element using the `animation` properties.

#### Defining the Animation

```css
@keyframes moveInLeft {
    
    0%
    {
        opacity: 0;
        transform: translateX(-100px);
    }
    
    80%
    {
        transform: translateX(10px);
    }

    100%
    {
        opacity: 1;
        transform: translate(0);
    }
}
```

- `@keyframes` defines the stages of an animation.
- `moveInLeft` is the name given to the animation so it can be applied to an element later.
- The percentages represent points in the animation timeline:
  - `0%` is the starting state.
  - `80%` is a state near the end.
  - `100%` is the final state.
- `translateX()` moves an element horizontally without changing the surrounding document layout.
- A negative `translateX()` value moves the element left, while a positive value moves it right.
- At `0%`, the element starts invisible with `opacity: 0` and is shifted `100px` to the left using `translateX(-100px)`.
- At `80%`, the element moves `10px` past its final position using `translateX(10px)`. This creates a small overshoot effect rather than having the element stop immediately.
- At `100%`, the element becomes fully visible and returns to its original position with `translate(0)`.

The `moveInRight` animation uses the same idea in the opposite direction:

```css
@keyframes moveInRight {
    
    0%
    {
        opacity: 0;
        transform: translateX(100px);
    }
    
    80%
    {
        transform: translateX(-10px);
    }

    100%
    {
        opacity: 1;
        transform: translate(0);
    }
}
```

It begins `100px` to the right, slightly overshoots to the left, and then settles back into its original position.

#### Applying an Animation

The main heading applies the animation using separate animation properties:

```css
animation-name: moveInLeft;
animation-duration: 1s;
animation-timing-function: ease-out;
```

- `animation-name` selects which `@keyframes` animation should run.
- `animation-duration` controls how long it takes to move from `0%` to `100%`.
- `animation-timing-function` controls how the animation's speed changes while it runs.
- `ease-out` starts the animation relatively quickly and slows it down toward the end.

Other optional animation properties include:

```css
animation-iteration-count: 3;
animation-delay: 3s;
```

- `animation-iteration-count` controls how many times the animation runs.
- `animation-delay` waits before starting the animation.

#### Animation Shorthand

The same animation settings can also be written using the `animation` shorthand property:

```css
animation: moveInRight 1s ease-out;
```

This combines:

```css
animation-name: moveInRight;
animation-duration: 1s;
animation-timing-function: ease-out;
```

The basic shorthand used here follows:

`animation: name duration timing-function;`

So the animation is defined once with `@keyframes`, then individual elements choose which animation to use and how it should run.

### Multiple Classes and Spaces in Selectors

#### Multiple Classes in HTML

The `class` attribute can contain multiple class names separated by spaces:

```html
<a href="#" class="btn btn-white">
```

This element has two separate classes:

- `btn`
- `btn-white`

The space inside `class=""` separates the class names.

For example:

```html
class="btn btn-white animated"
```

means the element has all three classes:

- `btn`
- `btn-white`
- `animated`

Each class can provide its own styles to the same element. For example, `btn` can provide the shared button styles while `btn-white` provides the white button styles.

#### Spaces in CSS Class Selectors

There is one related CSS syntax trap:

```css
.btn.btn-white
```

means **an element that has both classes**, while:

```css
.btn .btn-white
```

means **a `.btn-white` element somewhere inside a `.btn` element**.

So:

```css
.btn.btn-white   /* One element with both classes */
.btn .btn-white  /* A btn-white element inside a btn element */
```

Whitespace is doing different jobs depending on where it appears:

- Inside an HTML `class=""` attribute, spaces separate class names applied to the same element.
- Between CSS selectors, a space can represent a descendant relationship between elements.

### Centering an Inline-Block Button with `text-align`

The button is an `<a>` element:

```html
<a href="#" class="btn btn-white">Discover our tours</a>
```

By default, an anchor is an inline element. For this button, however, we want two things at the same time:

1. We want it to behave more like its own box so padding and other box-related styles work naturally.
2. We still want it to behave as inline-level content so the parent `.text-box` can center the entire button with `text-align: center`.

This is why the button uses:

```css
.btn:link,
.btn:visited {
    display: inline-block;
}
```

`inline-block` combines useful behavior from both inline and block elements.

A useful mental model is:

> **Inline for layout, block-like for sizing and box behavior.**

Compared with the other display types:

- `inline` stays within the text flow, but has more limited box-like behavior.
- `block` behaves as its own block and normally takes up the available width.
- `inline-block` stays inline in the surrounding layout, but can still behave like a distinct box with padding, dimensions, transforms, and similar styling.

The parent `.text-box` contains both the heading and the button:

```html
<div class="text-box">
    <h1 class="heading-primary">
        ...
    </h1>

    <a href="#" class="btn btn-white">Discover our tours</a>
</div>
```

The parent then uses:

```css
.text-box {
    text-align: center;
}
```

It is easy to think that `text-align: center` only centers actual text, but it also controls the horizontal alignment of inline-level content inside the element.

Because the button is `display: inline-block`, the **entire button box** still counts as inline-level content. This allows `.text-box` to center the whole button horizontally with `text-align: center`.

The text inside the button is **not what moves the button into the center**. The parent is centering the inline-block button itself.

There are therefore two related effects:

1. `.text-box` uses `text-align: center` to center the inline-block button inside the container.
2. `text-align` is inherited, so the text inside the button is also centered within the button.

If the anchor were changed to a normal block element instead, it would normally take up the available width. In that case, `text-align: center` would center the text inside that full-width block rather than centering the button box itself.

So `inline-block` is what allows the button to have **block-like box behavior while still remaining inline-level content that its parent can center**.

### Button Pseudo-Classes and Transitions

The button uses pseudo-classes to style the same `<a>` element differently depending on its current state:

```css
.btn:link,
.btn:visited {
    transition: all .2s;
}

.btn:hover {
    transform: translateY(-3px);
}

.btn:active {
    transform: translateY(-1px);
}
```

The pseudo-classes represent different states of the link:

- `:link` targets the normal, unvisited link state.
- `:visited` targets a link that has already been visited.
- `:hover` targets the element while the mouse is over it.
- `:active` targets the element while it is being clicked or pressed.

The `:link` and `:visited` rules are being used together as the button's **base states**. The hover and active rules then temporarily change properties such as `transform` and `box-shadow`.

The transition is placed on the base `:link/:visited` rule:

```css
transition: all .2s;
```

This means changes between the base, hover, and active states are animated smoothly over `.2s`.

Putting the transition on the base state is important because it allows the animation to work in both directions:

- entering `:hover` or `:active`
- returning from those states back to the base state

A useful mental model is:

> **The pseudo-classes define the different states of the same element, while `transition` controls how smoothly the element moves between those states.**

### Button `::after` Pseudo-Element and Animation

The button now uses three classes:

```html
<a href="#" class="btn btn-white btn-animated">Discover our tours</a>
```

- `btn` provides the shared button styles.
- `btn-white` provides the white button styling.
- `btn-animated` adds the entrance animation.

#### Creating the `::after` Pseudo-Element

```css
.btn::after {
    content: "";
    display: inline-block;
    height: 100%;
    width: 100%;
    border-radius: 100px;
    position: absolute;
    top: 0;
    left: 0;
    z-index: -1;

    transition: all .4s;
}
```

`::after` creates an extra pseudo-element associated with the button without adding another HTML element.

```css
content: "";
```

is required for the pseudo-element to exist. It is empty because it is being used only for a visual effect.

The pseudo-element is made the same size and shape as the button and positioned directly behind it with `position: absolute` and `z-index: -1`.

A useful mental model is:

> `::after` creates an extra visual layer behind the button that can be animated independently.

The white button gives that layer the same background color:

```css
.btn-white::after {
    background-color: #fff;
}
```

#### Hover Effect

```css
.btn:hover::after {
    transform: scaleX(1.4) scaleY(1.6);
    opacity: 0;
}
```

This means:

> When `.btn` is hovered, style its `::after` pseudo-element.

The pseudo-element grows to:

- `140%` of its original width with `scaleX(1.4)`
- `160%` of its original height with `scaleY(1.6)`

At the same time, `opacity: 0` makes it fade away.

Because the base `::after` rule has:

```css
transition: all .4s;
```

the growth and fade happen smoothly.

#### Button Entrance Animation

```css
.btn-animated {
    animation: moveInButton .5s ease-out .75s;
    animation-fill-mode: backwards;
}
```

The animation shorthand is:

```text
name duration timing-function delay
```

So the button waits `.75s`, then runs `moveInButton` for `.5s`.

`animation-fill-mode: backwards` applies the animation's starting styles during the delay, preventing the button from appearing in its normal position before the animation begins.

### `animation-fill-mode: backwards`

The button animation has a `.75s` delay before it begins:

```css
.btn-animated {
    animation: moveInButton .5s ease-out .75s;
    animation-fill-mode: backwards;
}
```

During that delay, the animation has not started yet.

Normally, the button would use its regular CSS styles while it waits. Then, when the animation starts, it would suddenly switch to the `0%` state from `moveInButton` before animating toward `100%`.

`animation-fill-mode: backwards` prevents that jump by telling the browser to use the animation's **starting `0%` styles during the delay**, even though the animation itself has not started yet.

The animation delay still exists. `backwards` does not remove or shorten the delay; it only changes what the element looks like while it is waiting.

It also does **not** grab properties from another animation. It uses the starting keyframe from the animation already assigned to the element.

A useful mental model is:

> `backwards` applies the animation's starting appearance while the animation is waiting to begin.

#### How `backwards` Uses the Starting Animation State

So `backwards` is basically saying:

> **"Fill the animation's waiting time with frame `0%`."**

The word `backwards` refers to **time before the animation starts**. It does not mean the animation runs backward or that the button moves backward.

The animation normally begins only after the `.75s` delay. `backwards` reaches **backward from that starting point into the delay** and extends the animation's starting appearance into that waiting time.

The `0%` keyframe comes from the `@keyframes` rule for the animation assigned to the element. In this case, the button uses `moveInButton`:

```css
@keyframes moveInButton {
    0% {
        opacity: 0;
        transform: translateY(30px);
    }

    100% {
        opacity: 1;
        transform: translateY(0);
    }
}
```

For `moveInButton`, the `0%` state means the button starts:

- completely invisible because `opacity` is `0`
- `30px` below its normal position because `translateY(30px)` moves it down

During the `.75s` delay, `backwards` tells the browser to hold the button in that `0%` state:

```css
opacity: 0;
transform: translateY(30px);
```

The animation is **not running yet** during the delay. The browser is simply holding the button in the same visual state that the animation will start from.

Once the delay finishes, the animation begins from that same `0%` state and moves toward:

```css
100% {
    opacity: 1;
    transform: translateY(0);
}
```

The button then fades in while moving upward into its normal position.

Without `backwards`, the button could appear normally during the delay, then suddenly become invisible and jump `30px` down when the animation starts before moving upward again.

With `backwards`, there is no sudden visual jump because the button is already displaying the animation's starting state when the animation begins.

A useful way to picture the word `backwards` is:

> **The animation starts after the delay, and `backwards` reaches backward in time from that start point and fills the delay with the animation's starting frame.**

## Refactoring Natours from `px` to `rem`

Natours was refactored so many fixed pixel measurements now use a shared `rem` scale.

The root font size is set on `html`:

```css
html {
    font-size: 62.5%;
}
```

Because browsers commonly use a `16px` default:

```text
16px × 62.5% = 10px
```

This keeps the conversion math simple:

```text
1rem   ≈ 10px
2rem   ≈ 20px
3.5rem ≈ 35px
6rem   ≈ 60px
```

So an old value such as:

```css
padding: 30px;
```

can become:

```css
padding: 3rem;
```

### What Was Converted in Natours

The refactor was applied broadly to pixel-based measurements throughout the existing project.

Examples include:

```text
40px  → 4rem
35px  → 3.5rem
60px  → 6rem
20px  → 2rem
100px → 10rem
30px  → 3rem
15px  → 1.5rem
10px  → 1rem
5px   → .5rem
```

The converted values are not limited to font sizes.

The updated stylesheet uses `rem` for things such as:

- padding
- margins
- logo dimensions
- heading font sizes
- letter spacing
- animation movement
- button padding
- border radius
- box-shadow offsets and blur

### Why Use `rem`?

`rem` values are calculated from the root `html` font size.

```text
html font-size
      ↓
     rem
  ↙   ↓   ↘
text spacing sizing
```

This gives many measurements throughout the project one shared reference point instead of treating every value as an unrelated fixed pixel size.

The previous hard-coded `body { font-size: 16px; }` was also removed, leaving the root `html` font size as the shared reference for the project's `rem`-based sizing.

> **Mental model:** `rem` creates a shared sizing system controlled by the root font size.

### `rem` Does Not Automatically Mean Responsive

Temporarily changing the root font size demonstrated how the system works.

For example, changing:

```css
html {
    font-size: 5px;
}
```

caused all `rem`-based measurements to shrink together:

```text
3.5rem = 35px   with a 10px root
3.5rem = 17.5px with a 5px root
```

Converting values to `rem` does **not** make the page responsive by itself.

Instead:

```text
rem
 ↓
creates a shared scale

changing the root size
 ↓
changes that scale
```

### Not Everything Should Become `rem`

The goal is not to replace every CSS unit.

Existing units still make sense when they describe a different relationship:

```css
height: 95vh;
top: 40%;
left: 50%;
transform: translate(-50%, -50%);
```

Small, precise effects can also remain in pixels:

```css
.btn:hover {
    transform: translateY(-3px);
}

.btn:active {
    transform: translateY(-1px);
}
```

Using `-.3rem` or `-.1rem` here would provide little benefit and would arguably make the intent less clear.

> **Mental model:** Use the unit that best describes the relationship you want. `rem` is the shared root-based scale, but `%`, `vh`, and `px` still have useful jobs.

### Debugging Breadcrumb

During the scaling test, the logo initially did not shrink because the `<img>` was missing its `.logo` class, so this rule was never applied:

```css
.logo {
    height: 3.5rem;
}
```

DevTools made the problem obvious because the `.logo` rule was missing from the styles matched to the selected image.

> **Debugging breadcrumb:** If one element is not responding like the other `rem`-based elements, check which CSS rules actually match it and inspect its computed size.

### Inheriting `box-sizing`

The original reset applied `border-box` directly to every element:

```css
* {
    box-sizing: border-box;
}
```

The project now uses:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: inherit;
}

body {
    box-sizing: border-box;
}
```

`box-sizing` does **not** normally inherit automatically.

```css
box-sizing: inherit;
```

explicitly tells an element:

> **Use your parent's computed `box-sizing` value for this property.**

Since `body` establishes:

```css
box-sizing: border-box;
```

its descendants can inherit that same sizing model:

```text
body: border-box
       ↓
child: inherit
       ↓
border-box
```

### What `border-box` Means

With the default `content-box` model:

```text
declared width
     ↓
content only
+ padding
+ border
= actual outer size
```

With `border-box`:

```text
declared width
     ↓
content
+ padding
+ border
all fit inside that width
```

For example:

```css
width: 300px;
padding: 20px;
border: 5px solid;
```

With `content-box`, the total width becomes `350px`.

With `border-box`, the entire element remains `300px` wide.

An important detail is that **margin is not included**:

```text
border-box width
= content + padding + border

margin
= outside the declared width
```

### CSS Inheritance vs OOP Inheritance

CSS inheritance has the same basic idea of **getting something from a parent**, but it is much simpler than OOP inheritance.

```text
OOP
parent class
    ↓
child inherits members / behavior

CSS
parent element
    ↓
child receives a property value
```

`box-sizing: inherit` only affects the `box-sizing` property. It does not mean the element inherits all of its parent's CSS.

> **Mental model:** `body` establishes the sizing rule; `inherit` passes that specific property value down the DOM tree.

### Pseudo-Elements

The universal selector:

```css
*
```

does not include pseudo-elements such as `::before` and `::after`.

A more complete reset can therefore use:

```css
*,
*::before,
*::after {
    box-sizing: inherit;
}
```

This lets pseudo-elements follow the same sizing model as the rest of the page.

### Universal Reset and `box-sizing` Inheritance

The reset and the `body` rule work together:

```css
*,
*::after,
*::before {
    margin: 0;
    padding: 0;
    box-sizing: inherit;
}

body {
    box-sizing: border-box;
}
```

The universal selector does not establish `border-box` by itself. It gives every matched element the instruction to inherit its `box-sizing` value.

The `body` rule supplies the actual value:

```text
universal reset
→ tells elements to inherit box-sizing

body
→ establishes border-box
```

That value then flows down through the DOM because descendants have:

```css
box-sizing: inherit;
```

> **Mental model:** the reset distributes the instruction; `body` supplies the value.

### BEM Refactor in Natours

The existing Natours classes were refactored to use BEM-style naming so the relationships between components and their parts are clearer.

Examples of the changes include:

```text
logo-box       → header__logo-box
logo           → header__logo
text-box       → header__text-box

btn-white      → btn--white
btn-animated   → btn--animated
```

The primary heading classes were also renamed to follow the convention used by the course:

```text
heading-primary-main → heading-primary--main
heading-primary-sub  → heading-primary--sub
```

The corresponding selectors in `style.css` were updated so the existing layout, styling, and animations continue to work with the renamed classes.

A short BEM reference was also added to `index.html` to make the naming pattern easier to recognize while working in the project.

> **Project note:** This was primarily a naming/architecture refactor rather than a visual change. See the course-wide notes for the full BEM explanation and naming caveat.

### Natours CSS → SCSS Refactor

Initial conversion from the original CSS stylesheet to Sass. `main.scss` was introduced as the source stylesheet, with the first Sass nesting and BEM-style selector conversions applied.

The original Natours stylesheet has been refactored into SCSS. `main.scss` is now the source stylesheet, with Sass compiling it into the CSS used by the browser.

For example, the original CSS used separate selectors such as:

```css
.header__logo-box {
    position: absolute;
}
```

The SCSS now groups this under the parent selector:

```scss
.header {
    &__logo-box {
        position: absolute;
    }
}
```

Sass compiles this back into `.header__logo-box`, so the browser still receives normal CSS.

The refactor reorganized the existing styles to use Sass features such as variables, nesting, and BEM-style selector construction while preserving the existing project styling. The original pre-Sass stylesheet is preserved as `style.css.old` for reference.

### Natours CSS → SCSS Refactor — Complete

The original Natours stylesheet has been fully refactored into SCSS. `main.scss` is now the single Sass entry point, importing the project's Sass partials and compiling them into the `css/style.css` stylesheet used by the browser.

The original pre-Sass stylesheet is preserved as `style.css.old` for reference.

#### Current Sass Structure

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
│   └── _button.scss
├── layout/
│   └── _header.scss
├── pages/
│   └── _home.scss
└── main.scss
```

`main.scss` acts as the stylesheet entry point and assembles the partials by importing them in a logical order. The actual styling is contained within the appropriate partial rather than in `main.scss`.

For example:

```scss
// main.scss

@import "components/button";
@import "layout/header";
```

The button styles now live in `components/_button.scss`, while the hero header styles live in `layout/_header.scss`.

#### Sass Features Used

The refactor reorganized the existing CSS to use:

- Sass variables for shared values such as project colors.
- Sass nesting for related selectors.
- The `&` parent selector for BEM-style selector construction.
- Sass partials to separate styles by responsibility.
- A main Sass entry point to assemble the partials into one stylesheet.

The resulting CSS preserves the existing project styling while Sass handles the organization and compilation.

#### Comment Convention

Sass-only technical and learning comments use `//` comments. These are removed when Sass compiles the stylesheet.

`/* ... */` comments are reserved for important section headers that should remain visible in the compiled CSS. This keeps the generated `style.css` navigable while avoiding unnecessary implementation comments in the browser stylesheet.

Each Sass partial can also begin with a `//` file-level description explaining the responsibility of that partial.

For example:

```scss
// Button component.
//
// Contains the button styles, states, variants, pseudo-elements and animation configuration.
```

This file-level documentation is Sass-only, while section headers such as the following remain in the compiled CSS:

```scss
/*---------------- Button Components ----------------
       Button states, variants, and interactions
-----------------------------------------------------*/
```

#### Compilation

Sass compiles:

```text
sass/main.scss
        ↓
css/style.css
```

The compiler also generates `style.css.map`, allowing browser developer tools to map the compiled CSS back to the original SCSS source files.

The compiled stylesheet retains the intentional section headers while Sass-only implementation comments are removed.

#### Sass Import Approach

The current course implementation uses Sass `@import` to assemble the partials:

```scss
@import "abstracts/functions";
@import "abstracts/mixins";
@import "abstracts/variables";

@import "base/base";
@import "base/typography";
@import "base/animations";
@import "base/utilities";

@import "components/button";

@import "layout/header";

@import "pages/home";
```

Sass partial filenames use a leading underscore, but the underscore and `.scss` extension can be omitted when importing them. For example:

```text
_variables.scss
```

is imported as:

```scss
@import "abstracts/variables";
```

Dart Sass currently reports deprecation warnings for `@import`. This is expected with the course's current approach and can be revisited when modern Sass module syntax using `@use` and `@forward` is covered.

### Natours Float Grid Layout

The Natours project now includes a custom float-based grid system built during the course's layout lesson.

The grid is implemented in a new layout partial:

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
│   └── _button.scss
├── layout/
│   ├── _grid.scss
│   └── _header.scss
├── pages/
│   └── _home.scss
└── main.scss
```

`_grid.scss` is now responsible for the Natours row and column layout system, while `main.scss` continues to act as the single Sass entry point that assembles the project partials.

The grid also introduced shared layout values in `_variables.scss`:

```scss
$grid-width: 114rem;
$gutter-vertical: 8rem;
$gutter-horizontal: 6rem;
```

These values keep the row width and gutter measurements separate from the grid implementation itself so they can be reused and adjusted from the project's variables partial.

`main.scss` was updated to include the new grid partial:

```scss
@import "layout/grid";
```

The grid uses:

- a maximum row width
- automatic horizontal margins to center rows
- vertical and horizontal gutters
- floated columns
- a clearfix to make rows contain their floated children
- `:not(:last-child)` to avoid adding an unnecessary gutter after the final row or column
- the attribute selector `[class^="col-"]` to apply shared behavior to all grid column classes
- `calc()` to combine percentages and fixed gutter measurements
- Sass variables inside the calculations

The column classes created during the lesson include:

```text
col-1-of-2

col-1-of-3
col-2-of-3

col-1-of-4
col-2-of-4
col-3-of-4
```

The basic width calculation is:

```text
single column width
=
(full row width - all gutters in the row)
/
number of columns
```

For example, a four-column row contains three gutters:

```scss
.col-1-of-4 {
    width: calc((100% - 3 * #{$gutter-horizontal}) / 4);
}
```

A column that spans multiple grid columns must also include the gutters that would normally sit between those columns.

For example:

```text
2-of-4
=
2 single-column widths
+
1 internal gutter
```

```scss
.col-2-of-4 {
    width: calc(
        2 * ((100% - 3 * #{$gutter-horizontal}) / 4)
        + #{$gutter-horizontal}
    );
}
```

Similarly:

```text
3-of-4
=
3 single-column widths
+
2 internal gutters
```

```scss
.col-3-of-4 {
    width: calc(
        3 * ((100% - 3 * #{$gutter-horizontal}) / 4)
        + 2 * #{$gutter-horizontal}
    );
}
```

A useful general mental model is:

```text
multi-column span
=
number of single-column widths
+
gutters contained between those columns
```

The shared column behavior is applied using:

```scss
[class^="col-"] {
    float: left;
}
```

`^=` means **starts with**, so this selects elements whose `class` attribute begins with `col-`.

The row uses the project's `clearfix` mixin so its floated children are properly contained:

```scss
.row {
    @include clearfix;
}
```

The clearfix itself is defined in `_mixins.scss`, keeping the reusable float-containment behavior separate from the grid implementation.

Floats change how elements participate in normal flow. The floated columns still have their own boxes and dimensions, but without clearfix the parent row would not normally account for their height in the same way as normal-flow children.

The lesson also added temporary grid-test markup to `index.html` containing examples of the different column combinations.

At the end of the lesson, the entire grid-test section was commented out to match the course's final state while preserving the markup for reference.

```html
<!--
    Float grid test markup.

    <section class="grid-test">
        ...
    </section>
-->
```

HTML comments cannot be nested, so the individual comments that originally labelled each test row were removed before wrapping the complete test section in one outer comment block.

To display the grid test again, remove the outer `<!-- ... -->` wrapper.

The Sass source was then cleaned up by replacing the temporary stream-of-consciousness learning comments with permanent documentation explaining the actual grid behavior and calculations.

`style.css` and `style.css.map` were regenerated from the completed Sass source.

> **Project note:** This grid is intentionally built with floats because that is the layout technique being taught in this part of the course. Float-based page layout is now considered a legacy approach; later course projects use Flexbox and CSS Grid for modern layout.

## About Section — Text Content and Styling
*2026-10-10*

Built out the text portion of the About section before moving on to the image composition.

### Section Layout

- Added the About section heading and a two-column layout using the existing custom float grid.
- The left column now contains two tertiary headings, paragraph content, and a "Learn more" text link.
- The right column is reserved for the image composition built in the next lesson.
- `.section-about` uses:

  - `$color-grey-light-1` for the background.
  - `25rem 0` padding for the large vertical spacing.
  - `margin-top: -20vh` to pull the section upward beneath the clipped hero header.

- The `-20vh` overlap comes from the difference between the header's `95vh` height and the `75vh` bottom-right point used by its `clip-path`.

### Typography

Added several reusable typography styles:

- `.heading-secondary`
  - Uses a left-to-right green gradient.
  - `background-clip: text` clips the gradient to the letter shapes.
  - `color: transparent` reveals the clipped background through the text.
  - `display: inline-block` keeps the gradient constrained to the width of the heading.
  - Adds letter spacing and a hover effect using skew, scale, and `text-shadow`.

- `.heading-tertiary`
  - Uses `$default-font-size`.
  - Bold and uppercase for smaller section headings.

- `.paragraph`
  - Uses `$default-font-size`.
  - `:not(:last-child)` adds spacing between paragraphs without adding unnecessary space after the final paragraph.

### Text Button

Added the reusable `.btn-text` component for inline call-to-action links.

- Removes the browser's normal underline and replaces it with a `border-bottom`.
- Hover state changes to the primary green background with white text.
- Adds a small upward movement and shadow on hover.
- Active state returns the link to its normal vertical position with a reduced shadow.
- `transition` is declared on the base state so the interaction animates both entering and leaving the hover/active states.

### Utilities and Variables

Added reusable utility classes for:

- Centered text.
- Small, medium, and large bottom margins.

Added:

- `$color-grey-light-1: #f7f7f7`
- `$default-font-size: 1.6rem`

Also cleaned up Sass comments so source-only organizational notes use `//`, while useful major section headings remain visible in the compiled CSS.

## About Section — Interactive Photo Composition
*2026-12-12*

Completed the About section by adding three overlapping photographs
with interactive hover effects.

### Component Structure

Created `components/_compositions.scss` and registered it in `main.scss`:

```scss
@import "components/compositions";
```

The component follows our existing BEM naming convention:

- `.composition` — parent container.
- `.composition__photo` — shared photograph styling.
- `--p1`, `--p2`, and `--p3` — individual positioning modifiers.

### Positioning and Hover Effects

- `position: relative` establishes the positioning context.
- `position: absolute` allows the photographs to overlap.
- `width: 55%` provides flexible sizing relative to the container.
- Increasing `z-index` brings the hovered photograph to the foreground.
- `scale()` and `translateY()` enlarge and slightly lift the photograph.
- `outline-offset` creates spacing between the photograph and its outline
  without affecting the surrounding layout.

### Parent Hover and `:not()`

The hovered photograph is enlarged using its own hover rule:

```scss
&__photo {
    &:hover {
        transform: scale(1.05) translateY(-.5rem);
    }
}
```

However, we also want the other photographs to shrink slightly,
further emphasizing the photograph currently being hovered.

This is accomplished using a separate rule inside `.composition`:

```scss
&:hover &__photo:not(:hover) {
    transform: scale(.95);
}
```

Both occurrences of `&` refer to the enclosing `.composition`
selector.

Sass compiles this into:

```css
.composition:hover .composition__photo:not(:hover) {
    transform: scale(0.95);
}
```
![Photo composition hover states](notes-assets/composition-hover.svg)

#### Breaking Down the Selector

- `.composition:hover` checks whether the parent composition is
  being hovered. Hovering one of its photographs also activates
  the parent's hover state.

- The space between the selectors represents a descendant
  relationship. We are targeting photographs inside the
  hovered composition, not the composition itself.

- `.composition__photo` targets the individual photographs.

- `:not(:hover)` excludes any photograph that is itself
  currently being hovered.

The `:not()` pseudo-class allows us to select elements that
do not match a particular selector or condition.

In this case:

```css
.composition__photo:not(:hover)
```

means:

"Select photographs that are not currently being hovered."

However, adding the parent's hover condition ensures that this
only happens while the composition is being hovered.

Without `.composition:hover`, every photograph that was not
being hovered would remain permanently scaled down.

#### How the Two Hover Rules Work Together

When hovering over Photo 1:

- Photo 1 matches its own `:hover` rule and grows to 105%.
- Photo 2 matches `:not(:hover)` and shrinks to 95%.
- Photo 3 matches `:not(:hover)` and shrinks to 95%.

When the pointer leaves the composition, neither hover rule
applies and all photographs return to their original size.

If the composition itself is hovered but no individual
photograph is hovered, all three photographs match the
shrinking rule.

Because `transition` is declared on the base photograph
style, these changes animate smoothly in both directions.

The interaction is achieved entirely through CSS without
JavaScript or additional state classes.

> **Mental model:** Use the parent's state to activate a group
> behavior, then use `:not()` to exclude individual elements
> from that behavior.

### Modern Browser Outline Rendering

The course uses `border-radius: 2px`, but modern Chrome renders
offset outlines differently from the older browser used in the course.

Our testing confirmed:

- `0px` — square outline.
- `0.1px` — rounded outline.
- `2px` — rounded outline.

Even a very small positive border radius produces noticeably
rounded outline corners when combined with the large outline offset.

We deliberately retained `border-radius: 0` because we prefer the
square outline and do not need additional markup to achieve it.

> **Project note:** Identical CSS can produce different visual
> results in older and newer browsers.

### Debugging Breadcrumb — Sass Compilation

Live Server was detecting changes, but the Sass compiler was not
updating the generated stylesheet.

Comparing the SCSS source, compiled CSS, and computed properties
in DevTools helped identify the problem.

Both development processes must remain running:

```bash
npm run compile:sass
npm start
```

Run these in separate terminals.

- Sass watches and compiles the SCSS source.
- Live Server serves and refreshes the page.
- `style.css` and `style.css.map` are generated files.

A successful Sass compilation replaces the generated stylesheet
rather than merging changes into its existing contents.---

> **Debugging breadcrumb:** Before investigating unexpected CSS behavior,
> verify that the browser is actually receiving the latest compiled CSS.

---

## Lesson 38 — Building the Features Section

**Date:** December 12, 2026

### Overview

The Features section introduces a reusable feature box component,
layered backgrounds, and diagonal section boundaries using CSS
transformations.

### 1. Files Created and Modified

| File | Changes |
| :--- | :--- |
| `index.html` | Features section markup |
| `sass/components/_feature-box.scss` | New reusable feature box component |
| `sass/pages/_home.scss` | Section background, skew, and overlap |
| `sass/main.scss` | Import the new component partial |
| `css/style.css` | Regenerated stylesheet |
| `css/style.css.map` | Regenerated source map |

The Linea Basic icon font stylesheet and its supporting font files
were also added to the project.

---

### 2. Component-Oriented Architecture

The Features section demonstrates how independent architectural
layers can work together to create a complete page section.

![Features section architecture](notes-assets/feature-box-architecture.svg)

| Layer | Responsibility |
| :--- | :--- |
| `.section-features` | Section background, spacing, and diagonal presentation |
| `.row` | Grid container |
| `.col-1-of-4` | Column width and gutters |
| `.feature-box` | Component appearance and interactive behavior |

The feature box does not determine where it appears or how much
space it occupies within the grid. Those responsibilities belong
to the surrounding layout.

Once the initial component was styled, creating the remaining
three feature boxes required only repeating the HTML structure
and changing the content.

```html
<div class="col-1-of-4">
    <div class="feature-box">
        <i class="feature-box__icon icon-basic-world"></i>

        <h3 class="heading-tertiary u-margin-bottom-small">
            Explore the world
        </h3>

        <p class="feature-box__text">
            Lorem ipsum dolor sit amet.
        </p>
    </div>
</div>
```

Every instance automatically receives the same styling and hover
behavior. Future changes to `_feature-box.scss` affect all instances
without requiring changes to their individual HTML.

#### Column Width vs. Column Position

Grid classes describe the width or span of a column, not its
position within a row.

Four equal-width columns therefore require four instances of
`.col-1-of-4`, rather than progressively increasing the numerator.

> **Mental model:** The section controls the surrounding presentation,
> the grid controls the layout, and the component controls its own
> appearance and behavior.

---

### 3. Icon Fonts and Gradient Styling

The Linea Basic icon font provides graphical symbols as font glyphs,
allowing them to be styled using ordinary text properties.

```html
<i class="feature-box__icon icon-basic-world"></i>
```

The two classes have independent responsibilities:

- `feature-box__icon` provides shared component styling.
- `icon-basic-world` selects the specific glyph.

#### Gradient Effect

The same gradient technique previously used for our secondary
heading can also be applied to icon fonts.

```scss
background-image: linear-gradient(
    to right,
    $color-primary-light,
    $color-primary-dark
);
background-clip: text;
color: transparent;
```

![Gradient icon property interactions](notes-assets/gradient-icon.svg)

The three properties work together:

1. `background-image` creates the gradient.
2. `background-clip: text` restricts the visible background
   to the shape of the glyph.
3. `color: transparent` removes the original text fill,
   revealing the gradient beneath it.

This demonstrates how an existing CSS technique can be reused
for a different visual purpose.

---

### 4. Layered Backgrounds

The Features section combines a semi-transparent gradient with
a background photograph.

```scss
background-image: linear-gradient(
    to right bottom,
    rgba($color-primary-light, 0.8),
    rgba($color-primary-dark, 0.8)),
    url(../img/nat-4.jpg);

background-size: cover;
```

CSS supports multiple background images separated by commas.
The first listed background is rendered above subsequent layers.

In this implementation:

- The green gradient forms the upper layer.
- The photograph forms the lower layer.
- The gradient's alpha values allow the photograph to remain visible.

Using transparency within the gradient colors avoids affecting
the opacity of the section's contents.

The same principle is used for the translucent white background
of the feature boxes.

---

### 5. Parent Skew and Child Counter-Skew

Unlike the header, which uses `clip-path` to create a diagonal
bottom edge, the Features section uses a transformation.

```scss
.section-features {
    transform: skewY(-7deg);

    & > * {
        transform: skewY(7deg);
    }
}
```

![Parent skew and child counter-skew](notes-assets/skew-counter-skew.svg)

Applying `skewY(-7deg)` creates diagonal top and bottom edges.

However, because the entire section is transformed, its contents
are also visually skewed.

Applying an equal but opposite transformation to the section's
direct children counteracts the parent's skew, restoring the
normal appearance of the content.

In our implementation, the direct child is the grid row.
Counter-skewing the row also corrects the appearance of the
feature boxes contained within it.

#### Clip-Path vs. Skew

| Characteristic | `clip-path` | `skewY()` |
| :--- | :--- | :--- |
| Technique | Clips the visible area | Transforms the element's geometry |
| Changes original layout space | No | No |
| Distorts the content | No | Yes |
| Requires counter-transformation | No | Yes, if content must remain upright |

> **Mental model:** Skew the container to create the desired
> section geometry, then reverse the transformation on its content.

---

### 6. Direct-Child and Universal Selectors

The nested Sass selector:

```scss
& > * {
    transform: skewY(7deg);
}
```

Compiles to:

```css
.section-features > * {
    transform: skewY(7deg);
}
```

Each part of the selector has a distinct purpose:

| Symbol | Purpose |
| :---: | :--- |
| `&` | References the parent Sass selector |
| `>` | Selects direct children only |
| `*` | Matches any element type |

Using the direct-child combinator allows us to counter-skew
the immediate children without applying additional transformations
to every nested element.

This also avoids coupling the section styling to a particular
child class, such as `.row`.

---

### 7. Negative Margins and Document Flow

CSS transformations change an element's visual geometry without
changing the original space it occupies in the document flow.

Consequently, skewing the Features section can expose a gap
between it and the preceding About section.

```scss
margin-top: -10rem;
```

The negative margin pulls the Features section upward, creating
an overlap that conceals this gap.

Unlike a transformation, a negative margin affects the element's
position within the normal layout.

This is conceptually similar to the negative margin used beneath
the clipped header, although the diagonal edges are produced
using different techniques.

#### Ultrawide Viewport Limitation

During testing, we discovered that the fixed `-10rem` margin
eventually becomes insufficient on very wide viewports.

This occurs because the vertical displacement produced by a
Y-axis skew increases as the element becomes wider, while the
negative margin remains fixed.

For a centered transform origin:

```text
Vertical displacement at either edge
    = (section width / 2) × tan(skew angle)
```

Using the absolute magnitude of our 7-degree skew:

| Section Width | Vertical Edge Displacement |
| :--- | ---: |
| 1280px | 79px |
| 1920px | 118px |
| 2560px | 157px |
| 3440px | 211px |

With our current root font size of 10px, `-10rem` provides
100px of overlap.

Once the vertical displacement exceeds that overlap, a visible
gap can appear.

A responsive margin or an alternative diagonal layout technique
could address this limitation.

For now, the instructor's implementation has been retained.
We will revisit the issue when working on responsive design.

> **Mental model:** A fixed spacing value may not adequately
> compensate for geometry that changes with viewport width.

---