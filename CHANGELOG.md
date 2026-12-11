# CHANGELOG

## v0.0.40 - YYYY-MM-DD

### Packaging

- Split the packaging so that each driver has its own DEB/RPM/zip/Python packages.

- Removed generation of Debian 11 Bullseye package because Debian 11 is end-of-life.

- Added generation of Ubuntu 26.04 Resolute Raccoon packages for AMD64 and ARM64 architectures.

- Added generation of macOS Intel Python package.

- Fixed support for suffixed version numbers (for example: `0.0.32-a.1`).

  > Previously, suffixes were allowed, but, with the exception of Python packaging, they were removed from the package version numbers.

- The Python packages do not require a specific Python version anymore (since the driver libraries are written in C++).

- The binary Python packages (wheels) are now built in environments using CPython 3.11 instead of CPython 3.9.

- Updated the *scikit-build-core* build system used to generate the Python packages.

### Features

- (Azure) Removed support for Azurite storage service emulator.

### Fixes

- (Azure) Fixed the generation of URLs that include SAS tokens.

  > These URLs are used when using concat and multifile composition with a connection string.
  > It somehow worked fine previously but broke recently for an unknown reason.
  > The fix consists of checking if the token (which is an URL query string) already starts with a question mark, and if it is the case, we don't insert another question mark between the URL and the query string.

- (Azure) Fixed undefined behaviour that happened when trying to read the header of an empty file fragment.

- (Azure) Fixed warnings appearing on macOS about useless `std::move` calls. These calls were removed.

### CMake

- Cleaned/refactored the CMake code.

- On Windows, the S3 driver's dependencies are now linked statically into the driver.

  > Previously, on Windows, the dependencies of the S3 driver were provided as shared libraries (DLLs) next to the driver's DLL.

- Set the project version to 0.0.0 since the `project` command does not support any `-a`, `-b`, `-rc` suffix.

  > Previously, we created a "no-suffix" variant of the version, where the suffix was stripped, to use that in the `project` command.
  > The version that is really important to us is the version stored in the metadata of the generated packages (with the suffix).
  > So now, it is clear that we do not use the project version.

### CI

- Removed unused workflow `hosted-pure-workflow.yml`.

- Renamed workflow `hosted-ninja-vcpkg_submod` to `test`.

- Renamed workflow `packaging` to `package`.

- Refactored the CI scripts.

- Added Markdown documentation file about Azure CLI authentication.

- Add caching of vcpkg cache.

- Added Markdown documentation file about caching the vcpkg cache.

- The `test` workflow now uploads test results of debug configuration in addition to release configuration results.

  > Previously, only results of release configuration tests were uploaded.

- The `test` workflow now runs its job on each supported Linux distributions, in addition to macOS and Windows, instead of only running on Ubuntu, macOS and Windows.

- The `package` workflow now tests the Python sdists (on all supported OSes), and also tests the Python wheels on all supported OSes.

  > Previously, the Python sdists were not tested, and the Python wheels were tested on macOS and Windows properly but only on a small subset of the supported Linux distributions.

- The container images used to run DEB and RPM package tests (job `test-cpack` of workflow `package.yml`) are now generic images instead of specific KhiopsML build images.

- Package generation now starts by checking the version number.

  > We check that the version number is in the file `src/khiops_driver_common/version.hpp`.
  > Moreover, if we are on a tag, we check that the tag name is equal to the version number that is in the file.

- Custom artifact display (job `artifacts-summary` of workflow `package.yml`) has been removed for simplicity.

- Updated all GitHub actions which had a newer version available.

- Use *uv* to install Python.

  > Python is used in the `test-python` job to create a virtual environment and to install Khiops Core and Khiops drivers.

  > Python is used on Windows in the `test-cpack` job to create a virtual environment and to install Khiops Core.

- Updated the Python version used in jobs of the `package.yml` workflow to `3.15.2`, automatically using the latest patch release.

### vcpkg

- Removed the (unnecessary) S3 driver's vcpkg overlays.