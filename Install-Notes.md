## Swift Build Instructions for WALA Integration

You should have completed the steps in [[Getting Started]] before continuing.  The following lists how I got Swift-WALA integration working on my MacBook Pro; some steps, environment variables, folder structures, etc. may be different for you.  This is provided as a reference and example, not as instruction.

My initial state: WALA built and running in Eclipse Neon RCP
Working directory in this example is ~/WalaSwift
Working WALA build is at ~/WalaSwift/WALA

******Machine Profile:******
*  	macOS Sierra 10.12.6
* 	java: 1.8.0.131 64-bit

### The Process

- Update your ```~/.bash_profile``` or ```/etc/environment```:
    > \# CMake

    > PATH="/Applications/CMake.app/Contents/bin:${PATH}"

    > export PATH

    > \# WALA and Swift

    > export WALA_HOME=\~/WalaSwift/WALA

    > export SWIFT_WALA_HOME=\~/WalaSwift/swift-wala

    > export SWIFT_WALA_OUTPUT=\~/WalaSwift/outputs

- ```source``` your updated file

- [Mac] Download Xcode Beta 4 (as of 11 Aug 2017; check the [Apple Swift Readme](https://github.com/apple/swift) to see if the requirement has changed)
    * [Direct Link to Xcode Beta 4 download](https://developer.apple.com/services-account/download?path=/Developer_Tools/Xcode_9_beta_5/Xcode_9_beta_5.xip) since the Developer Portal now shows Beta 5
    * **Note**: Xcode Beta 5 uses a different version of llvm which is currently incompatible with this build process and should not be used until Apple indicates to do so.

- Install Xcode Beta 4 to your /Applications folder

- Switch your Xcode environment to Xcode Beta 4
    * ```sudo xcode-select --switch /Applications/Xcode-beta.app/```

- Confirm that you have the correct tools after switching
    * ```clang --version```
        * Xcode 8.x.x shows "Apple LLVM version 8.1.0 (clang-802.0.42)" at the time of this writing
        * Xcode 9b4 shows "Apple LLVM version 9.0.0 (clang-900.0.31)" at the time of this writing
        * Note: Xcode 9b5 is using Apple LLVM Version 9.0.0 (clang-900.0.34.1) and will error out on the build.

- [Ubuntu] Run the big ```sudo apt-get``` command from the Apple Swift Readme documentation.

- Create swift-source directory: 
    * ```> mkdir swift-source```

- Move into the swift-source directory: 
    * ```> cd swift-source```

- Clone the wala branch of the uasys/swift repo: 
    * ```swift-source> git clone -b wala https://github.com/uasys/swift/```

- Move into the swift directory: 
    * ```cd swift```

- Checkout requirements for build: 
    * ```swift> utils/update-checkout --clone```

- Confirm you are on the wala branch - it will revert to master during this process.  
    * ```swift> git branch```
    * ```swift> git checkout wala```

- Now run the build script with tests: 
    * ```swift> utils/build-script -r -t ```
        * ~30-minute build on rMBP i7-4980HQ.
        * If integration worked, you should see a ton of "CAstValue: 3.7" output near the end.

-  Success!