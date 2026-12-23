# Overview

Micro library with [AWS regions](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html) for [Scala](https://www.scala-lang.org), [Scala.js](https://www.scala-js.org) and [Scala Native](https://scala-native.org), without depending on the AWS SDK.

- Provides [constants](introduction.md) for regions, and case-insensitive lookups of regions.
- Supports [validating](introduction.md) region codes, returning an error for unknown regions.
- Includes [circe](integrations/circe.md) codecs and [ciris](integrations/ciris.md) decoders for regions in separate modules.
- No dependencies in the core module, apart from the Scala standard library.

Documentation is kept up-to-date, currently documenting v@VERSION@ on Scala @SCALA_DOCS_VERSION@.

## Getting Started

To get started with [sbt](https://scala-sbt.org), add the following line to your `build.sbt` file.

```scala
libraryDependencies += "@ORGANIZATION@" %% "aws-regions" % "@VERSION@"
```

Published for Scala @SCALA_PUBLISH_VERSIONS@, Scala.js @SCALA_JS_MAJOR_MINOR_VERSION@ and Scala Native @SCALA_NATIVE_MAJOR_MINOR_VERSION@.

For changes between versions, please refer to the [release notes](https://github.com/vlovgr/aws-regions/releases).

For Scala.js or Scala Native, replace the `%%` with `%%%` above.

## Dependencies

Refer to the table below for dependencies and version support across modules.

| Module              | Dependencies                            | Scala                          |
| ------------------- | --------------------------------------- | ------------------------------ |
| `aws-regions`       | None                                    | Scala @SCALA_PUBLISH_VERSIONS@ |
| `aws-regions-circe` | `aws-regions` and circe @CIRCE_VERSION@ | Scala @SCALA_PUBLISH_VERSIONS@ |
| `aws-regions-ciris` | `aws-regions` and ciris @CIRIS_VERSION@ | Scala @SCALA_PUBLISH_VERSIONS@ |

For Scala.js and Scala Native version support, refer to the following table.

| Module              | Scala.js                                                                 | Scala Native                                                                     |
| ------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| `aws-regions`       | Scala.js @SCALA_JS_MAJOR_MINOR_VERSION@ (Scala @SCALA_PUBLISH_VERSIONS@) | Scala Native @SCALA_NATIVE_MAJOR_MINOR_VERSION@ (Scala @SCALA_PUBLISH_VERSIONS@) |
| `aws-regions-circe` | Scala.js @SCALA_JS_MAJOR_MINOR_VERSION@ (Scala @SCALA_PUBLISH_VERSIONS@) | Scala Native @SCALA_NATIVE_MAJOR_MINOR_VERSION@ (Scala @SCALA_PUBLISH_VERSIONS@) |
| `aws-regions-ciris` | Scala.js @SCALA_JS_MAJOR_MINOR_VERSION@ (Scala @SCALA_PUBLISH_VERSIONS@) | Scala Native @SCALA_NATIVE_MAJOR_MINOR_VERSION@ (Scala @SCALA_PUBLISH_VERSIONS@) |

## Compatibility

Backwards binary-compatibility for the library is guaranteed between minor and patch versions.

Version `@MAJOR_VERSION@.a.b` is backwards binary-compatible with `@MAJOR_VERSION@.c.d` for any `a.b > c.d`.

Note binary-compatibility is not guaranteed between milestone releases.

## Signatures

Stable release artifacts are signed with the [`CC7C 9F8E 02EA 19AE`](https://keys.openpgp.org/search?q=9406B8A2A0477A59A9B2A196CC7C9F8E02EA19AE) key.

## Snapshots

To use the latest snapshot release, add the following lines to your `build.sbt` file.

```scala
resolvers += Resolver.sonatypeCentralSnapshots

libraryDependencies += "@ORGANIZATION@" %% "aws-regions" % "@SNAPSHOT_VERSION@"
```

## Participation

Everyone is expected to follow the [Typelevel Code of Conduct](https://typelevel.org/code-of-conduct/) as described [here](https://github.com/vlovgr/aws-regions/blob/main/.github/CODE_OF_CONDUCT.md).

## License

The library is distributed under the [Apache License, Version 2.0](https://github.com/vlovgr/aws-regions/blob/main/license.txt).

Created by [Viktor Rudebeck](https://github.com/vlovgr) at [Magine Pro](https://github.com/maginepro) and independently maintained since 2026.
