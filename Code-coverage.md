# Code Coverage with JaCoCo
JaCoCo is a free code coverage library for Java, which has been created by the EclEmma team based on the lessons learned from using and integration existing libraries for many years.

## Setting up the environment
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