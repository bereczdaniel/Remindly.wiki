# JUnit
JUnit is a simple framework to write repeatable tests. It is an instance of the xUnit architecture for unit testing frameworks.

## Setting up testing framework 
### Local tests with JUnit4 and Mockito to interact with Android dependencies
We needed to add the following lines to the build.gradle file dependencies section.
```gradle
dependencies {
    testCompile 'junit:junit:4.12'
    testCompile 'org.mockito:mockito-core:1.10.19'
}
```

TODO: Write the documentation for the unit tests