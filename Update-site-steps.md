1. `cp -R ../sdk-android/sdk/build/docs/javadoc android/`
2. `cp -R ../sdk-ios/output/docs ios/jazzy`
3. `find . -type f -exec gsed -i 's/2.6.12/2.6.13/g' {} \;`
4. `ll sdk/build/outputs/aar/sdk-release.aar`
5. `./gradlew sdk:dependencies --configuration releaseCompileClasspath`