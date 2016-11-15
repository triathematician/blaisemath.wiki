# Using BlaiseSVG

*BlaiseSVG* is a library built on [[BlaiseGraphics]] for converting Java graphics objects to/from SVG.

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