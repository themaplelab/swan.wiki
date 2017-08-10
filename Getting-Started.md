## Getting Started

This will outline the steps to getting started on Swift-WALA.

### Build WALA

See the WALA [Getting Started](https://github.com/wala/WALA/wiki/Getting-Started) guide to install WALA.  If these instructions are giving you issues, below are the steps I followed to get WALA working on macOS 10.12.6 (MacBook Pro) and Windows 10 (Surface Pro 4, MacBook Pro Boot Camp).  [Last Updated: Aug 2017]

- You may need Maven if you don't already have it installed.  On Mac, you can check with ```mvn -version```.  If you don't have it, ```brew install maven``` (see [Homebrew](https://brew.sh/) for install information if you don't have brew installed).

- Install Eclipse Neon for RCP and RAP Developers and from the [Packages Page](http://www.eclipse.org/downloads/packages/release/Neon/3).  
    - WALA is now Oxygen-compliant, but I had more issues with Oxygen so I stuck with Neon for the time being.
    - Make sure that you download the correct 32- or 64-bit version based on the Java version you have, not the architecture you are running on.  If you're not sure, open a Terminal or Command Prompt and check ```java -d32 -version``` and ```java -d64 -version```.  If you are running 32 or 64-bit Java, it will tell you for -d32 or -d64, and give you an Error if it does not support that JVM.

- Install JavaScript Developer Tools (JSDT) in Eclipse by going into the Help Menu and opening the Eclipse Marketplace (or Install New Software) and searching for it.  Sometimes, you will find it bundled in a larger package like "Web Developer Tools" that isn't named "JavaScript Developer Tools" but contains it.

## Working with Swift-WALA

This assumes that you have successfully built IBM/WALA, the uasys/swift "wala" branch, and uasys/swift-wala as per instructions and have successfully compiled and tested them.