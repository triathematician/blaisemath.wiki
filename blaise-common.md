# Using blaise-common

*blaise-common* is a utility library primarily built for use in other Blaise libraries, but can be used for other purposes as well. Each package in the library provides a collection of useful classes (not necessarily related). Blaise Common makes extensive use of the [guava utility library](https://github.com/google/guava).

## Annotations
The `annotation` package includes general-purpose annotation classes.

## Style
The `style` package defines a component `AttributeSet` that can be used for consolidating key-value information in a flexible format, somewhat similar to *cascading style sheets*. It also includes definitions of `Anchor` (for compass locations) and `Marker` (for defining shapes).

## Utilities
The packages under `com.googlecode.blaisemath.util` contain mostly unrelated capabilities with a wide range of applications.

### Coordinate Utilities
The `util.coordinate` package includes a thread safe class that manages a large class of points: `CoordinateManager`, and other classes helpful for working with this cache.

### Encode Utilities
The `util.encode` package includes definitions of `StringEncoder` and `StringDecoder` for converting objects to/from strings, as well as several implementations.

### Geometry Utilities
The `util.geom` package includes utilities for working with geometry components such as points, shapes, and other classes in `java.awt.geom`.

### Swing Utilities
The `util.swing` package contains classes useful for working with swing components.

### Type Utilities
The `util.type` package contains utilities for working with types and Java reflection APIs.

### XML Utilities
The `util.xml` package contains classes useful for converting objects to and from XML.