## build.gradle
we start in your build.gradle, where you add this as your repositories block
```
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        // forRepositories(fg.repository) // Uncomment when using ForgeGradle
        filter {
            includeGroup "maven.modrinth"
        }
    }
}
```
then, in dependencies block, you add this
```
dependencies {
    implementation "maven.modrinth:DfBoWxnI:5tyFcZan"
}
```
