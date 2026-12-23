# circe

The `aws-regions-circe` module provides [circe](https://circe.github.io/circe) codecs for @:api(com.magine.aws.Region).

## Getting Started

To get started with [sbt](https://scala-sbt.org), add the following line to your `build.sbt` file.

```scala
libraryDependencies += "@ORGANIZATION@" %% "aws-regions-circe" % "@VERSION@"
```

If you are using Scala.js or Scala Native, replace the `%%` with `%%%` above.

## Codecs

Import the codecs from `com.magine.aws.circe` to decode and encode regions as JSON strings. Decoding only accepts known regions, like `Region.valid`.

```scala mdoc:to-string
import com.magine.aws.Region
import com.magine.aws.circe.*
import io.circe.Json
import io.circe.syntax.*

Json.fromString("eu-west-1").as[Region]

Json.fromString("eu-west-4").as[Region]

Region.EU_WEST_1.asJson
```
