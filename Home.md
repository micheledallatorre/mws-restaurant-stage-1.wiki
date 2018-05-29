# Sublime
* CTRL + SHIFT + P command palette
* CTRL + SHIFT + C open color palette

# Lesson 2: Starting Small
[Video](https://classroom.udacity.com/nanodegrees/nd024/parts/0bf842e9-7269-42de-b68b-812ca7823517/modules/e08f25bf-f172-4fb8-9812-b09ca908ae37/lessons/3494350031/concepts/35764085970923)

## Definitions
* Viewport: area of the screen on which the browser can render content to.
* DIP: Device Independent Pixels or actual distance.

### 8. Setting the Viewport
* Css pixels <> Device pixels !!
  * 1 DIP pixel = 1 device pixel / pixel ratio
  * example: Device tech specs : 800x600 @ ratio 2 => viewport = 400x300
  * We need to set the viewport in the <head> element of the html page.
```html
<meta name="viewport" content="width=device-width,initial-scale=1">
```
`width=device-width` instructs the page to match the screen's width in DIP. 
This allows the page to reflow content to match the screen sizes, wheter rendered on a small, mobile device, or on a laptop.

`initial-scale=1` instructs the browser to establish a 1:1 relationship between DIPs and CSS pixels.
 

### 10. Max-width on elements
* Use relative units as often as possible when specifying widths for elements to prevent them from accidentally overflowing the viewport. CSS indeed does allow content to overflow its container!
  * RECOMMANDATION: use a catch all in your main CSS width property for the following:
```css
img, video, embed, object { 
  max-width: 100%;
}
```
  * Use percents, not px! (e.g. use `width: 100%` instead of `width: 800px`)

### 12. Tap Target Sizes
* Tap target sizes: using our finger, we are not as accurate as with a mouse.
  * So use `min-width: 48px` and `min-height: 48px` on any action elements.
  * Make sure there's at least 40 pixels of room between any of your tap targets.
  * E.g. add `padding: 1.5em` to css a tags, meaning that padding is equivalent to 1.5 times the font size of the a tag.

### 13. Start Small
* Start small: start the design on the smallest device and go up in size: smartphone > tablet > desktop.
  * Keep all the containers width to use relative units!

# Lesson 3: Building up

## 4. Adding a basic media query 2

To build responsive layouts, we have more options.

1. Linked CSS (resulting in more HTTP requests):
```css
<link rel="stylesheet" media="screen and (min-width: 500px)" href="styles-over-500px">
```

2. Tag `@media` (CSS files become bigger)
```css
@media screen and (min-width: 500px) {
  //styles here
}
```

Avoid 
```css
@import url("no.css") only screen and (min width:500px)
```
because it's expensive in terms of performances.


We use `max-width` and `min-width` almost all the time. 
Refrain from using `min-device-width` and `max-device-width` as they refer to device screen size.

## Breakpoints
How to pick a breakpoint? How many breakpoints?
Choose the breakpoints by looking the content. It should define the breakpoints.

Load your content on a small device FIRST and progressively increase the window size to find the breakpoints needed on the various screen sizes.
Usually, there are 2 breakpoints:
 * small to medium screens
 * medium to large screens

The content tells us where a new breakpoint is needed.

## Flexbox

[Flexbox tutorial](https://flexboxfroggy.com/)

```css
// Set up Flexbox on the container element
display: flex; //the element is a flex container
flex-wrap: wrap; //tell the browser to wrap the flex items that don't fit into the viewport. 

//on flex items
order: 1; //specify the order of the item among several items.
width: 100%; // set the width of each flex item
```

# Lesson 4: Common Responsive Patterns

## 2. Pattern: Column Drop
Features:
 * probably the easiest
 * at its narrowest viewport, each element simply stacks vertically (column)
 * as the viewport gets wider, the elements keep expanding until the next breakpoint is hit
 * once the viewport hits a maximum width, the columns hit a size, and instead of getting wider, margins are added to the left and right

## 3. Pattern: Mostly Fluid
Features:
 * similar to column drop but it tends to be a bit more grid like
 * as for column drop pattern, at its narrowest viewport, the layout is stacked
 * however, as the layout gets wider, the grid pattern starts to appear 
```css
@media screen and (min-width: 700px) {
 .cointainer {
   width: 700px;
   margin-left: auto;
   margin-right: auto;   
 }
}
```

## 7. Pattern: Layout Shifter
Features:
 * probably the most responsive pattern with multiple breakpoints across several different screen widths
 * makes use of `order` attribute: set order to `-1` so the div will appear first

## 9. Pattern: Off Canvas
Features:
 * only show content if the screen is large enough, otherwise place it off screen
 * very useful for less frequently used content, e.g. navigation or app menus 
```css
// make sure the elements take up the full viewport width
html, body, main {
 height: 100%;
 width: 100%;
}
// set the styles for the off-canvas nav element
nav {
 width: 300px; // careful to keep it reasonably sized so that it doesn't overflow the viewport
 height: 100%;
 position: absolute;
 transform: translate(-300px, 0); // move it off the screen
 transition: transform 0.3s ease;
}
// resets the transform when the nav appears
nav.open {
 transform: translate (0, 0);
}

// add a breakpoint at 600px that shows the nav by default
...
```

# Lesson 5: Optimizations
## 4. Responsive Tables
### Hidden Columns
Hide some columns on small viewports (using media queries to show/hide columns), by setting `display: none;` to some columns elements.

# Lesson 9: Full Responsiveness
## 2. Srcset
* Use the W unit to tell the browser the width of each image (otherwise it cannot know it before downloading them all!): enable the browser to choose the right image to retrieve depening on the screen pixel density and the viewport size
```css
<img src="small.jpg" srcset="small.jpg 500w, medium.jpg 1000w, large.jpg 1500w" alt="logo">
```

### Syntax
There are two flavors of srcset, one using x to differentiate between device pixel ratios (DPR), and the other using w to describe the image's width.

### Reacting to Device Pixel Ratio
```css
<img src="image_2x.jpg" srcset="image_2x.jpg 2x, image_1x.jpg 1x" alt="a cool image">
```
Set srcset equal to a comma separated string of filename multiplier pairs, where each multiplier must be an integer followed by an x.

For example, 1x represents 1x displays and 2x represents displays with twice the pixel density, like Apple's Retina displays.

The browser will download the image that best corresponds to its DPR .

Also, note that there's a src attribute as a fallback.

### Reacting to Image Width
```css
<img src="image_200.jpg" srcset="image_200.jpg 200w, image_100.jpg 100w" alt="a cool image">
```
Set srcset equal to a comma separated string of filename widthDescriptor pairs, where each widthDescriptor is measured in pixels and must be an integer followed by a w. Here, the widthDescriptor gives the natural width of each image file, which enables the browser to choose the most appropriate image to request, depending on viewport size and DPR. (Without the widthDescriptor, the browser cannot know the width of an image without downloading it!)

Also, note that there's a src attribute as a fallback.

## 3. Sizes Attribute
The sizes attribute:
* tells the browser at HTML parse time, what the image display width will be
* doesn't actually affect the display size of the image
```css
<img src="small.jpg" srcset="small.jpg 500w, medium.jpg 1000w, large.jpg 1500w" sizes="(max-width: 250px) 100vw, 50vw" alt="logo">
```

## 6. The Picture Element
The picture element can contain 2 (or more) source elements to provide optional file sources (e.g. webp otherwise fallback to jpg).

* Not all browsers support the picture element yet, so we need to use the picture fill polyfill (small JavaScript file that enables you to use source set and other new responsive image elements on browsers that don't yet support them).

# Lesson 11: Focus

## 6. Using Tabindex
tabindex attribute can be applied to any HTML element:
* `tabindex=-"1"` means that the element will not be in the tab order (but can be programmatically focused with `focus()` method in JavaScript)
  * useful for off screen content which appears on screen in response to a user event
* `tabindex="0"` will add the element to the natural tab order, plus, that element will also be focused by calling its focus method
* `tabindex="1"` (or any number >0) will jump the element to the front of the tab order, regardless of where it is in the DOM. 
  * Discouraged, considered a bit of an anti-pattern!
  * confusing for screen reader users who navigate the DOM in a linear fashion

## 11. Skip Links


# Lesson 12: Semantics Basics
### 14. Quiz: Labeling Input Elements
Two ways:
1. wrap the input element in a label element
2. use the `label for` adding the id of the input element to be associated

### 16. Quiz: Labeling images with ALT Text
* All images should have an ALT attribute
* Important images should have descriptive ALT text that just describes what the image is
* Decorative images should have blank ALT text so that the screen reader will skip the element completely


# Lesson 13: Navigating Content
### 8. Link Text
3 Link Anti-patterns [...]
* do not use span tag with some link styling
* do not use an anchor tag without an href attribute

# Lesson 14: ARIA
### 7. More Ways to Label
1. aria-label allows us to specify a string directly to be used as the accessible label
  * overrides any other native labeling mechanism such as a label element
2. aria-labelledby allows us to specify an element ID to refer to another element in the DOM as this element's label.
  * may be used on any element, not just labellable elements
  * the thing which is labeled refers to the thing which labels it
  * overrides any other label specified elsewhere
 
Useful reminders:
on Google maps set `role="application" aria-hidden="true"` so that it is marked as a web application and hidden by screen readers

# Lesson 17: Introducing the Service Worker
