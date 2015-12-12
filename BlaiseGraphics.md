# Using BlaiseGraphics

*BlaiseGraphics* is a [scene graph](http://en.wikipedia.org/wiki/Scene_graph) and style library for creating interactive graphics in Java. It is intended to be as simple to use as possible.

This example assumes familiarity with setting up basic Swing UI's, as described in <https://docs.oracle.com/javase/tutorial/uiswing/components/frame.html>.

## Hello World Example

*BlaiseGraphics* includes a custom swing UI component ``JGraphicComponent`` that graphics are added to. Basic graphics can be created using the basic factory methods in the utility class ``JGraphics``. Here is how to create a canvas containing a simple graphic:

        // set up JFrame or another window to host the canvas

        JGraphicComponent canvas = new JGraphicComponent();
        canvas.addGraphic(JGraphics.point(new Point(50, 50)));

        // add canvas to the window and make the window visible

The utility method ``JGraphics.point`` creates a ``Graphic`` object that includes a point and an associated style. If you want to change the appearance of the point, initialize the point with an associated style:

        canvas.addGraphic(JGraphics.point(new Point(100, 50), 
            Styles.fillStroke(Color.yellow, Color.red)));

The utility method ``Styles.fillStroke`` creates an ``AttributeSet`` object, which encapsulates a set of style properties in a key-value map. *BlaiseGraphics* uses a standard set of style names that are closely aligned with the [SVG standard](http://www.w3.org/TR/SVG/). The ``fillStroke`` method creates a style object with attributes for ``fill`` and ``stroke``.

To complete this example, let's add a rectangle around the two points:

        canvas.addGraphic(JGraphics.path(new Rectangle(25, 25, 100, 50),
            Styles.strokeWidth(Color.blue, 2f)));

When the canvas is rendered, it should appear as below:

![Hello World Image](HelloWorld.png)