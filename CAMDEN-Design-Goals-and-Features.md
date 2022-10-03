Motivated by the Singletrack project (a precursor to [SIMA](https://sima.ucar.edu/about)), the CAMDEN project was created to create a new CAM infrastructure to meet the SIMA science and computational needs. This page documents those needs and some of the features that implement them.

*Table of Contents*
- [CAM needs to be more run-time configurable](#cam-needs-to-be-more-run-time-configurable)
- [Remove obstacles to use of specialized high-performance processing units (e.g., GPUs, FPGAs)](#remove-obstacles-to-use-of-specialized-high-performance-processing-units-eg-gpus-fpgas)
- [Modularity](#modularity)
- [Run-time data checking](#run-time-data-checking)
- [Efficient offline testing and simulation](#efficient-offline-testing-and-simulation)

***

## CAM needs to be more run-time configurable
- To make CAM and CESM more available, e.g., for usage in containers and the cloud, a build of CAM should be more configurable that it is at present.
- One feature that makes CAM more run-time configurable is moving physics suites to the [CCPP](https://dtcenter.org/community-code/common-community-physics-package-ccpp). By allowing CAM to compile in more than one physics suite, the physics suite can be selected at run time (e.g., as a namelist variable).
- Another feature needed to make CAM more run-time configurable is making dycores themselves more run-time configurable. For instance, the SE dycore will no longer require the number of advected constituents to be specified at compile time.
## Remove obstacles to use of specialized high-performance processing units (e.g., GPUs, FPGAs)
- The chunk structure in CAM physics served its purpose when threading was the only way to accelerate code. However, to make the best use of both threading and modern accelerators, a flexible chunking mechanism is required. 
- Moving to flexible precision of data is important for being able to test both performance improvements and the affect on model quality. The CCPP is explicitly designed to allow for compile-time selection of precision at the physics suite level as well as for individual fields. In addition, the new infrastructure is explicitly designed to handle the case where the dycore is running at a different precision than the physcs (i.e., by using proper field promotion and demotion primitives).
## Modularity
In order to continue to allow CAM to grow without an ever increasing cost of bringing in new features, CAM must be more modular. A classic example is chemistry which ACOM would like to make modular but which is currently entwined with CAM in many areas (e.g., code in CAM repository, extensive configuration code dedicated to chemistry, extensive namelist building code and data dedicated to chemistry, large number of use cases containing chemistry configuration data). The new CAM infrastructure contains features to increase modularity.
- Support for multiple namelists. This allows modular components to contain their own namelist (run-time configuration options). The active namelists are combined to produce atm_in.
- Flexible handling of constituent information. Modular components can provide constituent information via metadata (if component is a CCPP scheme) or at run time.
## Run-time data checking
## Efficient offline testing and simulation