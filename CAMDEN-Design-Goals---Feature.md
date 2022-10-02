Motivated by the Singletrack project (a precursor to [SIMA](https://sima.ucar.edu/about)), the CAMDEN project was created to create a new CAM infrastructure to meet the SIMA science and computational needs. This page documents those needs and some of the features that implement them.

## CAM needs to be more run-time configurable
- To make CAM and CESM more available, e.g., for usage in containers and the cloud, a build of CAM should be more configurable that it is at present.
- One feature that makes CAM more run-time configurable is moving physics suites to the [CCPP](https://dtcenter.org/community-code/common-community-physics-package-ccpp). By allowing CAM to compile in more than one physics suite, the physics suite can be selected at run time (e.g., as a namelist variable).
- Another feature needed to make CAM more run-time configurable is making dycores themselves more run-time configurable. For instance, the SE dycore will no longer require the number of advected constituents to be specified at compile time.
## Remove obstacles to use of specialized high-performance processing units (e.g., GPUs, FPGAs).
- The chunk structure in CAM physics served its purpose when threading was the only way to accelerate code. However, to make the best use of both threading and modern accelerators, a flexible chunking mechanism is required. 
- Moving to flexible precision of data is important for being able to test both performance improvements and the affect on model quality. The CCPP is explicitly designed to allow for compile-time selection of precision at the physics suite level as well as for individual fields. In addition, the new infrastructure is explicitly designed to handle the case where the dycore is running at a different precision than the physcs (i.e., by using proper field promotion and demotion primitives).
## Modularity
## Run-time data checking
## Efficient offline testing and simulation