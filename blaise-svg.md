# Using blaise-svg (version 1.x)

*blaise-svg* is a library built on [[blaise-graphics]] for converting Java graphics objects to/from SVG.

- **blaise-svg** [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-svg/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-svg) [changes](https://github.com/triathematician/blaisemath/wiki/blaise-svg-change-log)

## Hello World Example
Here is a sample SVG:
```svg
<svg height="210" width="400">
  <path d="M150 0 L75 200 L225 200 Z" />
</svg>
```

The library includes utilities for loading in XML files, and for rendering them on Swing components. The `SvgGraphicComponent` can be used to render a single SVG on a Swing component:
```java
try {
  String svg = "<svg height=\"210\" width=\"400\"><path style=\"fill:#ff0000\" d=\"M150 0 L75 200 L225 200 Z\"/></svg>";
  SvgRoot root = SvgIo.read(svg);
  SvgGraphicComponent comp = SvgGraphicComponent.create(root);
  panel.add(comp);
} catch (IOException ex) {
  // handle
}
```
Note that the SVG load command throws an exception if the SVG is invalid, so this code will need to be contained in a try-catch block. The result is as shown below (with the SVG bounding box shown in red for clarity).

![Hello World SVG Image](HelloWorldSvg.png)

`SvgGraphicComponent` also has a factory method that makes this even easier:
```java
String svg = "<svg height=\"210\" width=\"400\"><path style=\"fill:#ff0000\" d=\"M150 0 L75 200 L225 200 Z\"/></svg>";
SvgGraphicComponent comp = SvgGraphicComponent.create(svg);
```

## View Boxes and Graphic Bounds
SVG graphics can also be added to the more general `JGraphicComponent`. blaise-svg allows you to transform and scale an SVG to a target location on the canvas, respecting and extending the SVG *view box* and *width*/*height* parameters. When creating the graphic from the SVG string, if the view box and width/height has been set, the graphic will scale the view box (in the SVG file coordinates) to the rectangle `(0, 0, width, height)` on the blaise canvas. After the fact, you can also explicitly set the bounding box where the graphic will be shown:
```java
String svg = "<svg viewBox=\"75 0 150 200\" height=\"210\" width=\"400\"><path style=\"fill:#ff0000\" d=\"M150 0 L75 200 L225 200 Z\"/></svg>";
SVGGraphic gfc = SVGGraphic.create(svg);
gfc.setGraphicBounds(new Rectangle(50, 50, 100, 100));
JGraphicComponent gc = new JGraphicComponent();
gc.addGraphic(gfc);
```

![SVG Bounds Image](SvgBounds.png)

## Converting Graphics to SVG
Here is an example converting the graphics in a `JGraphicRoot` to an SVG file:
```java
        try {
            JGraphicRoot rootGraphic = component.getGraphicRoot();
            SVGGroup group = (SVGGroup) SVGElementGraphicConverter.getInstance().reverse().convert(rootGraphic);
            SVGRoot root = new SVGRoot();
            for (SVGElement el : group.getElements()) {
                root.addElement(el);
            }
            SVGRoot.save(root, System.out);
        } catch (IOException ex) {
            Logger.getLogger(getClass().getName()).log(Level.SEVERE, "Save failed", ex);
        }
```