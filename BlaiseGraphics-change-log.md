# BlaiseGraphics change log

- **blaise-graphics** [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-graphics/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-graphics)

## 2.3.0 (TBD)
- 

## 2.2.7 (3-Nov-2016)
- [#136](/triathematician/blaisemath/issues/136) `AttributeSetAdapter` post-processes string decoding, so that certain fields like `fill` and `stroke` have more options for decoding colors.
- [#133](/triathematician/blaisemath/issues/133) Moved some utility classes that were inside `Styles` to separate files (this might break some downstream code).
- [#130](/triathematician/blaisemath/issues/130) Moved anchor utility code from `TextRenderer` to `Styles`

## 2.2.6 (18-Oct-2016)
- [#126](/triathematician/blaisemath/issues/126) Modified `WrappedTextRenderer` so that text is never cut off like `a...` if the text string is short.

## 2.2.5 (25-Aug-2016)
- [#123](/triathematician/blaisemath/issues/123) `Styles` static `getX()` method patterns changed to `xOf()`
- [#122](/triathematician/blaisemath/issues/122) `ShapeRenderer` supports dotted outlines.

## 2.2.4 (13-Jun-2016)
- [#118](/triathematician/blaisemath/issues/118) [#120](/triathematician/blaisemath/issues/120) Fix improper synchronization of points and edges when switching coordinate managers in `DelegatingPointSetGraphic` and `DelegatingEdgeSetGraphic`.
- [#117](/triathematician/blaisemath/issues/117) [#121](/triathematician/blaisemath/issues/121) Migrate `AttributeSet` and related classes from `blaise-common` to `blaise-graphics`.

## 2.2.2 (18-May-2016)
- [#108](/triathematician/blaisemath/issues/102) Fixed bug introduced in 2.2.1 causing MultilineTextRenderer to ignore "offset" style setting

## 2.2.1 (1-May-2016)
- [#102](/triathematician/blaisemath/issues/102) [#103](/triathematician/blaisemath/issues/103) Made computation of text line height in `TextRenderer` and `MultilineTextRenderer` platform-independent so bounding boxes are computed properly.
- [#102](/triathematician/blaisemath/issues/102) [#103](/triathematician/blaisemath/issues/103) `TextRenderer` and `MultilineTextRenderer` use "fractional metrics" hint before drawing text for smoother zooming
- [#101](/triathematician/blaisemath/issues/101) Revised `AttributeSet` API to allow null values in `of()` constructors, to override parent defaults
- [#100](/triathematician/blaisemath/issues/100) `TextRenderer` supports use of string attributes for `text-anchor`: `start`, `middle`, or `end` and for `alignment-baseline`: `baseline`, `middle`, or `hanging`. This determines where an `AnchoredText` is rendered relative to its anchor point.
- [#100](/triathematician/blaisemath/issues/100) `MultilineTextRenderer` supports use of `text-anchor` and `alignment-baseline` as well, determining the position of the bounding box of the text relative to the anchor point.
- Added utility methods to `Anchor` to help shifting anchor points for rectangles.

## 2.2.0 (23-Apr-2016)
- [#99](/triathematician/blaisemath/issues/99) Can now cmd+drag on mouse for selection gestures.
- Updated constructor and copy methods for `AttributeSet`
 + Removed constructor, clone, and `with()` methods from `AttributeSet`, replaced with static methods `create()`, `createWithParent()`, `copyOf()`, `flatCopyOf()`, and `of()`.
 + Added static `copy()` method in `AttributeSet` to copy a limited set of attributes only.
 + Added `immutableWithParent()` fluent method to `AttributeSet`.
 + Removed `ImmutableAttributeSet` from public API (now package-private)
- Add z-order sort methods to `GraphicUtils`
- Add point selection flag to `DelegatingNodeLinkGraphic`
- Added SPI for `Marker`, used now by `Markers.getAvailableMarkers()`
- Add annotation `@SvgAttribute` to mark attributes aligned with SVG spec.
- Fix issue with `DelegatingPointSetGraphic` relating to how points were updated when only positions changed
- Fix issue with how inherited styles were used for rendering
- Update `firestarter` dependency to 1.3.0
- Test code uses new `blaise-app` package

(continue list starting on 10/25/2015)