This wiki contains basic reference info for SVG objects.

[W3C SVG 1.1 specification](https://www.w3.org/TR/SVG/Overview.html)

## SVG Elements
* [[\<svg>|svg]]
* **Structure**
    * [[\<title>|title]]
    * [[\<desc>|desc]]
    * [[\<g>|g]]
    * [[\<defs>|defs]]
    * [[\<symbol>|symbol]]
    * [[\<use>|use]]
    * [[\<image>|image]]
* **Painting Elements**
    * [[\<paint>|paint]]
    * [[\<path>|path]]
    * [[\<text>|text]]
    * [[\<marker>|marker]]
    * **Shapes**
        * [[\<polyline>|polyline]]
        * [[\<polygon>|polygon]]
        * [[\<line>|line]]
    * **Paint Servers**
        * [[\<linearGradient>|linear gradient]]
        * [[\<radialGradient>|radial gradient]]
        * [[\<stop>|stop]] = gradient sub-element used to define colors within the gradient
        * [[\<pattern>|pattern]]
* **[Styling Properties](https://www.w3.org/TR/SVG/propidx.html)**
* **[Fill Properties](https://www.w3.org/TR/SVG/painting.html#FillProperties)**
    * `fill`
    * `fill-rule`
    * `fill-opacity`
* **[Stroke Properties](https://www.w3.org/TR/SVG/painting.html#StrokeProperties)**
    * `stroke`
    * `stroke-width`
    * `stroke-linecap`
    * `stroke-linejoin`
    * `stroke-miterlimit`
    * `stroke-dasharray`
    * `stroke-dashoffset`
    * `stroke-opacity`
* **Render Properties**
    * `color-rendering`
    * `shape-rendering`
    * `text-rendering`
    * `image-rendering`
* **Controlling Visibility**
    * `visibility` = For graphical elements (i.e. elementwise)
    * `display` = For container elements (i.e. groupwise)

## Python SVG libraries
* [CairoSVG](http://cairosvg.org/documentation/)