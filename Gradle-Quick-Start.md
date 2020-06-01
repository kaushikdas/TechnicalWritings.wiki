### Introduction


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
2. Add Gradle dependency (without this the project will show error):
```groovy
dependencies {
    ...
    compile group: 'org.slf4j', name: 'slf4j-api', version: '1.7.30'
    ...
}
```
and do "Load Gradle Changes" to apply the dependency change (this will add `Gradle:org.slf4j-api:1.7.30` to External Libraries).
3. This dependency will just allow to use slf4j
```java
    ...
    Logger logger = LoggerFactory.getLogger(GaussianRandom.class);
    ...
    logger.info("GaussianRandom");
```
but no logs will come because and we will get below warnings:
```shell
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
```
SLF4J's plug-in mechanism looks for the `StaticLoggerBinder` class and ends up with a no operation implementation that discards all log messages. Just to avoid the above warnings we can add below dependency to `build.gradle` to bind slf4j to slf4j-nop [http://www.slf4j.org/manual.html] (note that we will still not get any logs)
```groovy
    compile group: 'org.slf4j', name: 'slf4j-nop', version: '1.7.30'
```
4. To get logs using `logback-classic` as underlying logger we can use below dependency to `build.gradle` :
```groovy
compile group: 'ch.qos.logback', name: 'logback-classic', version: '1.2.3'
```
**Using log4j2**


5. (Remove any previously added dependency for `logback-classic` or `slf4j-nop` and) Add below dependency to `build.gradle` to bind slf4j to log4j2:
```groovy
compile group: 'org.apache.logging.log4j', name: 'log4j-slf4j-impl', version: '2.13.3'
```
6. Add log4j2 configuration properties file under `src/main/resources`. A sample `log4j2.properties` file is shown as below:
```shell
status = error
name = PropertiesConfig

filters = threshold

filter.threshold.type = ThresholdFilter
filter.threshold.level = debug

appenders = console

appender.console.type = Console
appender.console.name = STDOUT
appender.console.layout.type = PatternLayout
appender.console.layout.pattern = %d{yyyy-MM-dd HH:mm:ss} %-5p %c{1}:%L - %m%n

rootLogger.level = debug
rootLogger.appenderRefs = stdout
rootLogger.appenderRef.stdout.ref = STDOUT
```
With these changes we should see the logs to appear.

### Creating Executable JAR
Add below code to `build.gradle` to modify the `jar` task to create an executable JAR to add `Main-Class` attribute to the manifest file:
```groovy
jar {
    manifest {
        attributes "Main-Class": "kaushikd.java.exps.GaussianRandom"
    }
}
```
But this will generate an executable JAR without an dependencies. Therefore, if we run the executable jar we shall get error. For example, if we are using slf4j we shall get below error:
```shell
>java -jar D:\GitHub\InterestingCodes\Java\Gradle\build\libs\GradleExps-1.0-SNAPSHOT.jar
Exception in thread "main" java.lang.NoClassDefFoundError: org/slf4j/LoggerFactory
        at kaushikd.java.exps.GaussianRandom.main(GaussianRandom.java:8)
Caused by: java.lang.ClassNotFoundException: org.slf4j.LoggerFactory
        at java.net.URLClassLoader.findClass(URLClassLoader.java:382)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:424)
        at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:349)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:357)
        ... 1 more
```
To solve this problem we need to create a Uber JAR that will also include its dependencies.

### Creating Uber JAR
Modify `jar` task in `build.gradle` to include below code that will ensure that dependencies are also included in the created JAR:
```groovy
jar {
    manifest {
        attributes "Main-Class": "kaushikd.java.exps.GaussianRandom"
    }

    from {
        configurations.compile.collect { it.isDirectory() ? it : zipTree(it) }
    }
}
```
Now if we see the JAR content, we shall see that the JAR now includes all required dependencies:
```shell
>jar tf D:\GitHub\InterestingCodes\Java\Gradle\build\libs\GradleExps-1.0-SNAPSHOT.jar
META-INF/
META-INF/MANIFEST.MF
kaushikd/
kaushikd/java/
kaushikd/java/exps/
kaushikd/java/exps/GaussianRandom.class
log4j2.properties
META-INF/DEPENDENCIES
META-INF/LICENSE
META-INF/NOTICE
META-INF/maven/
META-INF/maven/org.apache.logging.log4j/
META-INF/maven/org.apache.logging.log4j/log4j-slf4j-impl/
META-INF/maven/org.apache.logging.log4j/log4j-slf4j-impl/pom.properties
META-INF/maven/org.apache.logging.log4j/log4j-slf4j-impl/pom.xml
org/
org/apache/
org/apache/logging/
org/apache/logging/slf4j/
...
```
and we should be able to run the JAR.