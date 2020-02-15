# Using blaise-svg (version 1.x)

*blaise-svg* is a library built on [[blaise-graphics]] for converting Java graphics objects to/from SVG.

- **blaise-svg** [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-svg/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-svg) [changes](https://github.com/triathematician/blaisemath/wiki/blaise-svg-change-log)

## Rendering SVG on Swing Components
The library includes utilities for loading in XML files and for rendering them on Swing components in three ways:
- Render SVG on an icon (`SvgIcon`).
- Render SVG on a dedicated Swing component (`SvgGraphicComponent`).
- Render SVG as a graphic within a Blaise graphics component (`SvgGraphicElement`).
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

### SvgGraphicElement
`SvgGraphicElement` allows content to be rendered on a graphics canvas along with other elements.

### Error Conditions
Any factory method or method that accepts and processes SVG text will throw an `IOException` if the SVG is invalid or not supported by the library.

### View Boxes and Graphic Bounds
SVG graphics can also be added to the more general `JGraphicComponent`. blaise-svg allows you to transform and scale an SVG to a target location on the canvas, respecting and extending the SVG *view box* and *width*/*height* parameters. When creating the graphic from the SVG string, if the view box and width/height has been set, the graphic will scale the view box (in the SVG file coordinates) to the rectangle `(0, 0, width, height)` on the blaise canvas. After the fact, you can also explicitly set the bounding box where the graphic will be shown:
```java
String svg = "<svg viewBox=\"75 0 150 200\" height=\"210\" width=\"400\"><path style=\"fill:#ff0000\" d=\"M150 0 L75 200 L225 200 Z\"/></svg>";
SvgElementGraphic gfc = SvgElementGraphic.create(svg);
gfc.setGraphicBounds(new Rectangle(50, 50, 100, 100));
JGraphicComponent gc = new JGraphicComponent();
gc.addGraphic(gfc);
```

![SVG Bounds Image](SvgBounds.png)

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