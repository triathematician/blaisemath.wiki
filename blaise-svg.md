# Using blaise-svg (version 1.x)

*blaise-svg* is a library built on [[blaise-graphics]] for converting Java graphics objects to/from SVG.

- **blaise-svg** [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-svg/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-svg) [changes](https://github.com/triathematician/blaisemath/wiki/blaise-svg-change-log)

## Rendering SVG on Swing Components
The library (`com.googlecode.blaisemath.svg.swing`) includes utilities for loading in XML files and for rendering them on Swing components in three ways:
- Render SVG on an icon (`SvgIcon`).
- Render SVG on a dedicated Swing component (`SvgGraphicComponent`).
- Render SVG as a graphic within a Blaise graphics component (`SvgRootGraphic`).
Examples of each are below, for the following example SVG:
```svg
<svg height="210" width="400">
  <path style="fill:#ff0000" d="M150 0 L75 200 L225 200 Z" />
</svg>
```

### Rendering SVG as Icons
Probably the simplest approach is to draw SVG as an icon, which can be added to a label or used in other ways:
```java
try {
  String svg = "<svg height=\"210\" width=\"400\"><path style=\"fill:#ff0000\" d=\"M150 0 L75 200 L225 200 Z\"/></svg>";
  SvgIcon icon = SvgIcon.create(svg);
  JLabel label = new JLabel(icon);
} catch (IOException x) {
  // handle
}
```

### SvgGraphicComponent
`SvgGraphicComponent` is a dedicated Swing component that renders a single SVG:
```java
try {
  String svg = "<svg height=\"210\" width=\"400\"><path style=\"fill:#ff0000\" d=\"M150 0 L75 200 L225 200 Z\"/></svg>";
  SvgGraphicComponent comp = SvgGraphicComponent.create(svg);
  JPanel panel = new JPanel();
  panel.add(comp);
} catch (IOException x) {
  // handle
}
```
If the SVG is valid, this will create a new component with the SVG graphic centered in the upper-left, as shown here (with the bounding box of the graphic shown for clarity):

![Hello World SVG Image](HelloWorldSvg.png)

The main difference between this approach and the above is that `SvgGraphicComponent` has some support for interactivity, e.g. highlighting content on mouse-over, mouse-click support, etc. whereas `SvgIcon` has no interactivity.

### SvgRootGraphic
SVG graphics can also be added to the more general `JGraphicComponent` using `SvgRootGraphic`. blaise-svg allows you to position an SVG at an arbitrary location on the canvas:
```java
String svg = "<svg viewBox=\"75 0 150 200\" height=\"210\" width=\"400\"><path style=\"fill:#ff0000\" d=\"M150 0 L75 200 L225 200 Z\"/></svg>";
SvgRootGraphic gfc = SvgRootGraphic.create(svg);
gfc.setGraphicBounds(new Rectangle(50, 50, 100, 100));
JGraphicComponent gc = new JGraphicComponent();
gc.addGraphic(gfc);
```
![SVG Bounds Image](SvgBounds.png)

### Understanding SVG Coordinate Systems with Blaise
SVG graphics are assumed to be rendered on a canvas within a *viewport* defined by its "width" and "height" parameters; anything outside this is clipped, so the region of visible content has bounds `[0, 0, width, height]`. If the *viewbox* parameter is also supplied, it defines an explicit coordinate system for the SVG content. This content will then be scaled to the viewport by *cropping* the content within the viewbox and *scaling* the content so the viewbox fits within the viewport. If the viewbox is omitted, it is assumed to be the same as the viewport, i.e. `[0, 0, width, height]`. There are a few caveats here:
- By default, the mapping will fit the entire viewbox inside the viewport if their aspect ratios differ.
- If the `preserveAspectRatio` attribute is set to "none", it will stretch the viewbox to the entire viewport.
- Additional parameters can be used to change the mapping, e.g. to align viewbox on the top/left/right/bottom of the viewport, or to stretch the viewbox so it is just big enough to cover all of the viewport.
- See https://www.sarasoueidan.com/blog/svg-coordinate-systems/ for a good thorough discussion of these parameters.

When rendering SVG content on Swing using the above methods, the viewport is determined slightly differently:
- When rendering content as an icon (`SvgIcon`), the viewport is defined by the icon's width and height; these are set when updating SVG content, but may be overridden.
- When rendering SVG content on a panel (`SvgGraphicComponent`), the viewport is defined by the component's dimensions and location. The component's preferred size is updated when SVG content is updated; in other cases, the SVG content will stretch to fit the component.
- When rendering SVG content as a graphic element (`SvgRootGraphic`), the viewport defaults to the SVG's viewport, but may be overridden to position the content elsewhere.

### Notes on Rendering Pipeline
To render SVG content on the canvas, three steps are taken:
- Read SVG text content into Java objects (`xml` package)
- Convert Java objects to graphics primitives and style objects (`reader` package)
- Add primitive content to graphics canvas (`reader` and `swing` packages)

### Error Conditions
Any factory method or method that accepts and processes SVG text will throw an `IOException` if the SVG is invalid or not supported by the library.

## Converting Graphics to SVG
Here is an example converting the graphics in a `JGraphicRoot` to an SVG string:
```java
try {
  JGraphicComponent component = ...
  SvgRoot root = SvgRenderer.componentToSvg(component);
  String svg = SvgIo.writeToString(root);
} catch (IOException ex) {
  // handle
}
```