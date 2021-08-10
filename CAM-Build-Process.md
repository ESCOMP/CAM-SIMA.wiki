![Under Construction](under_construction.jpg)

## CAM Build Process

In order to describe the build process, we need to define several source and build directories:
- `<srcroot>`: The CAM sandbox being built. From a case directory, this can be found with `./xmlquery SRCROOT`.
- `<caseroot>`: The location of the case being built.
- `<src_mods>`: The location of the CAM source mods, located at `<caseroot>/SourceMods/src.cam`.
- `<bldroot>`: The location of CAM generated code and compiled code (`.o` and `.mod`). See `atm/obj` under `./xmlquery OBJROOT`.

1. Create a `ConfigCAM` object, used to store build configuration information. Code in `<srcroot>/cime_config/cam_config.py`
2. x