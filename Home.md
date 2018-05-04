# Notes on Lesson 2

## Definitions
* Viewport: area of the screen on which the browser can render content to.
* DIP: Device independent pixel or actual distance.

## Important remarks
* Css pixels <> Device pixels !!
  * 1 DIP pixel = 1 device pixel / pixel ratio
  * example: Device tech specs : 800x600 @ ratio 2 => viewport = 400x300

* Use relative units as often as possible.
  * RECOMMANDATION: use a catch all width property for the following:
```css
img, video, embed, object { 
  max-width: 100%;
}
```
* using our finger, we are not as accurate as with a mouse.
  * So use min-width: 48px and min-height: 48px on any action elements.
* Start the design on the smallest device and go up in size: smartphone > tablet > desktop.
  * Keep all the containers width to use relative units!