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
* This project is a simple Java project that does not use any external dependency - it just prints the `SensorEvent` object using its `toString` method:
  ```java
    ...
    @Override
    public String toString() {
        return "SensorEvent{" +
                "id='" + id + '\'' +
                ", capability='" + capability + '\'' +
                ", value='" + value + '\'' +
                '}';
    }

    public static void main(String[] args) {
        SensorEvent sensorEvent = new SensorEvent();
        sensorEvent.setId("100-101-102-103");
        sensorEvent.setCapability("motionSensor");
        sensorEvent.setValue("active");

        System.out.println(sensorEvent.toString());
    }
  ```
* Now let us introduce an external dependency (to Google GSON library) to convert this simple sensor event to a JSON string
  1. Create a directory `libs` under the root folder
  2. Download Google GSON library from Maven repository on the Internet and place the downloaded jar to `libs` directory
      > **(Important)** Right click the added jar under `libs` folder in IntelliJ and select "Add as Library..."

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
...
    public static void main(String[] args) {
        ...
        System.out.println(sensorEvent.toString());

        Gson json = new GsonBuilder().create();
        String jsonEventString = json.toJson(sensorEvent);
        System.out.println(jsonEventString);
    }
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

#### 3.1. Add Gradle to Simple Java Project (SensorEvent)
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
   This steps enables the simple project with gradle. To verify, we can go to Terminal in IntelliJ (or open command prompt and go to this project root path) and run below command and see that it shows various steps under the build task (notice `Task :compileJava NO-SOURCE` indicating there are no sources added to compile yet:
   ```cmd
   ❯ gradle build --console plain
   > Task :compileJava NO-SOURCE
   > Task :processResources NO-SOURCE
   > Task :classes UP-TO-DATE
   > Task :jar UP-TO-DATE
   > Task :assemble UP-TO-DATE
   > Task :compileTestJava NO-SOURCE
   > Task :processTestResources NO-SOURCE
   > Task :testClasses UP-TO-DATE
   > Task :test NO-SOURCE
   > Task :check UP-TO-DATE
   > Task :build UP-TO-DATE

   BUILD SUCCESSFUL in 1s
   1 actionable task: 1 up-to-date
   ❯ 

   ```
   In older version of gradle we could just run `gradle build` to get the output like above. But with new gradle version (my version is 6.4.1) it gives very short output:
   ```cmd
   ❯ gradle build

   BUILD SUCCESSFUL in 1s
   1 actionable task: 1 up-to-date
   <-------------> 0% WAITING
   ❯ 
   ```
4.  Add source code declaration to `build.gradle`
    ```groovy
    sourceSets {                   // Add source set 
       main {                      // For main Java code (and not Test code, we don't have any yet)
           java.srcDirs = ['src']  // Add directory containing source files...
                                   // ... add multiple dirs (if any) separated by commas 
       }
    }
    ```
5. Add external library dependency
    ```groovy
    dependencies {
        compile 'com.google.code.gson:gson:2.8.6' // compile config
                                                  // '<co_name.artifact_name.artifact_version>
    }
    ```
    > This `compile` configuration for dependencies is deprecated now (with my gradle version 5.4.1) and instead `implementation` is the recommended configuration. The `compile` configuration adds the dependecies as shown below with the command `gradle dependencies`.

   ```cmd
   ❯ gradle dependencies

   > Task :dependencies

   ------------------------------------------------------------
   Root project
   ------------------------------------------------------------

   annotationProcessor - Annotation processors and their dependencies for source set 'main'.
   No dependencies

   apiElements - API elements for main. (n)
   No dependencies

   archives - Configuration for archive artifacts. (n)
   No dependencies

   compileClasspath - Compile classpath for source set 'main'.
   \--- com.google.code.gson:gson:2.8.6

   compileOnly - Compile only dependencies for source set 'main'. (n)
   No dependencies

   default - Configuration for default artifacts. (n)
   No dependencies

   implementation - Implementation only dependencies for source set 'main'. (n)
   No dependencies

   runtimeClasspath - Runtime classpath of source set 'main'.
   \--- com.google.code.gson:gson:2.8.6

   runtimeElements - Elements of runtime for main. (n)
   No dependencies

   runtimeOnly - Runtime only dependencies for source set 'main'. (n)
   No dependencies

   testAnnotationProcessor - Annotation processors and their dependencies for source set 'test'.
   No dependencies

   testCompileClasspath - Compile classpath for source set 'test'.
   \--- com.google.code.gson:gson:2.8.6

   testCompileOnly - Compile only dependencies for source set 'test'. (n)
   No dependencies

   testImplementation - Implementation only dependencies for source set 'test'. (n)
   No dependencies

   testRuntimeClasspath - Runtime classpath of source set 'test'.
   \--- com.google.code.gson:gson:2.8.6

   testRuntimeOnly - Runtime only dependencies for source set 'test'. (n)
   No dependencies

   A web-based, searchable dependency report is available by adding the --scan option.

   Deprecated Gradle features were used in this build, making it incompatible with Gradle 7.0.
   Use '--warning-mode all' to show the individual deprecation warnings.
   See https://docs.gradle.org/6.4.1/userguide/command_line_interface.html#sec:command_line_warnings

   BUILD SUCCESSFUL in 1s
   1 actionable task: 1 executed
   ❯
   ```
    
6. Add repository declaration
   ```groovy
   repositories {
       mavenCentral()
   }
   ```

    > With this we can run the command `gradle build` to build our project (and create `build\libs\GradleLab_GsonGradle.jar`) but when we try to do "Run SensorEvent.Main()" by right clicking on the `SensorEvent.java` file inside IntelliJ it fails to execute. We need to follow below steps to run the project (**from terminal** using `gradle run`).

7. Add `java` plugin in the `build.gradle` (which applies the `java` and `distribution` plugins _implicitly_ so we may even retain that - no problem)
   ```groovy
   apply plugin: 'java'
   apply plugin: 'application'    // This provides 'run' task
   ```
8. Specify the main class name for the jar in the `build.gradle` &mdash; this comes with `application` plugin
   ```groovy
   mainClassName = 'lab.java.gradle.kaushik.SensorEvent'
   ```
9. Build and run the project from Terminal:
   ```cmd
   ❯ gradle clean

   Deprecated Gradle features were used in this build, making it incompatible with Gradle 7.0.
   Use '--warning-mode all' to show the individual deprecation warnings.
   See https://docs.gradle.org/6.4.1/userguide/command_line_interface.html#sec:command_line_warnings

   BUILD SUCCESSFUL in 1s
   1 actionable task: 1 executed
   ❯ gradle build
   ...
   BUILD SUCCESSFUL in 1s
   5 actionable tasks: 5 executed
   ❯ gradle run

   > Task :run
   SensorEvent{id='100-101-102-103', capability='motionSensor', value='active'}
   {"id":"100-101-102-103","capability":"motionSensor","value":"active"}

   ...
   BUILD SUCCESSFUL in 1s
   2 actionable tasks: 1 executed, 1 up-to-date
   ❯ 
   ```
    > * In IntelliJ it will still show error
    > * The GSON jar will be downloaded to `~\.gradle\caches\modules-2\files-2.1\com.google.code.gson\`

### 4. Creating Gradle Project in IntelliJ (Community 2020.1)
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

#### 4.1. Using SLF4J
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
```cmd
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
```cmd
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

#### 4.2. Creating Executable JAR
Add below code to `build.gradle` to modify the `jar` task to create an executable JAR to add `Main-Class` attribute to the manifest file:
```groovy
jar {
    manifest {
        attributes "Main-Class": "kaushikd.java.exps.GaussianRandom"
    }
}
```
But this will generate an executable JAR without an dependencies. Therefore, if we run the executable jar we shall get error. For example, if we are using slf4j we shall get below error:
```cmd
❯ java -jar D:\GitHub\InterestingCodes\Java\Gradle\build\libs\GradleExps-1.0-SNAPSHOT.jar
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

#### 4.3. Creating Uber JAR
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
```cmd
❯ jar tf D:\GitHub\InterestingCodes\Java\Gradle\build\libs\GradleExps-1.0-SNAPSHOT.jar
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

### 5. A Super Crash Course on Groovy
- Groovy is also a JVM language that gets compiled to byte code

#### 5.1. Groovy on IntelliJ
- Go to Tools -> Groovy Console
```groovy
// We can also write...
// ...   System.out.println("Hello world");
// ... but that is not required
// ... 1. System.out is automatically available
// ... 2. No need of ; at the end no
// ... 3. Even () is not needed for a method call with 1 arg
println "Hello world!"
```
- Using classes

Code
```groovy
class DemoClass {
    void doSomework(Closure closure) {
        /*
        closure can be considered as piece of code being passed
        (similar to Java lambda) we we can invoke that code as below
         */
        closure.call()
    }
}

obj = new DemoClass()  // again no need of any ending ;

/* Now we invoke doSomework using obj.doSomework method by passing
   some piece of code inside {} */
obj.doSomework {
    println new Date() // no need to import anything to use Date
}
```
Output
```cmd
Fri Jul 24 20:52:05 IST 202
```
### 6. Gradle Project Object Model
- Project Object Model
  - A Java object built by Gradle
  - Represents different _things_ in our project
  - Used by Gradle to build projects
  - Not a static model: _Accessible to developers for modfication_
  - Project object
    - 1-to-1 mapped to a `build.gradle`
    - `project`: corresponding object reference
  - Task object
    - Project is a collection of tasks (compile, create jar file etc.)
    - Task is a collection of (smaller) actions performed by gradle
      - _Usually_ 1-to-1 mapping between task and action
      - We can list the tasks for a project
### 6. Gradle Project Object Model
- Project Object Model
  - A Java object built by Gradle
  - Represents different _things_ in our project
  - Used by Gradle to build projects
  - Not a static model: _Accessible to developers for modfication_
  - Project object
    - 1-to-1 mapped to a `build.gradle`
    - `project`: corresponding object reference
  - Task object
    - Project is a collection of tasks (compile, create jar file etc.)
    - Task is a collection of (smaller) actions performed by gradle
      - _Usually_ 1-to-1 mapping between task and action
      - We can list the tasks for a project
#### 6.1. `project` object in `build.gradle
```groovy
project.depedencies {  // depedencies ≡ project.depedencies

}

project.buildDir = "..." // this will change the build directory...
                         // ...from the default value of build folder
                         // ...under the project root
```
List of attaributes under `project` object can be found by typing the command `gradle properties` in the terminal. More details can be found at Gradle official documentation website.
#### 6.2. `task` object
- `gradle tasks`
  - Shows all the tasks available
  - Tasks are grouped logically into different categories

### 7. Dependency Mangement
- `gradle dependencies`: Shows all dependencies of a project
  - `gradle dependencies --configuration compile`: Shows dependencies for a requested configuration (`compile` in this case)
  - Shows trasitive dependencies
  ``` cmd
  \--- org.apache.logging.log4j:log4j-slf4j-impl:2.13.3
   +--- org.slf4j:slf4j-api:1.7.25
   +--- org.apache.logging.log4j:log4j-api:2.13.3
   \--- org.apache.logging.log4j:log4j-core:2.13.3
        \--- org.apache.logging.log4j:log4j-api:2.13.3
  ```
  - Gradle automatically resolves conflicting depedencies w.r.t. versions of libraries requied by different dependencies (say, by upgrading dependency of one to a higher version as included by another depedency)
- HTML report for dependency
  - Requires another plugin `project-report` in `build.gradle` 
  ```groovy
  apply plugin: 'project-report'
  ```
  - Run gradle command `gradle htmlDependencyReport`
    - This is generate an HTML report under a specific path as indicated in its execution output

#### 7.1. Creating a library module
- WIP