{%
  laika.firstHeaderAsTitle = false
  laika.template = "/helium/templates/landing.template.html"
%}

[![GitHub Actions](https://img.shields.io/github/actions/workflow/status/vlovgr/aws-regions/ci.yml?branch=main)](https://github.com/vlovgr/aws-regions/actions)
[![Version](https://img.shields.io/maven-central/v/com.magine/aws-regions_3?label=version&color=orange)](https://index.scala-lang.org/vlovgr/aws-regions)

Scala micro library for [AWS regions](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html), without depending on the AWS SDK.

Project is under active development. Feedback and contributions welcome.

### Getting Started

To get started with [sbt](https://scala-sbt.org), add the following line to your `build.sbt` file.

```scala
libraryDependencies += "@ORGANIZATION@" %% "aws-regions" % "@VERSION@"
```

Published for Scala @SCALA_PUBLISH_VERSIONS@, [Scala.js](https://www.scala-js.org) @SCALA_JS_MAJOR_MINOR_VERSION@ and [Scala Native](https://scala-native.org) @SCALA_NATIVE_MAJOR_MINOR_VERSION@.

For changes between versions, please refer to the [release notes](https://github.com/vlovgr/aws-regions/releases).
