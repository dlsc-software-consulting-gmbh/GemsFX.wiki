### Version Compatibility

- **For Java 11**: The last version of GemsFX compatible with Java 11 is **2.6.0**.
- **For Java 17+**: Starting from version **2.6.6**, GemsFX requires Java 17 or later.

> While our project currently supports both Java 11 and Java 17, we recommend utilizing the latest version of the library. The newer releases have fixed known issues and introduced additional features.

### Installation
Add the GemsFX library to your project by including the following dependency in your build configuration.

### Using Maven

Depending on your JDK version, add the appropriate dependency to your `pom.xml`:

1. **For Java 17 and later**:
     ```xml
        <dependency>
            <groupId>com.dlsc.gemsfx</groupId>
            <artifactId>gemsfx</artifactId>
            <version>2.11.0</version>
        </dependency>
     ```
    [Get Latest Version](https://github.com/dlsc-software-consulting-gmbh/GemsFX#maven-dependency)

2. **For Java 11**:
   ```xml
   <dependency>
       <groupId>com.dlsc.gemsfx</groupId>
       <artifactId>gemsfx</artifactId>
       <version>2.6.0</version>
   </dependency>
   ```

### Using Gradle

Depending on your JDK version, add the appropriate dependency to your `build.gradle`:

1. **For Java 17 and later**:
   ```groovy
   implementation 'com.dlsc.gemsfx:gemsfx:2.11.0'
   ```
   [Get Latest Version](https://github.com/dlsc-software-consulting-gmbh/GemsFX#gradle-dependency)

2. **For Java 11**:
   ```groovy
    implementation 'com.dlsc.gemsfx:gemsfx:2.6.0'
    ```