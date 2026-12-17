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

## Lessons 39–41 — Building the Interactive Tour Cards

### 1. Card Functionality — Positioning, Perspective, and 3D Rotation

The Tours section introduces a reusable card component with two
independently styled faces. Hovering over the card rotates its front
face away and its back face toward the viewer, creating the appearance
of a single object turning over.

The card is implemented in `sass/components/_card.scss`.

#### Card Structure and Reserved Layout Space

The component contains two sibling elements representing its front
and back faces. The shared `card__side` class provides their common
styling, while modifiers identify the face and its visual variation.

Simplified structure of the first tour card:

```html
<div class="card">
    <div class="card__side card__side--front">
        ...
    </div>

    <div class="card__side card__side--back card__side--back-1">
        ...
    </div>
</div>
```

The relevant Sass is:

```scss
.card {
    perspective: 150rem;
    position: relative;
    height: 52rem;

    &__side {
        height: 52rem;
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
    }
}
```

![Card face positioning and reserved layout space](notes-assets/card-face-layout.svg)

- `position: relative` on `.card` establishes the containing block
  for the two absolutely positioned faces.
- `position: absolute` removes both faces from normal document flow.
- `top: 0` and `left: 0` position them at the same starting point.
- `width: 100%` makes each face fill the card's width.
- Both faces use `height: 52rem`, so they occupy matching areas.

Absolutely positioned elements do not contribute to their parent's
normal-flow height. Without the explicit height on `.card`, its two
faces would still have dimensions, but the parent would not reserve
that vertical space within the grid.

The matching height declarations are therefore intentional in our
current implementation. With our current 10px root font size,
`52rem` corresponds to 520px.

The surrounding float grid determines the card's available width.
The component determines its own height and the positioning of its
faces.

> **Mental model:** The parent reserves the space; the two faces
> occupy that same space independently.

#### Understanding 3D Perspective

```scss
.card {
    perspective: 150rem;
}
```

Perspective creates a sense of distance when elements are transformed
in three-dimensional space. A surface closer to the viewer appears
larger, while a surface farther away appears smaller.

CSS uses three spatial axes:

| Axis | Direction |
| :--- | :--- |
| X | Horizontal (positive toward the right) |
| Y | Vertical (positive downward) |
| Z | Depth (positive toward the viewer) |

`perspective` defines the viewing distance from the untransformed
Z = 0 plane. In our project, `150rem` is approximately 1500px.
It is not the depth of the card or the distance the card moves.

When the card rotates around its Y-axis, one edge moves toward the
viewer and the other moves away. Perspective changes the projected
size of those edges, making the rotation look three-dimensional.

![Comparison of different perspective distances](notes-assets/card-perspective.svg)

The diagram compares the same illustrative card geometry and rotation
at three perspective settings. The width is illustrative because our
actual card width depends on the surrounding grid.

| Perspective | Visual effect |
| :--- | :--- |
| `30rem` | Stronger perspective; the near and far edges differ more in size. |
| `150rem` | Our implementation; a more restrained depth effect. |
| `none` | No perspective projection; rotation still occurs, but both vertical edges remain the same height. |

A smaller perspective distance exaggerates the depth effect. A larger
one makes the projection look flatter. A very small distance can
produce extreme distortion, so the value must suit the object's size.

Perspective itself does not rotate the card or animate anything.
The visible effect comes from combining it with a 3D transformation.

##### Perspective Origin

The `perspective-origin` property controls the location of the
vanishing point relative to the parent.

```scss
perspective-origin: 50% 50%;
```

This is the default, equivalent to `center`. We do not explicitly
set it in Natours.

Changing the origin alters the viewpoint from which the 3D scene
is projected. Changing the perspective distance alters the strength
of the depth effect. Neither changes the card's rotation angle.

This should not be confused with `transform-origin`, which controls
the pivot around which the transformed element rotates. Our faces
use the default centered pivot.

##### Perspective Property vs. Transform Function

CSS provides two related approaches:

```scss
// Perspective applied to the parent.
.card {
    perspective: 150rem;
}
```

```scss
// Alternative: perspective applied within an element's transform.
transform: perspective(150rem) rotateY(-180deg);
```

The property gives the transformed children a common perspective
reference. The function adds perspective to an individual element's
transform sequence, where transform order also matters.

We use the parent property because both card faces need a consistent
viewpoint. Our example does not require a nested 3D scene or an
additional `transform-style: preserve-3d` declaration.

> **Mental model:** Perspective controls how we view the rotation;
> `rotateY()` controls the rotation itself.

#### Y-Axis Rotation and Face Visibility

The front face begins in its normal orientation. The back face is
initially rotated by 180 degrees:

```scss
&__side {
    backface-visibility: hidden;

    &--back {
        transform: rotateY(180deg);
    }
}
```

`rotateY()` rotates an element around its vertical axis, much like
turning a playing card sideways about its center.

A single HTML element has a reverse, mirrored surface when rotated
away from the viewer. By default that reverse surface can be visible.
`backface-visibility: hidden` prevents it from being drawn when the
reverse side faces the viewer.

This is not the same as hiding our `.card__side--back` element
permanently. Both elements have their own front and reverse surfaces.
Initially the front element faces the viewer and the back element's
reverse surface is hidden. During the flip, their roles exchange.

#### Coordinating Both Faces During Hover

The card's hover rules are:

```scss
&:hover &__side--front {
    transform: rotateY(-180deg);
}

&:hover &__side--back {
    transform: rotateY(0);
}
```

Sass expands these selectors to:

```css
.card:hover .card__side--front {
    transform: rotateY(-180deg);
}

.card:hover .card__side--back {
    transform: rotateY(0);
}
```

The parent detects the hover state, while only its child faces
rotate. This preserves the parent's stationary layout footprint
and avoids making the hover trigger itself rotate away from the
pointer. The transformed descendants can still participate in
normal browser hover hit testing.

![Coordinated rotation of the two card faces](notes-assets/card-coordinated-rotation.svg)

| Rotation progress | Front face | Back face | Visible surface |
| :--- | ---: | ---: | :--- |
| Rest | 0° | 180° | Front |
| 25% | -45° | 135° | Front |
| 50% | -90° | 90° | Edge-on |
| 75% | -135° | 45° | Back |
| Hovered | -180° | 0° | Back |

These percentages describe angular progress, not elapsed time.
The `ease` timing function changes how quickly the angles progress.

Both faces decrease their rotation angle by 180 degrees. Since they
use matching dimensions, transform origins, perspective and transition
settings, their relative orientation stays 180 degrees apart as they
rotate together.

The shared transition is declared on the base face style:

```scss
transition: all 0.8s ease;
```

This animates the change both when entering hover and when returning
to the resting state. The card therefore turns over and back again
without JavaScript or manually managed state.

> **Mental model:** Two independent HTML elements behave visually
> like opposite sides of a single rotating card.

#### Debugging Breadcrumb — Inconsistent Rotation Direction

During development, the card flip initially appeared slightly wrong
even though both faces reached their intended final orientations.

The original front-face hover rotation was `rotateY(180deg)`, while
the back face moved from `180deg` to `0deg`.

```text
Original:
Front:    0° -> 180°   (increasing)
Back:   180° ->   0°   (decreasing)

Corrected:
Front:    0° -> -180°  (decreasing)
Back:   180° ->    0°  (decreasing)
```

The original front and back faces rotated in opposite directions.
Although `180deg` and `-180deg` represent the same final orientation,
the transition to those values follows a different rotation path.
That difference caused the two faces to appear to turn independently
rather than as one object.

We temporarily increased the shared transition duration from `0.8s`
to `8s` to examine the movement more closely. This made the problem
much easier to see and verify. We changed the front-face hover
rotation to `-180deg` and restored the original transition duration.

The issue was noticed and corrected before watching the instructor's
correction at the beginning of Lesson 40.

> **Debugging breadcrumb:** When an animation technically works but
> looks wrong, slow it down and examine its intermediate states.
> Correct final values do not guarantee a correct transition path.

### 2. Front-Face Styling — Photographs, Backgrounds, and Clipping

Each tour card uses a different photograph and color palette, while
sharing the same picture dimensions, background sizing, blending mode,
and diagonal clipping boundary.

#### Shared Picture Styling and Visual Variants

The first tour card uses two classes on the same element:

```html
<div class="card__picture card__picture--1">
    &nbsp;
</div>
```

The photograph is a CSS background rather than an `<img>` element.
The non-breaking space (`&nbsp;`) is retained from the course markup,
although the explicit height means it is not required to give the
picture its size.

```scss
&__picture {
    background-size: cover;
    height: 23rem;
    background-blend-mode: screen;
    clip-path: polygon(0 0, 100% 0, 100% 85%, 0 100%);

    &--1 {
        background-image:
            $gradient-secondary,
            url(../img/nat-5.jpg);
    }

    &--2 {
        background-image:
            $gradient-primary,
            url(../img/nat-6.jpg);
    }

    &--3 {
        background-image:
            $gradient-tertiary,
            url(../img/nat-7.jpg);
    }
}
```

Sass compiles the base and modifier selectors into independent CSS
classes such as `.card__picture` and `.card__picture--1`.

The modifier does not inherit the base class's properties merely
because it is nested inside it in Sass. Both selectors match the
same HTML element, so their declarations work together.

| Variant | Shared gradient | Photograph |
| :--- | :--- | :--- |
| Sea Explorer | `$gradient-secondary` | `nat-5.jpg` |
| Forest Hiker | `$gradient-primary` | `nat-6.jpg` |
| Snow Adventurer | `$gradient-tertiary` | `nat-7.jpg` |

The same opaque gradient variables also style the corresponding
back faces. We will cover the rationale for abstracting these
expressions in the Sass architecture section.

The image URLs are resolved relative to the compiled stylesheet
(`Natours/css/style.css`), not the source Sass partial:

```text
css/style.css
    ../          -> Natours/
    img/         -> Natours/img/
    nat-5.jpg    -> photograph
```

This relative path works both locally and on our hosted GitHub Pages
site without requiring a deployment-specific absolute URL.

#### Background Sizing with `cover`

```scss
background-size: cover;
height: 23rem;
```

The picture has a fixed height of `23rem` (approximately 230px
with our current root font size). Its width follows the available
card width.

`cover` scales an image proportionally until it completely covers
its background positioning area. It preserves the photograph's
aspect ratio, but part of the photograph may extend outside that area
and be cropped from view.

![Background sizing: contain versus cover](notes-assets/card-background-size.svg)

| Value | Behavior |
| :--- | :--- |
| `contain` | Fits the entire image inside the area; may leave uncovered space. |
| `cover` | Fills the entire area; may crop the image. |
| `100% 100%` | Forces both dimensions to match the area; may distort the image. |

The diagram uses an illustrative 4:3 photograph and a wider 2:1
picture area. To isolate the sizing behavior, it assumes no background
repetition. Our actual card dimensions and image aspect ratios vary.

For a photograph of width W and height H, the scale factor for
`cover` is the larger of the two ratios:

```text
scale = max(area width / W, area height / H)
```

This ensures that neither scaled image dimension is smaller than
its corresponding area dimension.

`background-position` determines which portion remains visible when
the image is cropped. We do not explicitly set it in the card, so
it uses the default `0% 0%` (top left), rather than centering the crop.

Because our background has multiple layers, the single
`background-size: cover` value applies to both. The photograph
has an intrinsic aspect ratio; the CSS gradient does not and fills
the available background area.

> **Mental model:** `cover` fills the frame without stretching the
> photograph out of proportion. Cropping is the trade-off.

#### Layered Backgrounds and Screen Blending

As in the Features section (Lesson 38), the first background listed
is painted above the subsequent background layers.

```scss
background-image:
    $gradient-primary,
    url(../img/nat-6.jpg);
```

Unlike the Features section, however, these card gradients are opaque.
The photograph remains visible because we use a blending mode:

```scss
background-blend-mode: screen;
```

This is similar to choosing Screen as a layer blending mode in
Photoshop. Rather than just making the top layer partially transparent,
Screen combines the color channels of overlapping layers.

For opaque colors, its formula for each normalized color channel is:

```text
result = 1 - (1 - backdrop) * (1 - source)
```

Each input ranges from 0 (no channel intensity) to 1 (full intensity).
The result is at least as light in each channel as either input.

![Screen blending of a gradient and photograph](notes-assets/card-screen-blend.svg)

Some useful reference points:

- Blending with black leaves the other color unchanged.
- Blending with white produces white.
- Blending intermediate values produces a lighter result.
- Dark areas of the photograph take on the gradient's color, while
  brighter areas become lighter and can approach white.

For example, screening two channels with an intensity of 0.5 produces
0.75, not 0.5. This is why Screen is a lightening blend mode.

The diagram uses one color from the green palette (`#28b485`) and
four grayscale sample pixels to isolate the operation. The real card
uses a continuous gradient and a full-color photograph.

A useful distinction between our two implementations:

| Features section | Tour cards |
| :--- | :--- |
| Semi-transparent gradient above a photograph. | Opaque gradient blended with a photograph. |
| Uses `rgba()` to control alpha. | Uses `background-blend-mode: screen`. |
| Normal alpha compositing. | Color-channel blending. |

Neither approach requires reducing the opacity of the whole element.
The card heading and other content remain independently styled.

`background-blend-mode` blends background layers with each other and
with the element's background color. It is different from
`mix-blend-mode`, which blends an element with its backdrop.

> **Mental model:** Alpha controls how much of a layer contributes;
> a blend mode controls how overlapping colors are combined.

#### Creating the Diagonal Edge with `clip-path`

We previously used `clip-path` in the hero header to create a diagonal
lower boundary. The card uses the same technique with percentage-based
coordinates:

```scss
clip-path: polygon(0 0, 100% 0, 100% 85%, 0 100%);
```

Each polygon point is an X/Y coordinate measured from the top-left
corner of the reference box (the picture's border box by default).
The percentages are relative to its width and height, respectively.

![Card picture polygon coordinates and clipped area](notes-assets/card-picture-clip.svg)

| Point | Coordinate | Position |
| :--- | :--- | :--- |
| A | `0 0` | Top-left corner. |
| B | `100% 0` | Top-right corner. |
| C | `100% 85%` | Right edge, 85% down the picture. |
| D | `0 100%` | Bottom-left corner. |

The browser connects A to B, B to C, C to D, and closes the polygon
from D back to A. The diagonal from C to D removes a triangular
portion of the visible picture at the bottom right.

With our picture height of `23rem`:

```text
Right edge of visible picture = 23rem * 0.85 = 19.55rem
Clipped height at right edge  = 23rem * 0.15 =  3.45rem
```

With a 10px root font size, that corresponds to 195.5px and 34.5px.
The width of the triangle varies with the card's width.

The clipped area is not painted white by `clip-path`. It is no longer
visible, revealing the white background of the front card face:

```scss
&--front {
    background-color: $color-white;
}
```

The picture still occupies its full `23rem` height in the layout.
Clipping changes what is visible, not the original layout dimensions.
The following card content does not automatically move up into the
clipped-away triangle.

> **Mental model:** The polygon is a visible mask over the picture,
> not a change to the picture's layout dimensions.

#### Rounded Corners and Overflow Clipping

The shared card face already uses:

```scss
border-radius: 3px;
overflow: hidden;
```

The picture extends to the edges of that face. Without clipping,
its rectangular upper corners could extend outside the parent's
rounded boundary. `overflow: hidden` clips the descendant content
at the rounded overflow boundary, keeping the photograph within
the card's silhouette.

These are two independent clipping operations:

- The card face's rounded overflow boundary contains its contents.
- The picture's polygon creates its angled lower boundary.

During the lesson, the instructor encountered a browser rendering
problem with the top corners and added further compatibility styling
to the picture. Our browser continued to render all three cards with rounded
corners correctly at that stage, so we retained the existing
implementation rather than adding an unnecessary workaround.

This is an observation from our testing, not a guarantee of identical
behavior in every browser. We can revisit compatibility during the
responsive design and browser-testing portion of the course.

> **Project note:** Test the behavior before adopting a historical
> browser workaround. Preserve a working implementation when no
> additional declarations are needed for the current environment.

### 3. Decorative Headings — Inline Fragmentation and Box Decoration

The tour names appear on colored strips that follow the width of
individual lines of text. The strips sit over the photograph and
extend slightly beyond its diagonal lower edge.

#### Heading Structure and Positioning

The Forest Hiker uses a single heading containing a single span:

```html
<h4 class="card__heading">
    <span class="card__heading-span card__heading-span--2">The Forest Hiker</span>
</h4>
```

There is no manual line break or separate span for each word.
The heading controls the placement and typography, while the span
controls the decoration around the text.

```scss
&__heading {
    font-size: 2.8rem;
    font-weight: 300;
    text-transform: uppercase;
    text-align: right;
    color: $color-white;

    position: absolute;
    top: 12rem;
    right: 2rem;
    width: 75%;
}
```

The front card face is already positioned absolutely, so it provides
the containing block for this heading.

- `top: 12rem` places the heading over the lower part of the picture.
- `right: 2rem` leaves a consistent inset from the right card edge.
- `width: 75%` constrains the space available for the heading text.
- `text-align: right` aligns the inline content on each line to the
  right edge of the heading box.

At the full width of our current grid, a card is 34rem wide.
The heading therefore has 25.5rem of available width. At our current
root font size of 10px, that is 255px.

When the text and its applicable horizontal padding no longer fit on
one line, the browser wraps the text at an available break opportunity.
The amount of wrapping depends on the heading width, font, content,
and padding. It is not a hard-coded two-line layout.

The heading itself is positioned over the picture, but it is not a
child of the picture. They are siblings inside the front face. The
picture's `clip-path` therefore does not clip the heading.

#### One Span, Multiple Visual Fragments

The span uses its normal inline display behavior. Inline elements
can continue across multiple lines of text.

When the span wraps, the browser lays it out as multiple visual
box fragments. It is still one element in the HTML and DOM.

```text
One HTML span: The Forest Hiker

Possible rendered lines:
             THE FOREST
                  HIKER
```

This is different from placing each line in its own element.
The browser decides where to wrap the text automatically.

The span's shared styling is:

```scss
&__heading-span {
    padding: 1rem 1.5rem;
    box-decoration-break: clone;
}
```

The padding shorthand gives it 1rem above and below the text,
and 1.5rem on the left and right.

#### `box-decoration-break`: Slice vs. Clone

The property determines how decorations are drawn when an element's
box is divided into fragments.

![How slice and clone decorate wrapped inline fragments](notes-assets/card-box-decoration-break.svg)

With the default `slice` behavior, imagine one long decorated strip
being cut at the line break. The original beginning and ending retain
their padding, but the newly cut horizontal edges do not receive
additional padding. The background is treated as a continuous design
across the fragments, rather than restarting on each line.

With `clone`, each visual fragment receives a complete set of its
own decorations. Both ends of each line receive horizontal padding,
and each fragment has its own background treatment.

| Property or behavior | `slice` (default) | `clone` |
| :--- | :--- | :--- |
| Original HTML span | One | One |
| Natural text wrapping | Yes | Yes |
| Horizontal padding at a break | Not repeated | Repeated on both fragments |
| Gradient background | Treated as a continuous decoration | Drawn independently per fragment |
| Borders and rounded corners, if present | Cut at fragment boundaries | Applied independently per fragment |

The extra horizontal padding with `clone` can also affect how much
text fits on a line, but the property does not insert a line break
itself. The browser's inline layout still determines the wrapping.

> **Mental model:** `slice` cuts one decorated strip into pieces;
> `clone` decorates each piece as if it were its own box.

#### Why the Heading Strips Look the Way They Do

The following diagram illustrates our right-aligned heading using
the existing Natours dimensions and padding. The picture background
is simplified to make the decoration easier to examine.

![Comparison of slice and clone in the Natours heading](notes-assets/card-heading-fragments.svg)

With `slice`, the first line has padding at its left end but not its
right end. The last line has padding at its right end but not its
left end. This makes the text appear unevenly spaced inside the strips.

With `clone`, both lines have 1.5rem of padding at each horizontal
end. Their right edges align, and the colored strips extend to the
left according to the length of their respective text.

The vertical padding is also visible on each fragment. However,
vertical padding on a normal inline span does not push the line
boxes farther apart. Line spacing is governed by `line-height`.

Our inherited line-height of 1.7, combined with the heading's
2.8rem font size, gives a line height of 4.76rem. The painted
background extends beyond the text's normal inline box because of
the 1rem vertical padding. This can make adjacent strips touch or
slightly overlap, as they do in our current implementation.

The exact amount depends on font metrics and browser rendering.
We do not need to add separate margins or create additional spans
to reproduce this appearance.

#### Translucent Heading Gradients

The heading span's numbered modifiers provide the color variation.
For the Forest Hiker:

```scss
&__heading-span {
    padding: 1rem 1.5rem;
    box-decoration-break: clone;

    &--2 {
        background-image: linear-gradient(
            to right bottom,
            rgba($color-primary-light, $alpha-85),
            rgba($color-primary-dark, $alpha-85)
        );
    }
}
```

The heading and photograph use the same palette but different
background techniques. The photograph uses Screen blending with an
opaque gradient, whereas the heading uses an ordinary gradient with
85% alpha in its colors.

This allows the photograph to remain partially visible beneath the
heading background without reducing the opacity of the white text.
With `clone`, the gradient is painted separately for each fragment.

We will discuss the choice to abstract `$alpha-85` rather than the
complete translucent gradients in the Sass architecture section.

#### Experimenting with the Property

A useful way to inspect this behavior is to select the heading span
in DevTools and temporarily switch between:

```css
box-decoration-break: slice;
box-decoration-break: clone;
```

Keep the heading width and padding unchanged. Compare the two ends
of each line and the gradient treatment, not just the text wrapping.

A separate Chromium test using a 340px card, Lato, and our heading
styles confirmed that the same heading wrapped onto two lines in
both modes. The extra horizontal padding appeared at the fragment
ends only with `clone`. The second diagram uses the measured
fragment positions from that simplified test, not a live-site capture.

Changing the heading width or font size is another useful test:
if the entire span fits on one line, there is no inline break to
produce this particular difference between `slice` and `clone`.

> **Project note:** Our heading wraps naturally because of its available
> width. `box-decoration-break: clone` is responsible for making the
> resulting fragments look individually decorated, not for creating
> the line breaks themselves.

### 4. Tour Details and Back-Face Styling — Pricing and Call to Action

The remaining card content consists of the tour details on the front
face and the pricing and booking controls on the back face.

#### Tour Details — Container and List Spacing

The front face contains an unordered list of tour information:

```html
<div class="card__details">
    <ul>
        <li>3 day tours</li>
        <li>Up to 30 people</li>
        <li>2 tour guides</li>
        <li>Sleep in cozy hotels</li>
        <li>Difficulty: easy</li>
    </ul>
</div>
```

```scss
&__details {
    padding: 3rem;

    ul {
        list-style: none;
        width: 80%;
        margin: 0 auto;

        li {
            text-align: center;
            font-size: 1.5rem;
            padding: 1rem;

            &:not(:last-child) {
                border-bottom: 1px solid $color-grey-light-2;
            }
        }
    }
}
```

The spacing is divided between three levels rather than being
controlled by one element.

![Tour details container, list width, and item padding](notes-assets/card-details-layout.svg)

| Element | Responsibility |
| :--- | :--- |
| `.card__details` | Provides 3rem of padding around the list. |
| `ul` | Occupies 80% of the parent's content width and is centered using automatic horizontal margins. |
| `li` | Adds 1rem of internal padding around each item and centers its text. |

The list's 80% width is calculated from the details container's
**content area**, after its horizontal padding has been accounted for.
It is not 80% of the entire card width.

For example, at an illustrative card width of 340px and our current
10px root font size:

```text
Details content width = 340px - 30px - 30px = 280px
List width            = 280px * 0.8 = 224px
Auto margin per side  = (280px - 224px) / 2 = 28px
```

`margin: 0 auto` sets the vertical margins to zero and the horizontal
margins to auto. The browser distributes the remaining horizontal
space equally, centering the list box itself. The `text-align` rule
then centers the text within each list item.

`list-style: none` removes the bullets. The list still retains its
semantic unordered-list structure in HTML.

The nested `&:not(:last-child)` selector compiles to:

```css
.card__details ul li:not(:last-child) {
    border-bottom: 1px solid #eee;
}
```

The four separators divide the five items without adding an extra
border below the last one. As in our grid and paragraph styling,
this is automatic structural spacing rather than a manually applied
utility class.

> **Mental model:** The outer padding sets the breathing room, the
> list width and auto margins position the list, and the item padding
> controls spacing within it.

#### Back-Face Structure — Grouping the CTA

CTA stands for **call to action**. In this component, the CTA groups
both the price information and the booking link so they can be
positioned together.

```html
<div class="card__side card__side--back card__side--back-1">
    <div class="card__cta">
        <div class="card__price-box">
            <p class="card__price-only">Only</p>
            <p class="card__price-value">$297</p>
        </div>
        <a href="#" class="btn btn--white">Book now!</a>
    </div>
</div>
```

The back face has its own gradient modifier. The CTA and price
classes remain the same for every tour; only the content changes.

Notice that `card__price-box` and the booking link are siblings
inside `card__cta`. This relationship is important for spacing.
The link is currently a placeholder, not a working booking system.

#### Centering the Entire CTA

```scss
&__cta {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 90%;
    text-align: center;
    transform: translate(-50%, -50%);
}
```

This is the same centering technique we used in the hero header.
Here, the absolutely positioned back face provides the containing
block for the CTA.

![Centering the entire call-to-action group](notes-assets/card-cta-centering.svg)

- `top: 50%` and `left: 50%` position the CTA's top-left corner at
  the center of the card face, before translation.
- `width: 90%` gives the CTA most of the face's available width.
- `translate(-50%, -50%)` shifts the CTA by half of its own width
  and height, rather than half of the card face's dimensions.

The CTA has no fixed height. Its height is determined by the price
box, the margin beneath it, and the booking link's line box.
As its contents change, the percentage translation adjusts to its
new size.

`text-align: center` has a separate responsibility: it centers the
inline-level button inside the CTA. It also inherits through the
price box to its paragraphs, centering their text.

We therefore do not need to repeat `text-align: center` on the
price box. The translation centers the group; text alignment
centers its contents.

#### Pricing and CSS Inheritance

```scss
&__price-box {
    color: $color-white;
    margin-bottom: 8rem;
}

&__price-only {
    font-size: 1.4rem;
    text-transform: uppercase;
}

&__price-value {
    font-size: 6rem;
    font-weight: 100;
}
```

The price box establishes the white text color and the space below
its contents. Its two paragraphs provide their own typography:
the smaller uppercase label and the large, lightweight price.

The label and price inherit their color from the price box because
of the actual parent-child relationship in the HTML. They do not
inherit it simply because their class names begin with `card__price`.

Sass nesting here creates separate BEM class selectors, not a
requirement that these elements must be descendants of one another.
We could use descendant selectors to explicitly constrain the
relationship, but our current BEM structure does not need that.

The `margin-bottom` property is not inherited. It belongs to the
price box itself and creates space outside that box.

#### Debugging Breadcrumb — The Missing 8rem Gap

During the lesson, the expected gap between the price and button
was not appearing. There were two separate issues.

First, the declaration was accidentally written as:

```scss
margin-bottom: 8rems;
```

Sass accepted the unfamiliar unit and emitted the declaration,
but the browser rejected it as an invalid margin value. The correct
unit is `rem`, not `rems`.

After correcting the typo, DevTools showed that the price box had
an 80px bottom margin, but the expected gap still did not appear.
The remaining issue was the HTML nesting.

```html
<!-- Incorrect: the booking link is inside the price box. -->
<div class="card__price-box">
    <p class="card__price-only">Only</p>
    <p class="card__price-value">$297</p>
    <a href="#" class="btn btn--white">Book now!</a>
</div>
```

Because the button was inside the price box, the margin was placed
below the price and button together, rather than between them.
Moving the closing `</div>` before the booking link made the two
siblings inside the CTA, as shown in our final markup above.

![Incorrect and corrected price-box nesting, and the effect of the margin](notes-assets/card-cta-spacing.svg)

With the corrected structure, the `8rem` bottom margin creates the
intended 80px gap between the price box and the following line
containing the booking link at our current root font size.

There is another useful detail: increasing that margin increases
the total height of the CTA. Because the whole group is centered,
its top moves upward as its bottom moves downward. In this layout,
adding 80px of space moves the pricing group approximately 40px
upward and the button approximately 40px downward, assuming the
other dimensions remain unchanged.

The diagram isolates this effect with simplified box dimensions;
it is not a pixel-for-pixel browser capture.

This is why adjusting the margin produces a balanced separation
around the card's center rather than merely pushing the button
farther down.

> **Debugging breadcrumb:** A valid CSS declaration can still
> produce the wrong result when the HTML hierarchy is incorrect.
> Inspect the element that actually owns the property, its box
> model, and the relationship between its siblings and children.

> **Mental model:** Center the group as a whole, then use spacing
> between its members to arrange the contents within it.

### 5. Sass Variables and Component Architecture

The Tours section extends our existing Sass architecture. Alongside
following the course implementation, we made several independent
choices about which values to share, where to keep styling explicit,
and how the different architectural layers should work together.

#### Reusing Complete Gradient Expressions

Each tour has a corresponding color palette. The same opaque gradient
is used on its back face and as a background layer over its photograph.
Rather than repeating the complete gradient expression at each point
of use, we define it once in `abstracts/_variables.scss`:

```scss
$gradient-primary: linear-gradient(
    to right bottom,
    $color-primary-light,
    $color-primary-dark
);

$gradient-secondary: linear-gradient(
    to right bottom,
    $color-secondary-light,
    $color-secondary-dark
);

$gradient-tertiary: linear-gradient(
    to right bottom,
    $color-tertiary-light,
    $color-tertiary-dark
);
```

A Sass variable can hold a complete CSS value or expression, not just
an individual color or measurement. Here, each variable represents
an entire `linear-gradient()` value, including its direction and
both color stops.

For example, the Forest Hiker uses the primary gradient in two places
inside `.card`:

```scss
&__side {
    &--back {
        &-2 {
            background-image: $gradient-primary;
        }
    }
}

&__picture {
    &--2 {
        background-image:
            $gradient-primary,
            url(../img/nat-6.jpg);
    }
}
```

These are excerpts from the component; the common face and picture
styles are omitted here.

During compilation, Sass substitutes the complete gradient value.
The browser receives an ordinary CSS declaration, such as:

```css
.card__side--back-2 {
    background-image: linear-gradient(to right bottom, #7ed56f, #28b485);
}
```

The same gradient expression is expanded into the photograph's
layered background. Sass variables are a source-level convenience;
they do not remain as `$gradient-primary` in the compiled CSS.

This abstraction is useful because the two uses are deliberately
related. Changing the primary gradient definition updates both
visual treatments when Sass recompiles the stylesheet.

We also retained a representative gradient definition in the card
partial's comments, near the first use. This allows us to understand
what the variable represents without repeatedly opening `_variables.scss`.

#### Shared Alpha Values vs. Complete Gradient Variables

The decorative heading backgrounds have a different requirement:
they use partially transparent colors so the photograph remains
visible beneath the heading.

We introduced a shared alpha value:

```scss
$alpha-85: 0.85;
```

The primary heading gradient uses it as follows:

```scss
&--2 {
    background-image: linear-gradient(
        to right bottom,
        rgba($color-primary-light, $alpha-85),
        rgba($color-primary-dark, $alpha-85)
    );
}
```

The same alpha value is used for both stops in all three heading
variants (six uses in total). An alpha of `0.85` means 85% opacity
at each color stop, not 85% transparency.

We considered abstracting the transparent colors themselves, but
chose to keep the `rgba()` calls explicit. The reader can immediately
see which palette colors are being used and that transparency is
being applied to them.

| Shared value | Reason for abstraction |
| :--- | :--- |
| Palette colors | Keep related visual treatments consistent. |
| Complete opaque gradients | Reuse the same color-and-direction expression across card surfaces. |
| `$alpha-85` | Adjust all heading gradient alpha values from one place. |
| Explicit heading `rgba()` calls | Preserve the relationship between the base color and alpha at the point of use. |

We did not extract the gradient direction into a separate variable
or create variables for every intermediate transparent color.
Those alternatives are possible, but would introduce additional
indirection without a clear benefit in our current implementation.

Similarly, the Features section's `0.8` gradient alpha remains
local to that section. We can revisit it if that value becomes
part of a genuinely shared styling requirement.

> **Mental model:** Abstract a value when its uses are deliberately
> related and should change together. Repeated syntax alone is not
> necessarily a reason to introduce another variable.

#### Shared BEM Classes and Modifiers

As demonstrated in Sections 1 and 2, our component combines shared
classes with modifiers on the same HTML element:

```html
<div class="card__side card__side--back card__side--back-2">
    ...
</div>
```

- `card__side` supplies common dimensions, positioning, transitions,
  rounded corners, overflow clipping and shadow.
- `card__side--back` supplies the initial back-face rotation.
- `card__side--back-2` supplies the primary gradient.

These selectors are constructed through Sass nesting, but all three
classes match the same element. This is composition of CSS rules,
not inheritance between classes. Normal CSS cascading still applies
if the matching rules declare conflicting properties.

The same pattern allows us to reuse the button component:

```html
<a href="#" class="btn btn--green">Discover all tours</a>
```

The `btn` class supplies shared appearance and interaction behavior.
The `btn--green` modifier provides the green background, white text
and matching background for its animated pseudo-element:

```scss
&--green {
    background-color: $color-primary;
    color: $color-white;

    &::after {
        background-color: $color-primary;
    }
}
```

Matching the pseudo-element's background to the button preserves
the existing expanding and fading hover effect in the new color
variant. No separate copy of the button animation is needed.

#### Utility Classes and Layout Responsibilities

The About section introduced our alignment and bottom-margin
utilities. We extended that collection during the Tours lesson:

| Utility | Declaration |
| :--- | :--- |
| `.u-center-text` | `text-align: center` |
| `.u-margin-bottom-small` | `margin-bottom: 1.5rem` |
| `.u-margin-bottom-medium` | `margin-bottom: 4rem` |
| `.u-margin-bottom-big` | `margin-bottom: 8rem` |
| `.u-margin-top-big` | `margin-top: 8rem` |
| `.u-margin-top-huge` | `margin-top: 10rem` |

Utilities are small, reusable styling adjustments. Unlike structural
selectors such as `:not(:last-child)`, margin utilities apply to
whichever elements explicitly receive their classes in the HTML.

The Tours section provides a useful example of combining them:

```html
<div class="u-center-text u-margin-top-huge">
    <a href="#" class="btn btn--green">Discover all tours</a>
</div>
```

The wrapper centers the inline-block button and adds `10rem` of
space above its own box. The button is outside the card grid and
requires no Tours-specific button selector. Its appearance and
hover behavior come from the existing button component.

This follows the component-oriented architecture introduced in
Lesson 38 with our feature boxes:

| Layer | Responsibility in the Tours section |
| :--- | :--- |
| `.section-tours` | Section background, vertical padding and overlap with Features. |
| `.row` | Grid container and overall row layout. |
| `.col-1-of-3` | Width and gutters of each tour column. |
| `.card` | Card appearance, dimensions and interactive behavior. |
| `.btn` and modifiers | Shared button styling and visual variants. |
| `u-` utility classes | Explicit alignment and spacing adjustments. |

Each card can be placed in a different layout without rewriting its
internal styling, subject to its current size and responsive limits.
We still have responsive design work ahead of us.

The three-column grid and repeated card markup demonstrate this
separation: the cards share their behavior, while their content and
numbered modifiers distinguish the individual tours.

> **Mental model:** The page arranges the sections, the grid arranges
> the components, the components define their appearance and behavior,
> and utilities provide small adjustments where needed.

### 6. Additional Debugging and Development Breadcrumbs

The earlier sections document the card rotation issue, invalid
`8rems` unit, incorrect CTA nesting, and browser-specific corner
rendering. Two additional experiences are worth preserving here.

#### Stale Sass Output — Verify Each Stage

While styling the decorative card heading, the padding was present
in the saved Sass source but missing from the generated CSS.

This was similar to our earlier Sass compilation issue during the
About section, but this time the source declaration itself was
correct. We needed to distinguish a styling problem from a problem
with the development tooling.

```text
Saved SCSS source
       |
       v
Sass compilation
       |
       v
Generated css/style.css
       |
       v
Browser stylesheet and computed styles
```

From the repository root, we used a fresh Sass compilation to
inspect the generated rule independently of the running watcher:

```powershell
npx sass --silence-deprecation=import Natours/sass/main.scss |
    Select-String -Pattern "card__heading-span" -Context 0,3
```

- With no output filename, Sass writes the compiled CSS to standard
  output rather than overwriting `style.css`.
- `Select-String` filters the output to the heading-span selectors
  and the following three lines of context.
- `--silence-deprecation=import` suppresses the legacy Sass import
  deprecation warnings, not ordinary compilation errors.

The fresh compilation contained the expected padding. This showed
that the saved source could compile correctly, even though the
existing stylesheet was stale.

Temporarily changing the padding, saving, restoring the intended
value, and saving again caused the watcher to regenerate the CSS.
The precise cause of the missed update was not established.

We retained our existing development workflow, with Sass watching
and compiling the source in one terminal and Live Server serving
and refreshing the page in another.

> **Debugging breadcrumb:** If the SCSS is correct but the browser
> does not reflect it, inspect the generated CSS before changing
> the implementation. A fresh compilation can help isolate a
> watcher or output problem from a source-code problem.

#### Verify Saved Changes Before Committing

During the final Tours section cleanup, the original HTML was
initially supplied again instead of the revised version. Later,
`git diff --check` exposed trailing whitespace in `_card.scss`
that should already have been removed during cleanup.

The line numbers and unchanged formatting prompted us to check
whether the revised card partial had actually been saved. After
saving the intended version, the diff summary reflected the larger
cleanup and the whitespace errors disappeared.

The expected eight modified files were then staged together,
including the source files and the generated CSS and source map.
We checked the staged file list and ran the whitespace check again
before committing.

A clean whitespace check alone does not prove that the intended
implementation is present. It is one part of the review alongside
checking the file list, actual changes, and generated output.

> **Development breadcrumb:** Verify the saved files, not just the
> contents visible in the editor. A repeatable review process helps
> catch ordinary mistakes before they enter the repository history.

The general Git commands and commit-review workflow belong in our
course-wide Git documentation, rather than being repeated here.


## Lessons 42–44 — Building the Stories Section

### 1. Story Component — Layout and Circular Text Wrapping

The Stories section introduces reusable testimonials with circular
photographs, text that follows their shape, and a skewed container.
Later lessons add animated captions and a shared background video.

The Story component is implemented in `sass/components/_story.scss`.
The section's overall spacing is managed in `sass/pages/_home.scss`.

#### Reusing the Grid Without Column Classes

Unlike the Features and Tours sections, each testimonial occupies
its own grid row. It does not require a `col-*` wrapper because
the Story component manages its own width and horizontal centering.

The following is the structure of the first testimonial, with
its completed caption included for context:

```html
<div class="row">
    <div class="story">
        <figure class="story__shape">
            <img src="img/nat-8.jpg" alt="Person on a tour" class="story__img">
            <figcaption class="story__caption">Mary Smith</figcaption>
        </figure>
        <div class="story__text">
            <h3 class="heading-tertiary u-margin-bottom-small">
                I had the best week ever with my family
            </h3>
            <p>...</p>
        </div>
    </div>
</div>
```

The caption spelling is normalized here for the example; the paragraph
is shortened to show the structure rather than the placeholder text.

The row retains the existing grid's maximum width and centering.
The Story component then establishes its own dimensions within it:

```scss
width: 75%;
margin: 0 auto;
padding: 6rem;
padding-left: 9rem;
font-size: $default-font-size;
```

At the grid's maximum width of 114rem, the story occupies 85.5rem
(855px with our current 10px root font size). The remaining 28.5rem
is divided equally between its automatic horizontal margins.

Our inherited `border-box` sizing means the padding is included
in that declared width. See our earlier notes on box sizing and
Natours Float Grid Layout for the underlying calculations.

The additional left padding is related to photograph positioning,
which we will examine separately in Section 2.

The second testimonial repeats the same structure with different
content. Neither needs a separate component style.

> **Mental model:** The row supplies the available layout space;
> the Story component decides how much of that space it occupies.

#### Grouping the Photograph and Text

The `<figure>` element groups the photograph and its associated
`<figcaption>`. The caption supplies a name associated with the
photograph, while the image's `alt` attribute describes the image.
The figure is the element we float, shape and clip, rather than
applying those operations separately to the image and caption.

The `.story__text` element groups the heading and paragraph so
that their shared counter-skew can be applied once. This follows
the same general approach as our Features section.

The figure and text wrapper are siblings. This allows the text
to flow around the floated figure while the photograph and caption
remain grouped inside it.

#### Creating a Circular Float

The relevant shape declarations are:

```scss
&__shape {
    width: 15rem;
    height: 15rem;
    float: left;

    shape-outside: circle(50% at 50% 50%);
    clip-path: circle(50% at 50% 50%);
}
```

Other positioning and transform declarations are omitted here
so we can concentrate on the two shape properties.

The figure has a square layout box measuring 15rem by 15rem.
With our current root font size, this is 150px by 150px.

The `circle()` function describes a circle using a radius and
a position:

```text
circle(50% at 50% 50%)
       |      |   |
       |      |   +-- vertical center (Y)
       |      +------ horizontal center (X)
       +------------- radius
```

For our square, the 50% radius is 7.5rem (75px), and the center
is halfway across and halfway down the box. The diameter is
therefore 15rem, exactly matching the square's dimensions.

The percentage radius is not necessarily half the width for a
non-square reference box. CSS calculates it relative to the
normalized diagonal of the reference box. We do not need that
calculation for our square photograph container.

#### `shape-outside` vs. `clip-path`

We have already used `clip-path` to create diagonal edges in the
header and tour photographs. The Stories section introduces a new
use for the same basic shape syntax: controlling text flow.

A normal left float allows surrounding inline content to wrap
around its rectangular margin box. `shape-outside` changes the
shape used for that wrapping. In our case, the lines of text can
begin closer to the top and bottom of the circle than its middle.

`clip-path` changes the visible region of the figure and its
contents. It does not, on its own, change how text wraps around
that figure or change the original box dimensions.

![Comparing circular text wrapping and visible clipping](notes-assets/story-shape-outside.svg)

| Declaration | Visible shape | Text-wrapping boundary |
| :--- | :--- | :--- |
| `float: left` only | Square | Rectangle |
| `shape-outside: circle(...)` | Square | Circle |
| `clip-path: circle(...)` | Circle | Rectangle |
| Both shape properties | Circle | Circle |

The diagram isolates the shape operations before applying our
skew, translation and photograph sizing. Its horizontal bars
represent illustrative lines of text, not exact word wrapping.

Using `shape-outside` alone can allow text to enter the corners
of the visible square because those corners are outside the
circular float area. Using `clip-path` alone leaves unnecessary
rectangular space around the visible circle. Using both gives
us matching visible and wrapping boundaries.

`shape-outside` applies to floated elements; it is not a general
outline or border property. The float must have usable dimensions
for the shape to have a meaningful area. Our explicit width and
height establish those dimensions, although other sizing methods
can also establish them.

There is a small distinction in the default reference boxes:
`shape-outside` uses the margin box, while `clip-path` uses the
border box. In this implementation the figure has no margin,
border or padding, so both circle definitions describe the same
geometry. If we changed its box model, we would need to consider
whether the two reference boxes still match.

The text is still laid out in horizontal lines; it does not
bend along a curve. The available horizontal space changes from
line to line, and the browser wraps words accordingly.

> **Mental model:** `shape-outside` tells text where it can flow;
> `clip-path` tells the browser what it can paint.

#### Development Observation — Floats and Apparent Bottom Padding

Our initial testimonial had a shorter paragraph than the course
example. The photograph appeared unusually close to the bottom
edge of the story even though the padding declaration was correct.

A floated element is removed from normal block flow while still
influencing nearby line layout. A normal block container does not
necessarily include that float when calculating its automatic height.
If the in-flow text is shorter than the float, the photograph can
extend into the area that would otherwise look like empty padding.

Extending the placeholder paragraph produced the expected visual
spacing without changing the story's padding. This was consistent
with the float-height explanation.

We have previously dealt with containing floats in our custom grid.
A clearfix or `display: flow-root` on the story would be possible
ways to ensure the story itself contains its floated photograph
when the text is shorter. Applying either would be a separate
implementation decision; we did not add either to the story here.

This may be worth revisiting if testimonials use substantially
different amounts of text or during responsive design testing.

> **Debugging breadcrumb:** If padding appears incorrect around a
> floated element, check what is determining the container's height
> before changing the padding value itself.

### 2. Photograph Positioning and Counter-Skewing

The circular shape determines how the testimonial photograph is
clipped and how the surrounding text wraps. We now need to position
that photograph within the story and create the angled appearance
without distorting the photograph or text.

#### Skewing the Story Container

As in the Features section, we use a transform to create the
angled edges of a container rather than clipping away its corners.
This time, the skew is along the X-axis instead of the Y-axis:

```scss
.story {
    transform: skewX(-12deg);
}
```

`skewX()` shifts points horizontally according to their vertical
position relative to the transform origin. This produces slanted
left and right edges while the top and bottom edges remain horizontal.
The default transform origin is the center of the story box.

The Features section instead uses `skewY(-7deg)`, which produces
slanted top and bottom edges. In both cases the transform changes
the visual geometry without changing the original layout footprint.

As before, the parent's transformation also affects its contents.
We use an equal but opposite angle to restore their orientation:

```scss
&__shape {
    transform: translateX(-3rem) skewX(12deg);
}

&__text {
    transform: skewX(12deg);
}
```

The photograph and its caption share the figure's counter-skew,
while the heading and paragraph share the text wrapper's counter-skew.
Neither needs to be counter-skewed individually.

| Element | Transformation | Responsibility |
| :--- | :--- | :--- |
| `.story` | `skewX(-12deg)` | Creates the angled testimonial container. |
| `.story__shape` | `translateX(-3rem) skewX(12deg)` | Repositions the figure and restores its upright orientation. |
| `.story__text` | `skewX(12deg)` | Restores the upright text. |

The opposite skew angles cancel the distortion of the contents,
although their positions still depend on their own transform origins
and the parent's transformation. The counter-skew does not undo the
skewed appearance of the outer story container.

See the Features section (Lesson 38) for our earlier explanation
of skewing, counter-skewing and visual versus layout dimensions.

#### Moving the Photograph Without Moving Its Float Boundary

The figure is a left float. Its circular `shape-outside` determines
where the surrounding lines of text can begin, as discussed in
Section 1.

We want additional breathing room between the visible photograph
and the text. Instead of changing the figure's margin, we apply a
horizontal translation:

```scss
&__shape {
    // Other shape declarations omitted.
    transform: translateX(-3rem) skewX(12deg);
}
```

The translation shifts the figure 3rem to the left visually.
It does not move the float's original layout position or change
its text-wrapping boundary. The text therefore continues to wrap
around the shape in its original layout location.

This distinction is useful when positioning a floated element:

| Technique | Effect |
| :--- | :--- |
| Adjusting margins | Changes the float's layout relationships and can change how the text wraps around it. |
| `translateX()` | Moves the rendered figure without moving the original float exclusion area. |

A margin is not inherently incorrect. It is simply a different
layout tool. Here, translation is useful because we want to move
the photograph independently of the existing text-wrapping geometry.

The figure and the caption inside it move together. The photograph
itself will later receive a separate transform to adjust its framing
inside that figure; that is a different operation from moving the
whole figure.

> **Mental model:** The float establishes where text wraps. The
> transform establishes where the photograph is actually drawn.

#### Why the Story Uses 9rem of Left Padding

The following two declarations initially appeared somewhat arbitrary:

```scss
.story {
    padding: 6rem;
    padding-left: 9rem;
}
```

The shorthand establishes 6rem of padding on all four sides.
The later `padding-left` declaration overrides only the left side.
The additional 3rem compensates for the figure's leftward translation.

![Story left padding, float position and photograph translation](notes-assets/story-padding-translation.svg)

The diagram separates the horizontal translation from the skewing
so that we can examine the spacing relationship independently.
The dashed circle represents the original circular float boundary,
while the solid photograph represents the figure after translation.

```text
Normal padding          = 6rem
Additional left padding = 3rem
Total left padding      = 9rem

Visual figure shift     = -3rem
Nominal photograph inset = 9rem - 3rem = 6rem
```

With our current 10px root font size, that is 90px of left padding
and a 30px leftward shift, giving a nominal inset of 60px.

Without the additional left padding, translating the photograph
from its original 6rem inset would leave only 3rem of visual space
on the left in this simplified, unskewed model. Increasing the
padding to 9rem restores the intended nominal inset while leaving
the original float boundary farther to the right.

The text still wraps around that original boundary. The visible
photograph is now farther away from the text, even though the
figure's float layout has not changed as a result of its transform.

The 3rem is the additional horizontal separation in the simplified
geometry, not a guaranteed uniform gap around the entire circle.
Actual line starts depend on the circular exclusion area, font
metrics and wrapping, and the final skewed edges change the apparent
inset at different heights.

> **Mental model:** Reserve an extra 3rem in the container, then
> translate the figure back into that space without moving the
> boundary that the text uses for wrapping.

#### Sizing the Photograph Within the Figure

The photograph is an actual HTML image rather than a CSS background:

```html
<figure class="story__shape">
    <img src="img/nat-8.jpg" alt="Person on a tour" class="story__img">
    <figcaption class="story__caption">Mary Smith</figcaption>
</figure>
```

Our initial image sizing declaration is:

```scss
&__img {
    height: 100%;
}
```

The image's height follows the figure's defined 15rem height.
With its width left at `auto`, the image retains its intrinsic
aspect ratio. A landscape photograph can therefore extend beyond
the figure horizontally, and the figure's circular clip-path
controls which portion is visible.

The later image translation and scaling adjust that visible portion
without changing the figure's size or moving its caption. We will
examine those transformations and their animation in Section 3.

> **Project note:** Moving the entire figure establishes its position
> relative to the testimonial text. Moving the image inside the figure
> establishes the framing of the photograph. These are separate tasks.

### 3. Animated Photograph Captions and CSS Filters

Lesson 43 adds a hover interaction to the Story component. The photograph
zooms out, darkens and blurs as the person's name fades in and moves
upward into the center of the circle.

The figure remains stationary during the interaction. Its photograph
and caption are separate elements, so we can animate them independently.

#### Positioning the Caption Inside the Figure

The caption introduced in Lesson 43 is a sibling of the photograph:

```html
<figure class="story__shape">
    <img src="img/nat-8.jpg" alt="Person on a tour" class="story__img">
    <figcaption class="story__caption">Mary Smith</figcaption>
</figure>
```

The figure establishes the positioning reference for the caption:

```scss
&__shape {
    // Other shape and transform declarations omitted.
    position: relative;
}
```

The figure is already transformed, which also establishes a containing
block for absolutely positioned descendants. Adding `position: relative`
makes the positioning relationship explicit.

The caption is positioned independently of the image:

```scss
&__caption {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, 20%);
    color: $color-white;
    text-transform: uppercase;
    font-size: 1.7rem;
    text-align: center;
    opacity: 0;
    transition: all .5s;
}
```

We have already used absolute positioning and percentage translation
in the hero header and tour card CTA. Here, we use the same centering
technique as the destination of an animation rather than its starting
position.

`top` and `left` refer to the figure's containing block, while the
percentage translations refer to the caption's own transform reference
box (its border box in this example).

The negative horizontal translation centers the caption from the start.
The positive vertical translation places its top edge below the figure's
center. The caption is initially invisible because its opacity is zero.

#### Moving and Revealing the Caption

The hover rule changes two properties:

```scss
&:hover &__caption {
    opacity: 1;
    transform: translate(-50%, -50%);
}
```

![Caption positioning and upward movement](notes-assets/story-caption-movement.svg)

The caption's horizontal position does not change. The vertical
translation changes from positive 20% to negative 50%, moving the
caption upward by 70% of its own height.

| Property | Rest | Hovered |
| :--- | :--- | :--- |
| `top` | `50%` | `50%` |
| `left` | `50%` | `50%` |
| Horizontal translation | `-50%` | `-50%` |
| Vertical translation | `20%` | `-50%` |
| `opacity` | `0` | `1` |

There is no change to the caption's original positioning coordinates.
The translation changes where it is painted relative to those coordinates.
The opacity transition makes the movement visible as the caption enters
its final position.

The shaded caption boxes are diagram guides, not actual caption
backgrounds. The initial caption is shown as a ghost for reference.

The intermediate state in the diagram represents halfway through the
interpolated property values, not necessarily halfway through the
transition's duration. Our transition uses the default `ease` timing.

> **Mental model:** Keep the horizontal alignment fixed, move the caption
> vertically, and reveal it at the same time.

#### Framing the Photograph and Composing Transforms

The photograph has its own transform, separate from the transform on
its parent figure that we examined in Section 2.

```scss
&__img {
    height: 100%;
    transform: translateX(-4rem) scale(1.4);
    transition: all .5s;
}
```

With an automatic width, the image retains its intrinsic proportions.
Because the photographs are wider than they are tall, the image can
extend beyond the square figure. The circular clipping boundary hides
that excess.

The horizontal translation adjusts the framing within the circle.
The initial scale enlarges the image to 140% of its untransformed size,
without changing the figure's dimensions or text-wrapping boundary.

During hover, we reduce the scale while keeping the same translation:

```scss
&:hover &__img {
    transform: translateX(-4rem) scale(1);
    filter: blur(3px) brightness(80%);
}
```

![Photograph transform composition and filter effects](notes-assets/story-image-transform-filters.svg)

A particularly important detail is that `transform` is one CSS property.
Its value is a list of transformation functions, not a collection of
independently cascading declarations.

If we wrote only the following in the hover rule:

```scss
transform: scale(1);
```

then the hover declaration would replace the entire original transform
value. The horizontal translation would be lost and the image would
shift within the circle as well as changing scale.

Repeating `translateX(-4rem)` preserves the framing adjustment while
allowing the scale to animate. Returning to `scale(1)` removes the
magnification; it does not remove the remaining translation.

Transform order matters as well. Viewed in fixed parent coordinates,
`translateX(-4rem) scale(1.4)` scales around the default centered
transform origin and then translates the result. Reversing the function
order would also scale the translation distance. We keep the same
function order in both animation states.

The diagram uses a simplified landscape and illustrative image
proportions to isolate these effects. It is not a capture of the actual
testimonial photograph.

> **Mental model:** When changing one function in a `transform` list,
> preserve the other functions that should remain in effect.

#### CSS Filters — Softening the Photograph

This is our first use of CSS image-processing filters. The effects are
similar to familiar Photoshop adjustments, but here they are applied
at render time without modifying the original image file.

```scss
filter: blur(3px) brightness(80%);
```

| Function | Effect |
| :--- | :--- |
| `blur(3px)` | Softens image detail with a Gaussian blur. |
| `brightness(80%)` | Multiplies the image's color intensities by 0.8, making it darker. |

The blur value controls the strength of the Gaussian blur (technically
its standard deviation). We do not need to calculate the filter's
underlying mathematics to use it.

Brightness is not opacity. Reducing brightness darkens the pixels,
whereas reducing opacity would allow the background behind the image
to show through. The two filter functions are applied in their listed
order: blur first, then brightness.

The filter is applied to `.story__img`, not to the figure or the entire
story. The caption is a sibling of the image, so it remains sharp and
white as the photograph softens beneath it. The figure's clip-path
continues to constrain the visible result to the circle.

No filter is specified on the resting image, so its initial filter
value is `none`. For this transition, the browser can interpolate from
that state using the equivalent neutral filter values:

| Filter | Rest (neutral) | Hovered |
| :--- | :--- | :--- |
| Blur | `blur(0)` | `blur(3px)` |
| Brightness | `brightness(100%)` | `brightness(80%)` |

We do not need to explicitly add the neutral filter list to the base
rule. It explains how the browser transitions between the two states.

#### Coordinating the Hover Interaction

As with our Tour cards, the parent component detects the hover state
while its descendants animate. The Sass selectors:

```scss
&:hover &__caption { ... }
&:hover &__img { ... }
```

compile into descendant selectors:

```css
.story:hover .story__caption { ... }
.story:hover .story__img { ... }
```

Hovering anywhere over the story can therefore trigger the interaction,
not just hovering over the photograph itself.

Both the image and caption have `transition: all .5s` in their base
rules. This animates the changed properties when entering and leaving
hover, rather than animating only the initial reveal. The default timing
function is shared, so the caption and image effects progress together.

The layout, circular float boundary and clipping shape remain unchanged
throughout the interaction. There is no JavaScript managing the states.

We will record the instructor's additional `backface-visibility` rendering
workaround in our development observations rather than treating it as a
requirement for this animation.

> **Mental model:** One hover state coordinates several independent
> visual changes without moving the surrounding layout.

### 4. HTML Background Video

The Stories section uses an HTML video as its moving background. Unlike
our earlier photographic backgrounds, the video is an actual element
in the document rather than a CSS `background-image`.

HTML handles playback and media selection; CSS handles the video's
position, dimensions and appearance.

#### Video Structure

The Background Video component is placed at the beginning of the
Stories section, alongside the heading and testimonial rows:

```html
<section class="section-stories">
    <div class="bg-video">
        <video class="bg-video__content" autoplay muted loop>
            <source src="img/video.mp4" type="video/mp4">
            <source src="img/video.webm" type="video/webm">
            Your browser is not supported!
        </video>
    </div>

    <!-- Section heading and testimonial rows follow. -->
</section>
```

The `.bg-video` wrapper provides an independently styled background
layer. The `.bg-video__content` class targets the video itself. This
separation lets us position and fade the background layer independently
of how the footage is sized inside it.

The wrapper does not have to precede the heading to work as a background.
That relationship is established through CSS positioning and stacking,
which we will examine in Section 5.

#### Playback Attributes

The video element supplies the playback functionality without requiring
JavaScript:

| Attribute | Purpose |
| :--- | :--- |
| `autoplay` | Requests playback as soon as the browser is ready. |
| `muted` | Starts the video with its audio muted. |
| `loop` | Restarts the video when it reaches the end. |
| `controls` | Displays native playback controls when present; omitted here. |

These are boolean HTML attributes. Their presence enables the feature;
removing the attribute disables it. For example, `autoplay="false"`
would still enable autoplay because the attribute is present.

Browsers commonly restrict automatic playback with sound. Muting the
video makes it more likely that autoplay will be permitted, but it
is still subject to browser policies and user settings.

Since our video is decorative rather than the main content, we omit
the visible playback controls in the course implementation. The
heading, testimonials and link remain usable independently of playback.

#### Alternative Video Sources

Instead of specifying a single `src` on the video element, we provide
two alternatives using the `<source>` element:

```html
<source src="img/video.mp4" type="video/mp4">
<source src="img/video.webm" type="video/webm">
```

- `src` identifies the media file, relative to the HTML document.
- `type` identifies its media type so the browser can skip formats
  it knows it cannot play.

MP4 and WebM are media container formats. The encoded video and audio
streams inside them also affect playback compatibility. A file extension
alone does not guarantee that a browser can decode a particular video.

The browser considers the alternatives in their listed order, trying
another source when necessary. It does not play both files at once or
necessarily download both complete videos.

Our MP4 source is listed first, with WebM available as an alternative.
This resembles providing alternative resources for an image, but here
the purpose is media playback compatibility rather than image layout.

#### Fallback Content

The text inside the video element, after the sources, is fallback
content for browsers that do not support the `<video>` element:

```html
Your browser is not supported!
```

This is not a general playback error message. A modern browser that
supports `<video>` may still fail to load or play either source, without
showing this fallback text.

Because the footage is decorative, the section's foreground content
should remain readable even when playback is unavailable.

For a later accessibility and responsive-design review, we can consider
inline playback on mobile (`playsinline`), a static background alternative,
and a way to pause or avoid continuous motion. These are review items,
not changes made during this lesson.

> **Mental model:** The video element provides the media and playback;
> the Background Video component provides its presentation as a
> background layer.

### 5. Background Video — Positioning, Layering, and Sizing

The Background Video component turns the Stories section into a moving
background without changing the layout of the testimonials. We already
have the necessary HTML from Section 4; the remaining work is to size,
position and layer it correctly.

#### Establishing the Containing Block

The section-level styling in `sass/pages/_home.scss` is now:

```scss
.section-stories {
    position: relative;
    padding: 15rem 0;
}
```

The original solid background color has been removed. The padding
continues to provide space above and below the section content.

As with the header and the Tour card faces, `position: relative`
establishes a positioning reference for an absolutely positioned child.
The section itself remains in normal document flow.

The new component in `sass/components/_bg-video.scss` begins with:

```scss
.bg-video {
    position: absolute;
    top: 0;
    left: 0;
    height: 100%;
    width: 100%;

    z-index: -1;
    opacity: .15;
}
```

The component is a direct child of `.section-stories`, alongside the
heading, testimonial rows and final link. It fills the section's
containing block (the padding box), including its vertical padding.

Because the video container is absolutely positioned, it does not
contribute to the section's normal-flow height. The heading, rows,
call to action and section padding determine that height instead.
If we add another testimonial, the video container can grow with the
section without needing a separate height adjustment.

#### Layering the Video Behind the Content

Positioning alone places the video over the same area as the content.
The `z-index: -1` declaration places its stacking context behind the
foreground content in our current page structure.

![Background video positioning and paint layers](notes-assets/story-video-layering.svg)

The diagram separates the overlapping layers to make their relationship
visible. In the actual page, they occupy the same section area.

The heading, story components and link are siblings of `.bg-video`,
not descendants of it. The video's opacity therefore does not dim them.

There is an important distinction between a containing block and a
stacking context:

- `position: relative` gives the section a positioning reference.
- A positioned element with a non-auto `z-index` creates a stacking
  context. Opacity below 1 also creates a stacking context.
- Our section's relative positioning alone does not establish a new
  stacking context. The video is stacked within the nearest ancestor
  stacking context, not necessarily within the section alone.

This is why a negative `z-index` is not a universal guarantee that an
element will remain visible behind its siblings. An opaque ancestor
background painted above it can hide it entirely.

Removing the section's solid grey background allows the negatively
stacked video to show through in our current implementation. If this
component is reused in a different stacking arrangement, we may need
to revisit that decision. For example, `isolation: isolate` on the
section could establish a local stacking context. We have not added
that declaration to the current implementation.

> **Mental model:** Positioning determines where the video goes;
> stacking determines which elements are painted in front of it.

#### Video Opacity and Translucent Testimonials

The video is deliberately subdued:

```scss
opacity: .15;
```

At 15% opacity, the video contributes only a small portion of the
visible background color. The surrounding page background remains
visible through it, giving us a softer backdrop for the text.

We also changed the story's original solid white background:

```scss
// Original.
background-color: $color-white;

// Updated.
background-color: rgba($color-white, .6);
```

This gives the white background 60% alpha, allowing some of the
already subdued video to show through the story panels.

| Declaration | What becomes translucent |
| :--- | :--- |
| `opacity: .15` on `.bg-video` | The entire video component. |
| `rgba($color-white, .6)` on `.story` | Only the story's white background. |

Setting `opacity: .6` on the story instead would also fade its text,
photograph, caption and shadow as a group. Using a translucent color
keeps those independently styled elements unaffected by the background
alpha.

This is another application of the alpha distinction we explored in
the Tours section. No blending mode is needed here.

#### Sizing the Video Element and Its Footage

The video element has its own sizing rule inside the component:

```scss
&__content {
    height: 100%;
    width: 100%;
    object-fit: cover;
}
```

There are three distinct boxes or areas to consider:

1. The Stories section determines the overall available area.
2. The `.bg-video` wrapper and `.bg-video__content` element fill it.
3. The footage has its own natural dimensions and aspect ratio.

Giving the video element a width and height does not necessarily make
the footage fill the resulting box. Browsers normally render video
with `object-fit: contain` by default. If the proportions differ,
unused space can remain above and below or beside the picture.

![Video element dimensions versus fitted video content](notes-assets/story-video-object-fit.svg)

During Lesson 44, our footage began below the heading, while the
instructor's footage began nearer the heading. The difference looked
like a positioning error. We checked the relative and absolute
positioning rules and the HTML hierarchy, which were already correct.

Adding `object-fit: cover` when the instructor introduced it solved
the visible problem. It was the fitting of the video content within
its box, not the position of the box itself, that needed changing.

The diagram uses a wide video inside a taller section to illustrate
the effect. Its dimensions and landscape are illustrative, and the
footage is made more visible for clarity. It is not a browser capture.

#### Comparing the Two Cover Properties

We already encountered the same proportional sizing principle when
styling the Tour card photographs (Lessons 39–41, Section 2).

| Property | Applied to | What it fits |
| :--- | :--- | :--- |
| `background-size: cover` | An element with a CSS background image | The background image within its positioning area. |
| `object-fit: cover` | A replaced element, such as an image or video | The media content within the element's content box. |

Both preserve the media's aspect ratio while filling the available
area. Anything extending beyond the fitted area is cropped rather
than stretched. See our earlier background sizing diagram for the
underlying scaling principle.

The video is a replaced element: its visible content comes from an
external media resource. `object-fit` controls the fit of that content,
not the layout dimensions of the element itself. It does not work
as a general sizing rule for ordinary containers such as a `div`.

The related `object-position` property controls which portion of the
footage stays visible when cropping occurs. Its default is centered
(`50% 50%`), unlike the default top-left `background-position` we
encountered on the Tour cards. We leave it unchanged here.

> **Mental model:** Width and height establish the frame;
> `object-fit` determines how the footage fills that frame.

#### Overflow and Browser Testing

The instructor also added `overflow: hidden` to the background video
wrapper. We did not observe the overflow problem in our browser, so
we retained the working implementation without that declaration.

`object-fit: cover` already clips the fitted media content to the
video element's content box. Wrapper overflow clipping is a separate
operation and could still be useful if the element's own box or other
children extend outside the wrapper in a different layout.

We have not established whether the instructor's issue was a browser
bug or a difference in the layout. We can revisit the safeguard
when testing other viewport sizes and browsers.

### 6. Architectural Decisions and Debugging Breadcrumbs

The Stories section adds two reusable components while continuing to
use the layout, typography, buttons and utilities established in
previous lessons.

#### Reusing the Existing Architecture

The new styles are divided between three Sass partials:

| Partial | Responsibility |
| :--- | :--- |
| `pages/_home.scss` | Section spacing and the positioning reference for the background video. |
| `components/_story.scss` | Testimonial layout, photograph positioning and hover interactions. |
| `components/_bg-video.scss` | Background video positioning, layering and content fitting. |

Both components are imported through `main.scss`. Adding a second
story requires only another instance of the existing HTML structure;
no additional component styles are needed.

The section's heading, grid rows and final call to action reuse our
existing styles. The CTA is placed outside the testimonial rows:

```html
<div class="u-center-text u-margin-top-huge">
    <a href="#" class="btn-text">Read all stories &rarr;</a>
</div>
```

The wrapper handles alignment and spacing, while `btn-text` supplies
the appearance and hover behavior already used in the About section.

#### Debugging Breadcrumb — Independent Button Components

When we first added the CTA, its text appeared uppercase and its
bottom border had rounded ends. The link had accidentally retained
the `btn` class alongside `btn-text` when copied from an earlier CTA.

Both classes were matching the same element. The regular button's
uppercase text and rounded corners were being combined with the text
button's styling.

Removing `btn` restored the expected appearance without changing
`_button.scss`.

This reinforces the distinction discussed in our Tours documentation:

- `btn btn--green` combines a base component with a modifier.
- `btn-text` is an independent component, not a modifier of `btn`.

> **Debugging breadcrumb:** When a reusable component looks wrong,
> check which classes are applied before rewriting its styles.

#### Browser Rendering and Compatibility Decisions

During Lesson 43, the instructor added `backface-visibility: hidden`
to the photograph and caption to address animation rendering glitches.
We did not reproduce those glitches and retained our implementation
without the additional declarations.

This differs from our use of `backface-visibility` in the Tours
section, where hiding the reverse surfaces of rotating card faces
is part of the intended interaction.

During Lesson 44, the instructor also added `overflow: hidden` to the
background video container. As discussed in Section 5, our video
remained within the intended area after applying `object-fit: cover`,
so we did not add the extra clipping rule at this stage.

These are observations from our current browser, not confirmation
that the original rendering problems have been resolved everywhere.
We can revisit both decisions during responsive design and browser
compatibility testing.

> **Project note:** Understand the purpose of a workaround and test
> the behavior before deciding whether the declaration is necessary.