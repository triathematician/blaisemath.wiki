# blaise-graphics change log

- **blaise-graphics** [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-graphics/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-graphics)

## Releases 3.0.*
#### [3.0.0](/triathematician/blaisemath/milestone/5)
   - *Work in progress*
   - [#158](/triathematician/blaisemath/issues/158) Update to Java 8 and Guava 24+

## Releases 2.2.*
- [2.2.22](/triathematician/blaisemath/milestone/50?closed=1) **(29-Nov-2018)**
  - [#216](/triathematician/blaisemath/issues/216) Fixed issue where WrappedTextRenderer would sometimes skip the last character of a string
- [2.2.21](/triathematician/blaisemath/milestone/49?closed=1) **(14-Nov-2018)**
  - [#197](/triathematician/blaisemath/issues/197) Updated WrappedTextRenderer bounding box code to provide a better approximation of text bounds
  - [#208](/triathematician/blaisemath/issues/208) Added change events for transform on JGraphicComponent
  - [#213](/triathematician/blaisemath/issues/213) Patched issue rendering dotted lines at high resolution
- [2.2.20](/triathematician/blaisemath/milestone/44?closed=1) **(27-Aug-2018)**
  - [#205](/triathematician/blaisemath/issues/205) Added explicit animation flag to JGraphicComponent so that zoom operations can be easily done without zoom
- [2.2.19](/triathematician/blaisemath/milestone/41?closed=1) **(6-Sep-2017)**
  - [#139](/triathematician/blaisemath/issues/139) UpdatingGraphicComposite utility class simplifies keeping composite graphics up to date
- [2.2.18](/triathematician/blaisemath/milestone/46?closed=1) **(12-Aug-2017)**
  - [#193](/triathematician/blaisemath/issues/193) Fix issue with PanAndZoomHandler tracking component insets
- [2.2.17](/triathematician/blaisemath/milestone/39?closed=1) **(3-Jun-2017)**
  - [#189](/triathematician/blaisemath/issues/189) Fixed issue with JGraphicComponent zoomTo method improperly using component location
  - [#190](/triathematician/blaisemath/issues/190) Support for floating-point icon location rendering, for smoother displays
- [2.2.16](/triathematician/blaisemath/milestone/35?closed=1) **(19-May-2017)**
  - [#183](/triathematician/blaisemath/issues/183) JGraphicComponent zoomTo respects component margin
- [2.2.15](/triathematician/blaisemath/milestone/33?closed=1) **(18-May-2017)**
  - [#180](/triathematician/blaisemath/issues/180) Fixed issue with styles/anchors in WrappedTextRenderer
  - [#182](/triathematician/blaisemath/issues/182) Fixed issue with scaling rectangles when target was not centered at (0,0) in PanAndZoomHandler
- [2.2.14](/triathematician/blaisemath/milestone/31?closed=1) **(11-May-2017)**
  - Use proper font size in WrappedTextRenderer when automatically making text smaller
  - Fixed uncaught exceptions with null primitives in graphics
- [2.2.13](/triathematician/blaisemath/milestone/32?closed=1) **(22-Mar-2017)**
  - Null check in `Styles#getAnchor` method
- [2.2.12](/triathematician/blaisemath/milestone/29?closed=1) **(22-Mar-2017)**
  - Implemented support for anchors with icon/image renderers
  - Fixed issue with multiline computations in WrappedTextRenderer
  - Added utility methods in Styles for working with anchors
- [2.2.11](/triathematician/blaisemath/milestone/26?closed=1) **(10-Mar-2017)**
  - Bug fix with insets zoomToAll
- [2.2.10](/triathematician/blaisemath/milestone/25?closed=1) **(27-Feb-2017)**
  - Added support for configurable insets with zoomToAll in JGraphicComponent
- [2.2.9](/triathematician/blaisemath/milestone/24?closed=1) **(21-Feb-2017)**
  - Fixed zoom issue with zero width/height
  - Center wrapped text inside circle
- [2.2.8](/triathematician/blaisemath/milestone/22?closed=1) **(6-Feb-2017)**
  - Text rendering improvements
- [2.2.7](/triathematician/blaisemath/milestone/18?closed=1) **(3-Nov-2016)**
  - Style-related refactoring
- [2.2.6](/triathematician/blaisemath/milestone/16?closed=1) **(19-Oct-2016)**
  - Improved `WrappedTextRenderer`
- [2.2.5](/triathematician/blaisemath/milestone/14?closed=1) **(25-Aug-2016)**
  - Style-related refactoring
  - Changed `Styles` get pattern
- [2.2.4](/triathematician/blaisemath/milestone/13?closed=1) **(13-Jun-2016)**
  - [#121](/triathematician/blaisemath/issues/121) Some code migration/refactoring
  - [#120](/triathematician/blaisemath/issues/120) Fix additional coordinate synchronization issues
- [2.2.2](/triathematician/blaisemath/milestone/47?closed=1) **(2-Jun-2016)**
  - [#118](/triathematician/blaisemath/issues/118) Fix issue with node cache in `DelegatingPointSetGraphic`
- [2.2.2](/triathematician/blaisemath/milestone/6?closed=1) **(19-May-2016)**
  - Fix issue with style rendering
- [2.2.1](/triathematician/blaisemath/milestone/4?closed=1) **(1-May-2016)**
  - Fixed issues with text rendering/anchoring
- [2.2.0](/triathematician/blaisemath/milestone/3?closed=1) **(23-Apr-2016)**
  - Significant refactoring of `AttributeSet`
  - Graphics can be z-sorted in `GraphicUtils`
  - Improved `Marker` API
  - Fixed some point synchronization issues
  - Updated dependencies