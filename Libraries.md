By the moment only Android libraries are available:
- [Android](https://github.com/rotorlab/database-kotlin)
```groovy
// gradle
def rotor_version =  "0.1.0"
dependencies {
    implementation ("com.rotor:core:$rotor_version@aar") {
        transitive = true
    }
    implementation ("com.rotor:database:$rotor_version@aar") {
        transitive = true
    }
}
```
