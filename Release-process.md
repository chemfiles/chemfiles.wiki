This is a documentation about the chemfiles release process.

## Creating a release candidate and updating the bindings

1. Create a new branch named `release-X.Y` from `master`
2. Update the VERSION file 
3. Tag the release candidate `X.Y.0-rc1`
4. Update all the Python, Fortran and Rust bindings using the diff of `include/chemfiles.h` from the last release.
5. Update the tests for these bindings.
6. Check test coverage for these bindings.
7. Fix any bugs on the library, and create new release candidates. Go back to 3 as needed.

## Creating the release and packaging

1. Update the CHANGELOG.md file with the release date.
2. Tag the last commit on the `release-X.Y` branch `X.Y.0`.
3. Check that all CI services pass (Travis and Appveyor)
4. Create a new release in [Github](https://github.com/chemfiles/chemfiles/releases/new)
4. Update the code in [chemfiles/conda-recipes](https://github.com/chemfiles/conda-recipes)
    - Update the version of the library
    - Build the recipes on OS X
    - Build the recipes on Linux
5. Update the build script and the archive in [mingw32-chemfiles](https://build.opensuse.org/package/show/home:Luthaf/mingw32-chemfiles)
6. Update the build script and the archive in [mingw64-chemfiles](https://build.opensuse.org/package/show/home:Luthaf/mingw64-chemfiles)
7. Update the sub-module, tag a new release and package it for Python, Fortran and Rust bindings.

Now we can update the Julia binding, as it depends on the conda recipes and the open-suse build for Windows.

1. Update the Julia bindings using the diff of `include/chemfiles.h` from the last release.
2. Update the tests for this binding.
3. Check test coverage for this binding.
4. Tag a new release and send it to METADATA.jl

Do not forget to check that all the documentations are up to date, and that compiled versions are available in the gh-pages branch for each repository.

## Celebrate and announce

1. Celebrate :cake: :tada: 
2. Announce it to the world