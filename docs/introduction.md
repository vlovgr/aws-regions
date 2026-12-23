# Introduction

Use the constants in @:api(com.magine.aws.Region$) for known regions, or `Region.apply` with a region code. Region codes of known regions are case-insensitive.

```scala mdoc:to-string
import com.magine.aws.Region

Region.EU_WEST_1

Region("eu-west-1") == Region.EU_WEST_1

Region("EU-WEST-1") == Region.EU_WEST_1
```

Use `Region.valid` to only accept known regions, since `Region.apply` accepts any region code. Failures are returned as an @:api(com.magine.aws.InvalidRegion).

```scala mdoc:to-string
Region.valid("eu-west-1")

Region.valid("eu-west-4")
```

All known regions are available in `Region.values`, with `isGlobal` set for global regions.

```scala mdoc:to-string
Region.values.filter(_.isGlobal)
```
