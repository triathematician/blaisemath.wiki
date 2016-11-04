# List of Projects

|Type | Name | Purpose | Dependencies |
|-----|------|---------|--------------|
|Core|**[Firestarter](https://github.com/triathematician/firestarter)**|Swing utilities for editing properties of Java objects, including several property editors and a customizable `PropertySheet` component.|*none*|
|Core|**BlaiseCommon**|Some common data structures, annotations, and utilities.|`guava`|
|Core|**BlaiseGraphics**|A [scene graph](http://en.wikipedia.org/wiki/Scene_graph) and style library for creating interactive graphics on a Swing component.|`blaise-common`, `firestarter`|
|Graphs|**BlaiseGraphTheory**|Basic graph theory, graph layout algorithms, and visual graphs.|`blaise-graphics`, `commons-math`, `swing-layout`|
|Graphs|**BlaiseGraphTheory3**|Branch for next generation of `BlaiseGraphTheory`.|`blaise-graphics`, `commons-math`, `swing-layout`|
|SVG/Drawing|**BlaiseSVG**|Converts BlaiseGraphics objects to/from SVG graphics objects and SVG files. _Under development_.|`blaise-graphics`|
|SVG/Drawing|**BlaiseGestures**|Provides mouse gestures for use with the Blaise graphics canvas. _Under development_.|`blaise-graphics`, `bsaf`|
|SVG/Drawing|**BlaiseSketch**|Basic drawing tool based on the blaise stack. _Under development_.|`blaise-gestures`, `blaise-svg`, `snake-yaml`|

# Related Projects
* <https://github.com/triathematician/firestarter>
* <https://github.com/triathematician/blaise-legacy>

# External Links
* <https://github.com/google/guava>
* <https://commons.apache.org/proper/commons-math/>
* <https://bitbucket.org/asomov/snakeyaml>
* <https://kenai.com/projects/bsaf/pages/Home>
* <https://github.com/FasterXML/jackson>