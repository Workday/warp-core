# warp-core

[![Build Status](https://travis-ci.org/Workday/warp-core.svg?branch=master)](https://travis-ci.org/Workday/warp-core)
[![Coverage Status](https://coveralls.io/repos/github/Workday/warp-core/badge.svg?branch=master)](https://coveralls.io/github/Workday/warp-core?branch=master)
[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.workday.warp/warp-core_2.11/badge.svg?subject=scala+2.11)](https://maven-badges.herokuapp.com/maven-central/com.workday.warp/warp-core_2.11)
[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.workday.warp/warp-core_2.12/badge.svg?subject=scala+2.12)](https://maven-badges.herokuapp.com/maven-central/com.workday.warp/warp-core_2.12)
[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.workday.warp/warp-core_2.13/badge.svg?subject=scala+2.13)](https://maven-badges.herokuapp.com/maven-central/com.workday.warp/warp-core_2.13)

WARP (Workday Automated Regression Platform) is a flexible, lightweight, (mostly) functional Scala framework for collecting performance metrics and conducting sound experimental benchmarking.

WARP features a domain specific language for describing experimental designs (conducting repeated trials for different experimental groups). Our library allows users to wrap existing tests with layers of measurement collectors that write performance metrics to a relational database. We also allow users to create arbiters to express custom failure criteria and performance requirements. One arbiter included out of the box is the RobustPcaArbiter, which uses machine learning to detect when a test is deviating from expected behavior and signal an alert.

We believe engineers should reason more scientifically about code performance, and we are excited to provide a platform that allows for easily describing an experiment, collecting benchmark results, and conducting statistical analyses to verify hypotheses about expected performance.

More detailed documentation can be found [here.](https://workday.github.io/warp-core)

## Getting Started

### Starting local services

You can start up the required services (note that the included docker-compose file is not intended to be used in production) to run tests with
```
$ docker-compose up -d
```
And test via
```
$ ./gradlew clean test
```
or to just run unit tests, run the `unitTest` task.

All port values and service version numbers are in `.env`.

## Code Coverage Requirements

We use scoverage and coveralls gradle plugins to track code coverage. We enforce that high coverage should be maintained. At time of
writing, coverage must be at least 92% for a build to pass. If you want to test coveralls out on your fork, sign in to coveralls
and get your repo token. Then you can generate the coverage reports and submit them to coveralls using
```
$ export COVERALLS_REPO_TOKEN=abcdefg
$ ./gradlew clean reportScoverage coveralls
```

## Scalafix

We use [scalafix](https://scalacenter.github.io/scalafix/) to automatically refactor code. Since we are interested in using semantic rules,
we also need to use semanticdb scala compiler plugin, which harvests and dumps semantic information about the symbols and types in our program.
Scalafix semantic rules depend on semanticdb compiler output. Scalafix should be run like this:
```
$ ./gradlew clean scalafix
```


## Publishing
We use the `maven-publish` gradle plugin to stage artifacts and the [JReleaser gradle plugin](https://jreleaser.org/guide/latest/tools/jreleaser-gradle.html)
to sign them and upload them to the [Central Publisher Portal](https://central.sonatype.com).

Please use the included `publish.sh` for publishing. This script handles some subtle interaction between
creating repo tags and scala multiversion plugin.

Example usage:
```
./publish.sh snapshot minor local
```

Will increment minor version component and publish a snapshot (eg 2.3.0-SNAPSHOT) to local maven repo.
Signing and credentials are not required for a local publish.

To publish a release to Maven Central, the invocation would be something like:
```
./publish.sh final minor sonatype
```
or `candidate` instead of `final` for a release candidate. Final and candidate releases must be run from a clone of the
canonical `Workday/warp-core` repo, since the script creates and pushes a repo tag.

To publish a snapshot (eg 7.6.0-SNAPSHOT) to the Central Portal snapshots repo:
```
./publish.sh snapshot minor sonatype
```
Snapshot publishing must be enabled for the `com.workday.warp` namespace in the Central Publisher Portal.
`devSnapshot` releases can only be published locally.

### Prerequisites

The gatling plugin fails on newer JDKs (eg JDK 25). Use JDK 17, which matches the project's `sourceCompatibility`:
```
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
```

You'll need:
  - A Central Publisher Portal account with access to the `com.workday.warp` namespace, and a
    [user token](https://central.sonatype.org/publish/generate-portal-token/). The token username and password are
    generated values, not your login or the token's display name.
  - A [GPG signing key](https://central.sonatype.org/publish/requirements/gpg/) whose public key is published to a
    keyserver such as `keyserver.ubuntu.com` or `keys.openpgp.org`. Central rejects artifacts signed by expired keys
    or keys it can't find.

### Credentials

JReleaser reads credentials from environment variables, or from `~/.jreleaser/config.properties` using the same names:
```
JRELEASER_GPG_PUBLIC_KEY=<armored public key>
JRELEASER_GPG_SECRET_KEY=<armored secret key>
JRELEASER_GPG_PASSPHRASE=<key passphrase>
JRELEASER_MAVENCENTRAL_USERNAME=<token username>
JRELEASER_MAVENCENTRAL_PASSWORD=<token password>
JRELEASER_NEXUS2_USERNAME=<token username>
JRELEASER_NEXUS2_PASSWORD=<token password>
```
The `NEXUS2` values are used for snapshots, and are the same Central Portal token as the `MAVENCENTRAL` values.

For example, in your shell:
```
export JRELEASER_GPG_PUBLIC_KEY="$(gpg --armor --export <key id>)"
export JRELEASER_GPG_SECRET_KEY="$(gpg --armor --export-secret-keys <key id>)"
```

In `config.properties` each armored key must be on a single line, with a literal `\n` between lines of the key.
That file holds secrets in plain text, so make sure only you can read it (`chmod 600`).

### Release process

For final and candidate releases to sonatype, `publish.sh`:
  1. creates and pushes the repo tag for the release
  2. runs `publish` for all scala versions, which stages artifacts in each module's `build_<scala version>/staging-deploy` directory
  3. runs `jReleaserDeploy`, which signs the staged artifacts and uploads them to the Central Publisher Portal

Snapshots to sonatype follow the same steps without creating a repo tag. Snapshots are uploaded directly to the
snapshots repo, so they don't need to be published in the Central Publisher Portal UI.

To check your credentials and the staged artifacts without uploading anything, run a dry run after staging:
```
./gradlew :warp-core:publish
./gradlew :warp-core:jreleaserDeploy --dryrun
```

By default the upload uses `JRELEASER_MAVENCENTRAL_STAGE=upload`, which uploads the deployments but does not release
them. To finish the release, sign in to the Central Publisher Portal and go to Publish → Deployments. Wait for each
deployment (one per module and scala version) to reach `VALIDATED`, check its contents, then click Publish.
Published releases cannot be removed or overwritten. Artifacts usually appear on `repo1.maven.org` within about 30
minutes, and in search results within a few hours.

Release versions are inferred from repo tags reachable from the current commit (see [Versioning](#versioning)). If
release candidate tags were created on a branch that was later squash-merged, those tags won't be reachable from
master, so the next candidate version will collide with an existing tag.

## Scala Multiversion
We use [gradle-scala-multiversion-plugin](https://github.com/ADTRAN/gradle-scala-multiversion-plugin)
to cross-compile the project with different scala-lang major versions and publish artifacts with scala version suffixes.
The versions are defined in gradle.properties, however you can also override from the command line:
```
$ ./gradlew -PscalaVersions=2.11.8,2.12.6,2.13.5 test
```
This plugin works by repeatedly invoking the gradle task graph with each different scala version specified.
Without any version specified, gradle will use the defaultScalaVersion from gradle.properties. This means local IDE builds
will use just one scala version. If you need to run with all configured scala versions, pass the project property `allScalaVersions`
```
$ ./gradlew -PallScalaVersions test
```

We support Scala cross-compilation for 2.11, 2.12, and 2.13, with the only caveat being the `warp-core-gatling` submodule. This is due to Gatling's choice to only compile with one (usually the latest) Scala version.


## Versioning
We use the `nebula.release` plugin to determine versions.
https://github.com/nebula-plugins/nebula-release-plugin

Versions exist as git tags in the canonical fork. If you are publishing from your fork, you may need to periodically
sync the tags:
```
git fetch upstream --tags
git push origin --tags
```

There are 4 types of releases we support:
  - final
  - candidate (rc)
  - devSnapshot (includes some extra information in the version, including branch name and commit hash)
  - snapshot
  
Artifacts with type `snapshot` are published to the Central Portal snapshots repo, `devSnapshot` artifacts are only
published locally, and `final` and `candidate` artifacts are published to Maven Central.

Please use the included `publish.sh` script for publishing, as that script handles interaction between creating repo tags
and scala multiversion. We don't want to create multiple tags during a release process and incorrectly publish some artifacts
under the wrong version.


## Dependencies

To enforce repeatable builds while allowing developers to use the flexibility of dynamic dependency ranges, we use the
gradle's native dependency-locking mechanism. 

We create/update lock files as follows:
```
./gradlew resolveAndLockAll --write-locks
```

Note that you may need to run this task for other scala versions besides the project default scala version 

`./gradlew resolveAndLockAll --write-locks -PallScalaVersions`

Also note that this locks all configurations in one single build execution. If you have updated `versionInfo.gradle`, you probably need to recreate the lock files as well. If any configuration needs to be excluded/filtered, you can do so in the `resolveAndLockAll` step. Please see https://docs.gradle.org/6.2.1/userguide/dependency_locking.html#generating_and_updating_dependency_locks for more detailed usage.

Please avoid using global locks. We have noticed behavior where this can override the version of scala-library used by the
zinc compiler.


## Common Errors

```
~/code/warp-core(master*) » gradle clean unitTest --refresh-dependencies
* What went wrong:
A problem occurred evaluating root project 'warp-core'.
> com.google.common.util.concurrent.ExecutionError: java.lang.NoClassDefFoundError: org/gradle/api/artifacts/VersionConstraint

```

You probably need a newer version of gradle. The above error has been observed with gradle 4.2.1, however version 4.4 works.
The root cause appears to be a runtime incompatibility with one of the plugins.

```
$ docker-compose up -d
...
ERROR: for mysql  Cannot start service mysql: driver failed programming external connectivity on endpoint warpcore_mysql_1 (31cb1d98ed696bba0c9ef8cdee368186c52c15c2d0c0f69f1ffae0e7db406a3d): Error starting userland proxy: Bind for 0.0.0.0:3306 failed: port is already allocated
ERROR: Encountered errors while bringing up the project.
```

Change the MySQL port (or that of the offending service) in `.env`

## Authors

Note that this code has been ported from an internal repository and the public commit history does not accurately reflect authorship.
See `CONTRIBUTORS.md` for a full list of everyone who has contributed to this project.

