# BlaiseApp change log

- **blaise-app** [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-app/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/blaise-app)

## 0.2.0-beta (xx-May-2016)
- [#114](/triathematician/blaisemath/issues/114) Restructured format of menu yaml definition files:
  - Top-level keys for menubar/toolbar must be all caps: "MENUBAR" and "TOOLBAR".
  - MenuBar must contain a list rather than allowing a map.
  - Options sub-menus now have their actions as the key, and sub-menu name encoded in the map content (more consistent with how actions are used elsewhere in the config).
- [#113](/triathematician/blaisemath/issues/113) Added support for "sub-menus" on the toolbar, which are configured just like sub-menus in the menubar, but launched as a popup menu when you click on the button in the toolbar.
- [#112](/triathematician/blaisemath/issues/112) Added support for toggle buttons, check boxes, and radio buttons on the toolbar (using a `type` parameter in the config file).
- [#111](/triathematician/blaisemath/issues/111) Added support for check boxes and radio buttons in menus (using a `type` parameter in the config file).
- [#110](/triathematician/blaisemath/issues/110) Switched yaml dependency to `jackson-dataformat-yaml`.
- Created new class `ApplicationMenuConfig` with the BSAF utilities that were formerly in `MenuConfig`.
- Created new class `OptionMenuConfig` to handle sub-menus with a list of options defined by a static method call.
- Improved error handling.