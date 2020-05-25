### Creating Gradle Project in IntelliJ (Community 2020.1)
1. File -> New -> Project
2. Select Gradle and Java (under "Additional Libraries and Frameworks:")
3. (Optional Select Project SDK (1.8 - java version)
4. Next
5. Give Name and Location
6. (Optional) Change Artifact Coordinates
7. Click Finish

Sample `build.gradle` for a Gradle project created using above steps:

```groovy
plugins {
    id 'java'
}

group 'kaushikd.gradleexps'
version '1.0-SNAPSHOT'

repositories {
    mavenCentral()
}

dependencies {
    testCompile group: 'junit', name: 'junit', version: '4.12'
}
```

### Using SLF4J
1. Add imports:
```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
```
2. Add Gradle dependency:
```groovy
dependencies {
    ...
    compile group: 'org.slf4j', name: 'slf4j-api', version: '1.7.30'
    ...
}
```
and do "Load Gradle Changes" to apply the dependency change (this will add `Gradle:org.slf4j-api:1.7.30` to External Libraries).

This dependency will just allow to use slf4j but no logs will come because 