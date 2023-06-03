This page describes the various automated and manual tests that are run for CAM-SIMA whenever the code is modified, as well as instructions for how to add new tests.

## Python Unit Testing

CAM-SIMA supports two kinds of python unit tests, `doctest` and `unittest` tests, both of which are part of the standard python library.  

All `unittest` tests should  be in:

`CAM-SIMA/test/unit`

while all files used by the tests should be in:

`CAM-SIMA/test/unit/sample_files`

All `unittest` tests are automatically run via Github Actions whenever a Pull Request (PR) is opened, modified, or merged.  

All `doctest` tests are also run automatically as long as the scripts they are located in are under `CAM-SIMA/cime_config` or `CAM-SIMA/src/data`.

To manually run all of the unit tests at any time, simply run the following shell script:

`CAM-SIMA/test/run_tests.sh`

Finally, when adding new tests, determine if the test can be done in only a few lines with minimal interaction with external files or variables.  If so, then it would likely be best as a `doctest`.  Otherwise it should be a `unittest` test.  Failure to follow this rule of thumb could result in test failures in the Github Actions workflow.  Also remember to add your new tests to the `run_tests.sh` script so future users can easily run the tests manually.

## Static Source Code Analysis

### Python

Any python script which is added or modified via a PR will automatically be analyzed using `pylint`, and must have a score of 9.5 or greater in order to not be marked as a test failure.  The hidden `pylintrc` file used for the analysis can be found here:

`CAM-SIMA/test/.pylintrc`

Users can also manually run `pylint` against the core python build scripts by running the following shell script:

`CAM-SIMA/test/pylint_test.sh`

Please note that `pylint` is not part of the standard python library, and so it may need to be installed before being able to run the shell script.
