# ciris

The `aws-regions-ciris` module provides a [ciris](https://cir.is) configuration decoder for @:api(com.magine.aws.Region).

## Getting Started

To get started with [sbt](https://scala-sbt.org), add the following line to your `build.sbt` file.

```scala
libraryDependencies += "@ORGANIZATION@" %% "aws-regions-ciris" % "@VERSION@"
```

If you are using Scala.js or Scala Native, replace the `%%` with `%%%` above.

## Decoder

Import the decoder from `com.magine.aws.ciris` to load regions from configuration values. Decoding only accepts known regions, like `Region.valid`.

```scala mdoc:compile-only
import ciris.*
import com.magine.aws.Region
import com.magine.aws.ciris.*

val region: ConfigValue[Effect, Region] =
  env("AWS_REGION").as[Region]
```
