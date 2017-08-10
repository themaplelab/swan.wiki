## Swift Build Instructions for WALA Integration

You should have completed the steps in [[Getting Started]] before continuing.  The following lists how I got Swift-WALA integration working on my MacBook Pro; some steps, environment variables, folder structures, etc. may be different for you.  This is provided as a reference and example, not as instruction.

My initial state: WALA built and running in Eclipse Neon RCP
Working directory in this example is ~/WalaSwift
Working WALA build is at ~/WalaSwift/WALA

******Machine Profile:******
*  	macOS Sierra 10.12.5
* 	Xcode version 8.3.3 
* 	java: 1.8.0.131

### The Process

- Update your ```~/.bash_profile```:
    > \# CMake

    > PATH="/Applications/CMake.app/Contents/bin:${PATH}"

    > export PATH

    > \# WALA and Swift

    > export WALA_HOME=\~/WalaSwift/WALA

    > export SWIFT_WALA_HOME=\~/WalaSwift/swift-wala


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