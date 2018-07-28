# Using BlaiseCommon

*BlaiseCommon* is a utility library primarily built for use in other Blaise libraries, but can be used for other purposes as well. Each package in the library provides a collection of useful classes (not necessarily related). Blaise Common makes extensive use of the [guava utility library](https://github.com/google/guava).

## Annotations
The `annotation` package includes general-purpose annotation classes.

## Style
The `style` package defines a component `AttributeSet` that can be used for consolidating key-value information in a flexible format, somewhat similar to *cascading style sheets*. It also includes definitions of `Anchor` (for compass locations) and `Marker` (for defining shapes).

## Utilities
The `util` package contains a collection of mostly unrelated utility classes, and has a wide range of applications. Most of the classes here are not related to each other.

### Converter Utilities
The `util.converter` package includes utilities for converting objects between various types.

### Coordinate Utilities
The `util.coordinate` package includes a thread safe class that manages a large class of points: `CoordinateManager`, and other classes helpful for working with this cache.

## Geometry Utilities
The `util.geom` package includes utilities for working with geometry components such as points and shapes.

### Event Utilities
The `util.event` package contains utilities for working with Java events (has found in the `java.awt.event` package).

### Swing Utilities
The `util.swing` package contains classes useful for working with swing components.

### XML Utilities
The `util.xml` package contains classes useful for converting objects to and from XML.