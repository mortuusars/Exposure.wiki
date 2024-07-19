### Depending on Exposure:

You can automatically download Exposure for your mod project using Gradle.  
Add the following to your build script (`build.gradle`):  

## Repositories
```gradle
repositories {
  maven {
    name = "Mortuusars Github Maven"
    url = "https://raw.githubusercontent.com/mortuusars/resources/main/maven/"
  }
}
```

## Dependency
```gradle
dependencies {
  /* other minecraft dependencies are here */

  modImplementation("io.github.mortuusars.exposure:exposure-<platform>:<exposure_version>")
}
```
If you're using multiplatform setup (like does Exposure), you'll need to add the dependencies for all platforms.

`<platform>` - common / forge / fabric
<br>
`<exposure_version>` - available versions can be seen on CurseForge/Modrinth (starting from 1.7.3)