1. `cp -R sdk/build/docs/javadoc ../dialonce.github.io/android/`
2. `find . -type f -exec gsed -i 's/2.6.12/2.6.13/g' {} \;`
3. `ll sdk/build/outputs/aar/sdk-release.aar`
4. `./gradlew sdk:dependencies --configuration releaseCompileClasspath`