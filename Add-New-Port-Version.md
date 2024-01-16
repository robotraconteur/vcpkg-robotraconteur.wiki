To add a new port version, do the following:

* Update the `portfile.cmake` to the `REF` and `SHA512` values of the new version. Adjust the rest of the portfile if necessary.
* Add the `version-semver` version value in `vcpkg.json`
* Run `vcpkg format-manifest ports/<port>/vcpkg.json`
* Run `vcpkg.exe --x-builtin-ports-root=./ports --x-builtin-registry-versions-dir=./versions x-add-version <port>` to add the new version to the registry.

