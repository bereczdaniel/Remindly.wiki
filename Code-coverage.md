# Code Coverage with JaCoCo
JaCoCo is a free code coverage library for Java, which has been created by the EclEmma team based on the lessons learned from using and integration existing libraries for many years.

## Setting up the environment
### build.gradle
First task is to enable the coverage tests for both of the test types.

```gradle
android {
   buildTypes {
//for instrumental tests
      debug {
            testCoverageEnabled true
      }
   }
// for local unit tests
   testOptions {
        unitTests.all {
            jacoco {
                includeNoLocationClasses = true
            }
        }
    }
}
```

### jacoco.gradle
Applying the JaCoCo plugin for the Project
```gradle
apply plugin: 'jacoco'

jacoco {
    toolVersion = "0.7.9"
}
```
For the unit tests we had to write a task called jacocoTestReport, that collects the resources.

The covarege test can be generated with the following command:
```bash
./gradlew clean createDebugCoverageReport jacocoTestReport
```
It is available in html format:
```bash
Remindly/app/build/reports/jacoco/jacocoTestResult/html/index.html
```