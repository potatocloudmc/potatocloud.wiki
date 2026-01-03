### Maven
Add this to your `pom.xml`:

```xml
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>
	<dependency>
	    <groupId>com.github.potatocloudmc</groupId>
	    <artifactId>potatocloud</artifactId>
	    <version>1.4.1</version>
            <scope>provided</scope>
	</dependency>
    </dependencies>
```

### Gradle (KTS)
Add this to your `build.gradle.kts`:

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.potatocloudmc:potatocloud:1.4.1")
}
```

[![](https://jitpack.io/v/potatocloudmc/potatocloud.svg)](https://jitpack.io/#potatocloudmc/potatocloud)