# Contributing to SWAN

## IDE setup

1. Follow the instructions in the Readme.
2. Open up `swan/` in IntelliJ IDEA. 
3. Select `Import Module from Gradle` - This should appear in the bottom left corner of your IDE.
4. Select `Use auto-import`, "Use Gradle 'wrapper' task configuration`, and the Gradle JVM should be `Use Project JDK`. Press OK.

**Note:** If you change any C++ code, the IDE will not rebuild the shared library as it does not recognize C++ source. You will have to manually rebuild using `./gradlew assemble`.

### (Optional) CLion IDE or Qt Creator
1. Open `swan/ca.maple.swan.translator/` in CLion.
2. Change the paths in `swan/ca.maple.swan.translator/CMakeLists.txt` under the comment `# CHANGE THESE` to those you set in `gradle.properties`.

I recommend using Qt Creator instead of CLion (at least on macOS) as CLion tends to be very resource heavy when indexing, unlike Qt Creator.

When you change the C++ code, in any IDE, you must recompile it using `./gradlew assemble` in order for SWAN to use the updated shared library. If you are just want to see if the translator builds in CLion, you can use the build `swiftWala` command.


### iOS/macOS app debugging
Since SWAN is meant to be invoked from the shim for these, you will need to run the shim, look for the args in the terminal output, and then copy those args to an IntelliJ run config.