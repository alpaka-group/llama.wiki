# Preparation

* All examples must build.
* All unit tests must build and pass.
* The documentation must build (check readthedocs).
* Verify that the documentation is up-to-date.
* Verify that the README.md is up-to-date.
* Verify that the CHANGELOG.md is up-to-date.
* Verify that `.zenodo.json` is up-to-date, especially regarding contributors.
* Bump the version number in `llama.hpp` and `docs/conf.py`.
* Optionally create a release branch.
* Test the release/develop branch in downstream projects (e.g. picongpu).

# Release

* Set release date in CHANGELOG.md and commit to release/develop branch.
* Create a tag from the release/develop branch naming it v{MAJOR_VERSION}.{MINOR_VERSION}
* Draft a new release on GitHub: https://github.com/alpaka-group/llama/releases.
    * Select the previously created tag.
    * Release title: "Version {MAJOR_VERSION}.{MINOR_VERSION}"
    * Copy the section concering this release from CHANGELOG.md into the description.
    * Publish
* If any commits where added to the optional release branch, merge those back into develop.