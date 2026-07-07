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
        filter {
            includeGroup "maven.modrinth"
        }
    }
}
```
then, in dependencies block, you add this
```
dependencies {
    //SilliestLib
    implementation "maven.modrinth:DfBoWxnI:5tyFcZan"
}
```
