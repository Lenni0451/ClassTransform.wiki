ClassTransform is available on [Maven Central](https://mvnrepository.com/artifact/net.lenni0451.classtransform) or my [Maven Server](https://maven.lenni0451.net/#/releases/net/lenni0451/classtransform).\
Only `org.ow2.asm:asm` is required as a dependency (It should be automatically added by your build system).

## Gradle
```groovy
repositories {
    mavenCentral()
    maven { //Not required if you use Maven Central
        name "lenni0451"
        url "https://maven.lenni0451.net/releases"
    }
}

dependencies {
    implementation "net.lenni0451.classtransform:core:X.X.X"
}
```

Or if you use Kotlin Gradle DSL:
```kotlin
repositories {
    mavenCentral()
    maven { //Not required if you use Maven Central
        name = "lenni0451"
        url = uri("https://maven.lenni0451.net/releases")
    }
}

dependencies {
    implementation("net.lenni0451.classtransform:core:X.X.X")
}
```

## Maven
```xml
<repositories>
    <repository> <!-- Not required if you use Maven Central -->
        <id>lenni0451-maven-releases</id>
        <name>lenni0451.net Maven Repository</name>
        <url>https://maven.lenni0451.net/releases</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>net.lenni0451.classtransform</groupId>
        <artifactId>core</artifactId>
        <version>X.X.X</version>
    </dependency>
</dependencies>
```

## Standalone
You can download the latest version from the [Maven Server](https://maven.lenni0451.net/#/releases/net/lenni0451/classtransform/core).\
Or for the latest development version from the [Jenkins Server](https://build.lenni0451.net/job/ClassTransform/). You probably only need the `core-X.X.X.jar` file.
