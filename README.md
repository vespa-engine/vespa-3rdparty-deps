# vespa-3rdparty-deps
Setup for building third party dependencies used in Vespa,
where there isn't any suitable RPM available.

See updating-dependencies-notes.md for more details.

These packages are built by the internal
[vespaai-3rdparty](https://buildkite.com/vespaai/vespaai-3rdparty) Buildkite
pipeline and published to the
[vespa/open-source-rpms](https://cloudsmith.io/~vespa/repos/open-source-rpms/)
repository on Cloudsmith; see updating-dependencies-notes.md. They used to be
built on Copr, and each package's `.copr/Makefile` is still the build recipe.
