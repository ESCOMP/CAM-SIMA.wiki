# CAMDEN Testing

This page describes the various automated and manual tests that are run for CAMDEN whenever the code is modified, as well as instructions for how to add new tests.

## Python Unit Testing

CAMDEN supports two kinds of python unit tests, `doctest` and `unittest` tests, both of which are part of the standard python library.  

All `unittest` tests should  be in:

`CAMDEN/test/unit`

while all files used by the tests should be in:

`CAMDEN/test/unit/sample_files`

All `unittest` tests are automatically run via Github Actions whenever a Pull Request is opened, modified, or merged.  

All `doctest` tests are also run automatically as long as the scripts they are located in are under `CAMDEN/cime_config` or `CAMDEN/src/data`.

Finally, when adding new tests, determine if the test can be done in only a few lines with minimal interaction with external files or variables.  If so, then it would likely be best as a `doctest`.  Otherwise it should be a `unittest` test.  Failure to follow this rule of thumb could result in a failure in the Github Actions workflow.


