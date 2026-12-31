# Meow

A Java 21 project built with Gradle.

## Add source code

Place Java source files in:

```
src/main/java/
```

Use the standard Gradle project layout. Source files in this directory are compiled and packaged into the JAR.

## Build locally

Install a JDK 21 and Gradle 8.14.3 or newer, then run:

```bash
gradle clean build
```

The JAR is generated at:

```
build/libs/Meow-1.0.0.jar
```

## Automatic GitHub build

GitHub Actions runs the build on pushes to `main`, pull requests targeting `main`, and manual workflow dispatches. When Java source files are present, the workflow uploads the JAR as an artifact named **Meow-JAR**.
