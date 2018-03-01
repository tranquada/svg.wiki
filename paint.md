SVG uses a "painting" concept to apply color to the canvas and produce the shapes and lines specified by paths. The `fill` and `stroke` properties of SVG objects take on a value of the `<paint>` type, which can specify a color, gradient, or other referential value.

[W3C SVG Reference](https://www.w3.org/TR/SVG/painting.html#SpecifyingPaint)

## Values
* `none` = No paint applied
* `currentColor` = Paints using the current animated value of the color specified by the `color` property.
* `<color>` = Explicit sRGB color value to be used to paint the current object. Supports all syntax alternatives for color specified in CSS2, along with an expanded list of [recognized color keywords](https://www.w3.org/TR/SVG/types.html#ColorKeywords).
* `<funciri>` = Identifies a paint server such as a gradient or pattern to paint the current object.