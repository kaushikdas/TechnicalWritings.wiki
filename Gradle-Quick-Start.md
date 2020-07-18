### 1. Introduction
#### 1.1. Six Key Features of Gradle
1. **Build** File
2. Construction of a **Graph** of Tasks
3. **Execution** of Tasks
4. **Dependency** Management
5. Use of **Repositories**
6. **Self** Updating

##### 1.1.1. Build File
* Human and machine readable instruction file
* Partly declarative and partly programmatic
  * Uses DSL (**D**omain **S**pecific **L**anguage) to describe the build
  * Uses Groovy (or Kotlin) to specify lower level details of the build
* Default name: `build.gradle`

##### 1.1.2. **Graph** of Tasks
* Tasks: detailed build steps
* Gradle parses the build file and creates a **DAG** (**D**irected **A**cyclic **G**raph) of tasks

##### 1.1.3. Execution of Tasks
* Executes as per the order indicated by the DAG
  * Output of task = Input of the (next) task
  * Saves output of the each task
    * When we **rerun** the build _if the output of a task remains the same then there is no need to run the next task_ because its output will not change

##### 1.1.4. Dependency Management
* Dependencies to external Java code and libraries
* May have transitive dependencies
* Ensures that right version of the dependencies 

##### 1.1.5. Use of Repositories
* Repositories: Storehouse of external dependencies
  * On the Internet/with the enterprise/on the local machine

##### 1.1.6. Self Updating
* Automatically updates to newer version
* Auto-retrieval of newer versions of dependencies

### 2. Creating Java Project in IntelliJ (Community 2020.1) without using Gradle
* Create Java project to emulate a very basic Sensor Event
  1. File -> New -> Project
  2. Select Java
  3. Give a name GradleLab _GradleLab_NoGradle_
  4. Create a Package `lab.java.gradle.kaushik` under the created project

  Project Structure
  ```
  GradleLab_NoGradle
  ├── .idea
  ├── src
      └── lab.java.gradle.kaushik
          └── SensorEvent.java 
  ```
* This project is a simple Java project that does not use any external dependency
* Now let us introduce an external dependency (to Google GSON library) to convert this simple sensor event to a JSON string
  1. Create a directory `libs` under the root folder
  2. Download Google GSON library from Maven repository on the Internet and place the downloaded jar to `libs` directory
  3. **(Important)** Right click the `libs` folder in IntelliJ and select "Add as Library..."
  Project Structure
  ```
  GradleLab_NoGradle
  ├── .idea
  ├── libs
  │   └── gson-2.8.0.jar
  └── src
      └── lab.java.gradle.kaushik
          └── SensorEvent.java 
  ```
* With this done we can now use the GSON library in our Java project
  * We need to import some GSON specific code, ex.:
```java
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
```
[Ref. https://github.com/kaushikdas/InterestingCodes/tree/master/Java/GradleLab_NoGradle]

#### 2.1. Problems with this approach
* Need to manually find and download the jar
* Manage updates if the version of the GSON library changes

### 3. Java Plugin for Gradle
* Makes Gradle "Java aware"
* Defines a set of tasks for Java builds (many kinds of plugins available)
* Applying a plugin
  * Write `apply plugin: '<plugin name>'` in `build.gradle` — `apply plugin: 'java'`
* Main tasks added
  * Clean
  * Compile
  * Assemble
  * Test

### 4. Add Gradle to Simple Java Project (SensorEvent)
1. Create the Java as described [Section 2](#2-creating-java-project-in-intellij-community-20201-without-using-gradle)
2. Create a new file `build.gradle` under the root directory

   Project Structure
    ```
    GradleLab_GsonGradle
    ├── .gradle
    ├── .idea
    └── src
        └── lab.java.gradle.kaushik
            └── SensorEvent.java 
    ```
3. Apply Java plugin:
    ```groovy
    apply plugin: 'java'
    ```
4.  Add source code declaration to `build.gradle`
    ```groovy
    sourceSets {                   // Add source set 
       main {                      // For main
           java.srcDirs = ['src']  // Add directory containing source files...
                                   // ... add multiple dirs (if any) separated by commas 
       }
    }
    ```
5. Add external library dependency
    ```groovy
    dependencies {
        compile 'com.goole.code.gson:gson:2.8.6'    // compile config
                                                // '<co_name.artifact_name.artifact_version>
    }
    ```
6. Add repository declaration
   ```groovy
   repositories {
       mavenCentral()
   }
   ```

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