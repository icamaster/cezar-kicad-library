# Description
This is my Kicad library that I use for various projects.

# Usage

## Installing libraries
Clone the library:
```
git clone https://github.com/icamaster/cezar-kicad-library
```

Add the following Kicad environmetal variables from `Preferences` -> `Configure Paths...`

```
KICAD_USER_3DMODEL_DIR : (../)cezar-kicad-library/3dmodels
KICAD_USER_DATASHEETS : (../)cezar-kicad-library/datasheets
```

## Adding a new component

Component fields:
* Reference
* Footprint
* Datasheet
* Description
* Part Number (no spaces)
* Manufacturer
* Part Number Alt (optional, no spaces)
* Manufacturer Alt (optional, no spaces)

# Credits

Most library components are either copies or slight variations of [Kicad's library](https://gitlab.com/kicad/libraries).

Most of the 3D models and datasheets are obtained from the manufacturer's webpages. If you are a manufacturer that wants a specific 3D model or datasheet removed, please raise an issue or contact me. 