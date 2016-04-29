# BlaiseGraphics change log

## 2.2.0 (23-Apr-2016)
- Updated constructor and copy methods for `AttributeSet`
 + Removed constructor, clone, and `with()` methods from `AttributeSet`, replaced with static methods `create()`, `createWithParent()`, `copyOf()`, `flatCopyOf()`, and `of()`.
 + Added static `copy()` method in `AttributeSet` to copy a limited set of attributes only.
 + Added `immutableWithParent()` fluent method to `AttributeSet`.
 + Removed `ImmutableAttributeSet` from public API (now package-private)
- Add z-order sort methods to `GraphicUtils`
- Add point selection flag to `DelegatingNodeLinkGraphic`
- Added SPI for `Marker`, used now by `Markers.getAvailableMarkers()`
- Add annotation `@SvgAttribute` to mark attributes aligned with SVG spec.
- Can now cmd+drag on mouse for selection gestures.
- Fix issue with `DelegatingPointSetGraphic` relating to how points were updated when only positions changed
- Fix issue with how inherited styles were used for rendering
- Update `firestarter` dependency to 1.3.0
- Test code uses new `blaise-app` package

(continue list starting on 10/25/2015)