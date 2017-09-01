## What is Cake?

[Cake](https://cakebuild.net/) is a build too used for automating multi-stage
builds with .NET projects (both Core and Framework). I like it because you write
your build scripts using incredibly simple C# style syntax, this build script 
defined in `build.cake` in the backend folder.

## What does the Cake Build Script Currently Do?

**This need to be updated with each change to `build.cake`**

1. Unit Testing
    - Runs all unit tests for Boneless Pharmacy
        - If a test fails, stop the build and throw an exception
2. Create Production Build
    - Depends on all previous tests to succeed
    - Builds the solution in _Production_ configuration

## What can we assume from Cake succeeding with the build?

**This need to be updated with each change to `build.cake`**

If the Cake Build completes, it is implied the build...:

- Has passed all tests
- Is at production standard with no debug code/dependencies