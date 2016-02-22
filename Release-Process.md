Clocker Releases
================

This describes the process to follow for generating a Clocker release. Once we have code in `master` that we want to turn into a release, the following process can be followed to create the required distribution and other artifacts on the various repositories.

The final release will consist of:

1. Code in `releases/<version>` branch updated with correct Clocker and other versions, and tagged as `v<version>`.
2. Clocker `brooklyn-clocker-dist.tar.gz` archive and ``brooklyn-clocker-dist.tar.gz.asc` signature on the `releases/` page.
3. Clocker Jar files pushed to Sonatype and to Cloudsoft Artifactory.
4. Docker Hub `clockercentral/clocker` image created with tag `<vaersion>`.

## Release Process

TODO