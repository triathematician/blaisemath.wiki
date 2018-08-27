# BlaiseGraphics change log

- **blaise-graphics** [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-graphics/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-graphics)

## Releases 2.3.*
- [2.3.0](/triathematician/blaisemath/milestone/5)
   - *Work in progress*

## Releases 2.2.*
- [2.2.20](/triathematician/blaisemath/milestone/44?closed=1)
  - Added explicit animation flag to JGraphicComponent so that zoom operations can be easily done without zoom
- [2.2.19](/triathematician/blaisemath/milestone/41?closed=1)
  - UpdatingGraphicComposite utility class simplifies keeping composite graphics up to date
- 2.2.18 skipped
- [2.2.17](/triathematician/blaisemath/milestone/39?closed=1)
  - Fixed issue with JGraphicComponent zoomTo method improperly using component location
  - Support for floating-point icon location rendering, for smoother displays
- [2.2.16](/triathematician/blaisemath/milestone/35?closed=1) (19-May-2017)
  - JGraphicComponent zoomTo respects component margin
- [2.2.15](/triathematician/blaisemath/milestone/33?closed=1)
  - Fixed issue with styles/anchors in WrappedTextRenderer
  - Fixed issue with scaling rectangles when target was not centered at (0,0) in PanAndZoomHandler
- [2.2.14](/triathematician/blaisemath/milestone/31?closed=1)
  - Use proper font size in WrappedTextRenderer when automatically making text smaller
  - Fixed uncaught exceptions with null primitives in graphics
- [2.2.13](/triathematician/blaisemath/milestone/32?closed=1)
  - Null check in `Styles#getAnchor` method
- [2.2.12](/triathematician/blaisemath/milestone/29?closed=1)
  - Implemented support for anchors with icon/image renderers
  - Fixed issue with multiline computations in WrappedTextRenderer
  - Added utility methods in Styles for working with anchors
- [2.2.11](/triathematician/blaisemath/milestone/26?closed=1)
  - Bug fix with insets zoomToAll
- [2.2.10](/triathematician/blaisemath/milestone/25?closed=1)
  - Added support for configurable insets with zoomToAll in JGraphicComponent
- [2.2.9](/triathematician/blaisemath/milestone/24?closed=1)
  - Fixed zoom issue with zero width/height
  - Center wrapped text inside circle
- [2.2.8](/triathematician/blaisemath/milestone/22?closed=1)
  - Text rendering improvements
- [2.2.7](/triathematician/blaisemath/milestone/18?closed=1)
  - Style-related refactoring
- [2.2.6](/triathematician/blaisemath/milestone/16?closed=1)
  - Improved `WrappedTextRenderer`
- [2.2.5](/triathematician/blaisemath/milestone/14?closed=1)
  - Style-related refactoring
  - Changed `Styles` get pattern
- [2.2.4](/triathematician/blaisemath/milestone/13?closed=1) (13-Jun-2016)
  - Fix point synchronization issue
  - Some code migration/refactoring
- [2.2.2](/triathematician/blaisemath/milestone/6?closed=1) (18-May-2016)
  - Fix issue with style rendering
- [2.2.1](/triathematician/blaisemath/milestone/4?closed=1) (1-May-2016)
  - Fixed issues with text rendering/anchoring
- [2.2.0](/triathematician/blaisemath/milestone/3?closed=1) (23-Apr-2016)
  - Significant refactoring of `AttributeSet`
  - Graphics can be z-sorted in `GraphicUtils`
  - Improved `Marker` API
  - Fixed some point synchronization issues
  - Updated dependencies