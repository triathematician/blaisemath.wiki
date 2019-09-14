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

## List of Packages
All of the following are under one of the above libraries, under the `com.googlecode.blaisemath` root package:

| Library | Package | Description |
|---------|---------|-------------|
|firestarter|firestarter.editor||
|firestarter|firestarter.property||
|firestarter|firestarter.swing||
|blaise-common|annotation||
|blaise-common|coordinate||
|blaise-common|encode||
|blaise-common|geom||
|blaise-common|palette||
|blaise-common|primitive||
|blaise-common|style||
|blaise-common|util||
|blaise-common|util.swing||
|blaise-json|json||
|blaise-graphics|graphics||
|blaise-graphics|graphics.impl||
|blaise-graphics|graphics.svg||
|blaise-graphics|graphics.swing||
|blaise-graphics|graphics.swing.render||
|blaise-graphics-ui|palette.ui||
|blaise-graphics-ui|primitive.ui||
|blaise-graphics-ui|style.ui||
|blaise-svg|*tbd*||
|blaise-graph-theory|graph||
|blaise-graph-theory|graph.generate||
|blaise-graph-theory|graph.layout||
|blaise-graph-theory|graph.metrics||
|blaise-graph-theory-ui|graph.view||


# Related Projects
* <https://github.com/triathematician/firestarter>
* <https://github.com/triathematician/blaise-legacy>

# External Links
* <https://github.com/google/guava>
* <https://commons.apache.org/proper/commons-math/>
* <https://bitbucket.org/asomov/snakeyaml>
* <https://kenai.com/projects/bsaf/pages/Home>
* <https://github.com/FasterXML/jackson>