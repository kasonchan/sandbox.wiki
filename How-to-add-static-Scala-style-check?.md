Steps to use Scalastyle - SBT plugin:
- We need to add the plugin to `project/plugins.sbt`:
```
resolvers += "sonatype-releases" at "https://oss.sonatype.org/content/repositories/releases/"

addSbtPlugin("org.scalastyle" %% "scalastyle-sbt-plugin" % "0.8.0")
```
- We can generate the template scalastyle config file by
```
sbt scalastyleGenerateConfig
```
- We can initialize a style check by
```
sbt scalastyleGenerateConfig
```
- We can add the following to `build.sbt` to ensure check the style before compiling. Note that this makes the compile task dependent on the scalastyle task, and the scalastyle task executes first. This can cause problems because if the code doesn’t compile, you’ll get the scalastyle errors messages, not the scalac ones.
```
lazy val compileScalastyle = taskKey[Unit]("compileScalastyle")

compileScalastyle := org.scalastyle.sbt.ScalastylePlugin.scalastyle
  .in(Compile)
  .toTask("")
  .value

(compile in Compile) <<= (compile in Compile) dependsOn compileScalastyle
```

References:
- http://www.scalastyle.org/sbt.html