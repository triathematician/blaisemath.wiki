# Package Dependencies

## First-order Dependencies
These lists show the other packages that each package imports, not including transitive dependencies or external dependencies.

**Tier 1**
- `blaise-common`
- `blaise-math`
- `blaise-parser`
- `firestarter`

**Tier 2**
- `blaise-app --> blaise-common, firestarter`
- `blaise-graphics --> blaise-common, firestarter`

**Tier 3**
- `blaise-gestures --> blaise-graphics`
- `blaise-graphtheory --> blaise-graphics`
- `blaise-svg --> blaise-graphics`
- `blaise-visometry --> blaise-graphics, blaise-math`
- `blaise-widgets --> blaise-graphics`

### Tier 4
- `blaise-sketch --> blaise-app, blaise-gestures, blaise-svg`

## Downstream Usages
These lists show the downstream tree, indicating what is impacted when a library changes.

**Starting with `blaise-common` or `firestarter`:**
- `blaise-app`
 * `blaise-sketch` (1 of 3)
- `blaise-graphics`
 * `blaise-gestures <-- blaise-sketch` (2 of 3)
 * `blaise-graphtheory`
 * `blaise-svg <-- blaise-sketch` (3 of 3)
 * `blaise-visometry`
 * `blaise-widgets`

**Starting with `blaise-math`:**
- `blaise-visometry`