# Updating 3rd party dependencies

The 3rd party packages are installed with prefix <code>/opt/vespa-deps</code>, thus the libraries are put in a nonstandard location. As long as the library names are not changed, the package should not provide the shared library. Otherwise, we could end up missing the OS provided version of a package due to the vespa 3rdparty version of the package being incorrectly installed instead.

    $ rpm -q --provides libzstd
    libzstd = 1.4.4-1.el8
    libzstd(x86-64) = 1.4.4-1.el8
    libzstd.so.1()(64bit)
    $ rpm -q --provides vespa-libzstd
    vespa-libzstd = 1.5.6-1.el8
    vespa-libzstd(x86-64) = 1.5.6-1.el8

The following fragment from [vespa-zstd.spec.tmpl](zstd/vespa-zstd.spec.tmpl) is used to filter away all shared libraries from the automatically generated list of provides when building the rpm:

    # Don't provide shared library or pkgconfig
    %global __provides_exclude ^(lib.*\\.so\\.[0-9.]*\\(\\)\\(64bit\\)|pkgconfig\\(.*)$

Similarly, vespa and the 3rd party packages must also require the 3rdparty packages but not the shared libraries they contain:

    # Exclude automated requires for libraries in /opt/vespa-deps/lib64.
    %global __requires_exclude ^libzstd\\.so\\.[0-9.]*\\([A-Za-z._0-9]*\\)\\(64bit\\)$

Due to depending on the 3rd party package and not the libraries, the dependencies must often be pinned to a specific version. We currently don't have a good solution of specifying the version in one location. We currently use notes in <code>.copr/Makefile</code>, e.g. for gtest:

```
# Version
MAJOR=1
MINOR=16
PATCH=0
RELEASE=1

# Note:
#
# Version above must be kept in sync with _vespa_gtest_version in rpm
# spec files for vespa-abseil-cpp, vespa-protobuf,
# vespa-build-dependencies and vespa.
```

We also define a version macro in the specs file for each relevant package:

    $ git grep '%global .*_gtest_version'
    abseil-cpp/vespa-abseil-cpp.spec.tmpl:%global _vespa_gtest_version 1.18.0
    build-dependencies/vespa-build-dependencies.spec.tmpl:%global _vespa_gtest_version 1.18.0
    gbenchmark/vespa-gbenchmark.spec.tmpl:%global _vespa_gtest_version 1.18.0
    grpc/vespa-grpc.spec.tmpl:%global _vespa_gtest_version 1.18.0
    highway/vespa-highway.spec.tmpl:%global _vespa_gtest_version 1.18.0
    opentelemetry-cpp/vespa-opentelemetry-cpp.spec.tmpl:%global _vespa_gtest_version 1.18.0
    protobuf/vespa-protobuf.spec.tmpl:%global _vespa_gtest_version 1.18.0

A specific version macros should be defined to the same value in all spec files and be in sync with the values in the corresponding <code>.copr/Makefile</code>.

When building a new version of a package, all packages that depend on a pinned version of the package must also be rebuilt. If the version number is not increased then the <code>RELEASE</code> value should be increased instead. This might imply more strict version pinning that also includes the release, e.g. <code>1.16.0-1%{?dist}</code>. Since the build-dependencies package has no upstream, we always bump the version.

## Building and publishing the packages

The packages are built by the internal
[vespaai-3rdparty](https://buildkite.com/vespaai/vespaai-3rdparty) Buildkite
pipeline, which runs the build scripts in the vespaai/3rdparty repository.
Merging a change here does not start it: after the PR is merged to
<code>master</code>, start a new build of that pipeline on <code>main</code>.

The build clones this repository's <code>master</code> branch and builds the
packages for el8, el9, and el10 on x86_64 and aarch64, using each package's
<code>.copr/Makefile</code> to make the source RPM. It rebuilds a package only
when the last commit touching the package's directory differs from the commit
of its last successful build, which is another reason to bump the version or
<code>RELEASE</code> of every dependent package. The signed RPMs are published
to the [vespa/open-source-rpms](https://cloudsmith.io/~vespa/repos/open-source-rpms/)
repository on Cloudsmith.

When the build is done, check that the new packages are on Cloudsmith for
every EL version and architecture before changing the version pins in the
vespa repo. Arch-specific packages are in the <code>x86_64</code> and
<code>aarch64</code> trees, and noarch packages such as
<code>vespa-build-dependencies</code> in the <code>noarch</code> tree. For
example, for <code>vespa-jllama</code> 4.9.3:

```
pkg='vespa-jllama(-cuda)?-4\.9\.3-'
for el in 8 9 10; do for arch in x86_64 aarch64 noarch; do
  base=https://dl.cloudsmith.io/public/vespa/open-source-rpms/rpm/el/$el/$arch
  primary=$(curl -fsS $base/repodata/repomd.xml |
    grep -o 'href="[^"]*primary\.xml[^"]*"' | head -1 | cut -d'"' -f2)
  echo "el$el/$arch:"
  curl -fsS $base/$primary | gzip -dc |
    grep -oE "href=\"[^\"]*($pkg)[^\"]*\"" | cut -d'"' -f2
done; done
```

## Changing vespa rpm spec to use new 3rd party dependencies

The <code>[dist/vespa.spec.tmpl](https://github.com/vespa-engine/vespa/blob/master/dist/vespa.spec.tmpl)</code> file in the <code>[vespa](https://github.com/vespa-engine/vespa)</code> repo also contains version macros that should be in sync. Don't forget to update <code>_vespa_build_dependencies_version</code> (which is not present as a version macro in vespa-3rdparty-deps repo).

## Changing references to vespa rpm spec template in <code>docker-image-dev</code> repo

The file <code>build/vespa-src-ref.txt</code> in the <code>[docker-image-dev](https://github.com/vespa-engine/docker-image-dev)</code> repo sets `VESPA_SRC_REF` to a specific git commit in the <code>[vespa](https://github.com/vespa-engine/vespa)</code> repo; the Dockerfiles receive it as a build argument. The value is used when building vespa build images to download a specific version of <code>vespa.spec.tmpl</code> and use it to get the proper dependencies pre-installed. The vespaai/build-dependencies and vespaai/yahoo-build-dependencies repos have the same file. See the README in vespaai/build-dependencies for updating these images, the build image digests in vespaai/buildkite, and the order in which to merge the PRs.
