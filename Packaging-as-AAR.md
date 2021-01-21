## Dependencies

Be sure to have the following build tools installed before proceeding:

- [Gradle](https://gradle.org/install/)

## Clone the repository

```bash
git clone https://github.com/idpass/idpass-lite-java.git
```

## Package the project as AAR

```bash
cd android
./gradlew build
```

The build output can be found at `android/aar/build/outputs/aar/idpass-lite-java-android-0.1.aar`. Include this in the project to use it.
