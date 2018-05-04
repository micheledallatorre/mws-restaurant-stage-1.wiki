# Notes on Lesson 2
[Video](https://classroom.udacity.com/nanodegrees/nd024/parts/0bf842e9-7269-42de-b68b-812ca7823517/modules/e08f25bf-f172-4fb8-9812-b09ca908ae37/lessons/3494350031/concepts/35764085970923)

## Definitions
* Viewport: area of the screen on which the browser can render content to.
* DIP: Device Independent Pixels or actual distance.

## Important remarks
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
 


* Use relative units as often as possible when specifying widths for elements to prevent them from accidentally overflowing the viewport. CSS indeed does allow content to overflow its container!
  * RECOMMANDATION: use a catch all in your main CSS width property for the following:
```css
img, video, embed, object { 
  max-width: 100%;
}
```
* Tap target sizes: using our finger, we are not as accurate as with a mouse.
  * So use `min-width: 48px` and `min-height: 48px` on any action elements.
  * Make sure there's at least 40 pixels of room between any of your tap targets.
* Start small: start the design on the smallest device and go up in size: smartphone > tablet > desktop.
  * Keep all the containers width to use relative units!