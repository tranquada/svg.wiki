* Establishes a viewport? _Yes_

## Attributes
* **Normal**
    * `version` = SVG language version (should always include as "1.1")
        * default = "1.0"
        * animatable = no
    * `x` = x-axis coordinate of one corner of where an embedded SVG is placed. _No meaning or effect on outermost SVG element._
        * default = "0"
        * animatable = yes
    * `y` = y-axis coordinate of one corner of where an embedded SVG is placed. _No meaning or effect on outermost SVG element._
        * default = "0"
        * animatable = yes
    * `width` = _Outermost:_ width of SVG document fragment. _Embedded:_ width of rectangular subregion of SVG element.
        * default = "100%"
        * animatable = yes
    * `height` = _Outermost:_ height of SVG document fragment. _Embedded:_ height of rectangular subregion of SVG element.
        * default = "100%"
        * animatable = yes

* **Advanced**
    * `baseProfile` = minimum SVG language profile required to render graphic
        * default = "none"
        * animatable = no
    * `preserveAspectRatio` = "\[defer] \<align> \[\<meetOrSlice>]" 
    * `contentScriptType` = "content-type"
    * `contentStyleType` = "content-type"
    * `zoomAndPan` = "disable | magnify"


