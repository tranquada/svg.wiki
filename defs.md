Container element for referenced elements. Elements included here are not displayed, but can be called by reference from later objects.

[W3C SVG reference](https://www.w3.org/TR/SVG/struct.html#DefsElement)

## Attributes

* [[conditional processing attributes]]
* [[core attributes]]
* [[graphical event attributes]]
* [[presentation attributes]]
* `class`
* `style`
* `externalResourcesRequired`
* `transform`

## Example
     <defs>
         <linearGradient id="Gradient01">
           <stop offset="20%" stop-color="#39F" />
           <stop offset="90%" stop-color="#F3F" />
         </linearGradient>
     </defs>
     <rect x="1cm" y="1cm" width="6cm" height="1cm" 
         fill="url(#Gradient01)"  />