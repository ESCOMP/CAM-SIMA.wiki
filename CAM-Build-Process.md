![Under Construction](under_construction.jpg)

## CAM Build Process

In order to describe the build process, we need to define several source and build directories:
- `<srcroot>`: The CAM sandbox being built. From a case directory, this can be found with `./xmlquery SRCROOT`.
- `<caseroot>`: The location of the case being built.
- `<src_mods>`: The location of the CAM source mods, located at `<caseroot>/SourceMods/src.cam`.
- `<bldroot>`: The location of CAM generated code and compiled code (`.o` and `.mod`). See `atm/obj` under `./xmlquery OBJROOT`.

1. Create a `ConfigCAM` object, used to store build configuration information. Code in `<srcroot>/cime_config/cam_config.py`
    - Inputs:
        - `<case>`: A CIME case object
        - `<case_log>`: A python logger
2. Generate CAM source code. This sequence has several steps, each of which is performed if any of its inputs has changed.
    1. Create a `BuildCacheCAM` object (`<srcroot>/cime_config/cam_build_cache.py`).
        - `<build_cache>`: an optional cache file (created by previous build). This file is created in the the case build directory (bld/atm/obj).