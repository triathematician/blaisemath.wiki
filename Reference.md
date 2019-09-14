# List of Projects

|Group| Name | Purpose | Dependencies |
|-----|------|---------|--------------|
|firestarter|**[firestarter](https://github.com/triathematician/firestarter)**|Provides editors for various Java bean object types, and a generic, customizable PropertySheet.|*none*|
|common|**blaise-common**|Common utilities shared across Blaise projects.|`guava`, `javafx-graphics`|
|common|**blaise-json**|Support for JSON serialization of blaisemath and some Java types, using Jackson.|`blaise-common`, `jackson-databind`|
|graphics|**blaise-graphics**|Java2D graphics support, for easy construction of scene graphs and rendering onto the canvas.|`blaise-common`|
|graphics|**blaise-graphics-ui**|Swing UI support for graphics components.|`blaise-graphics`, `firestarter`|
|graph theory|**blaise-graph-theory**|Graph definitions and algorithms.|`blaise-common`|
|graph theory|**blaise-graph-theory-ui**|Swing UI components for blaise-graph-theory.|`blaise-graph-theory`, `blaise-graphics-ui`|
|graphics|**blaise-svg**|Utilities for working with SVG, and for converting SVG to/from Java2D graphics.|`blaise-graphics`|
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