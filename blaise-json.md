# Using blaise-json

*blaise-common* contains serializers, deserializers, and proxy classes for a number of standard Java classes (mostly in `java.awt`) as well as for some classes in `blaise-common`, using [Jackson](https://github.com/FasterXML/).

- `java.lang` support
  - Class
- `java.awt` support
  - Color
  - Insets
  - Point2D
  - Point
  - Rectangle2D
  - Rectangle
- `blaise-common` support
  - AttributeSet
  - Palette
- guava class support
  - Range

In addition, `BlaiseJson` provides module/mapper support for these. See `BlaiseJson.allModule()`, `BlaiseJson.allMapper()`, `BlaiseJson.awtModule()`, and `BlaiseJson.awtMapper()`.