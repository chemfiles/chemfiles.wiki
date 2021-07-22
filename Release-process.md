This is the documentation about the chemfiles release process.

## Creating a release candidate and checking that is builds

1. Create a new branch named `release-X.Y` from `master`
2. Update the VERSION file 
3. Tag the release candidate `X.Y.0-rc1`
4. Upload the release to https://build.opensuse.org/package/show/home:Luthaf/chemfiles-staging and check that the code build in a variety of Linux environment
5. Create a new **DRAFT** PR to https://github.com/conda-forge/chemfiles-lib-feedstock/, checking that the code builds nicely on conda-forge
6. Update https://github.com/JuliaPackaging/Yggdrasil/blob/master/C/Chemfiles/build_tarballs.jl, checking that the code builds on the platforms used for julia bindings
   - Also update the build.jl file with `generate_buildjl.jl C/Chemfiles/build_tarballs.jl`
7. Fix any bugs, create a new release candidate, and go back to 4. as needed.

## Updating the bindings

7. Update all bindings using the diff of `include/chemfiles/capi/*.h` from the last release.
8. Update the tests for the bindings.
9. Check test coverage for the bindings.
10. Fix any bugs, create new release candidates, and go back to 4. as needed.

## Creating the release and packaging

11. Update the CHANGELOG.md file with the final release date.
12. Tag the release `X.Y.Z`.
13. Check that the documentation is being generated and uploaded from Travis
14. Create a new release in [Github](https://github.com/chemfiles/chemfiles/releases/new)
15. Update the library on https://build.opensuse.org/package/show/home:Luthaf/chemfiles
16. Update the library on the https://github.com/conda-forge/chemfiles-lib-feedstock/ PR and merge it

## Release the bindings and package them

17. Update the sub-module, and tag a new release for the bindings
18. Publish rust bindings to crates.io
19. Publish Python bindings
  - create a new PR to https://github.com/conda-forge/chemfiles-python-feedstock/ and merge it
  - create a new PR to https://github.com/conda-forge/chemfiles-feedstock/ and merge it
  - build all wheels and upload them to PyPI with twine
20. Publish Julia bindings using https://pkg.julialang.org/registrator/

## Celebrate and announce

21. Celebrate :cake: :tada: 
22. Announce it to the world