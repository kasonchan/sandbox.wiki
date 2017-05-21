sbt-scoverage is a plugin for SBT that integrates the scoverage code coverage library.

To use sbt-scoverage:
- We need to set sbt version to `0.13.13+` in `project/build.properties`. i.e. `sbt.version = 0.13.15`.
- We need to specify the usage of plugins in `project/plugins`. 
```
addSbtPlugin("org.scoverage" % "sbt-scoverage" % "1.5.0")
```
- We need to enable scoverage in `build.sbt`. 
```
coverageEnabled := true

coverageHighlighting := true
```
- We can generate a scoverage report manually by:
```
sbt coverageReport
```

References: 
- https://github.com/scoverage/scalac-scoverage-plugin 
- https://github.com/scoverage/sbt-scoverage