## Swift Build Instructions for WALA Integration

You should have completed the steps in [[Getting Started]] before continuing.  The following lists how I got Swift-WALA integration working on my MacBook Pro; some steps, environment variables, folder structures, etc. may be different for you.  This is provided as a reference and example, not as instruction.

My initial state: WALA built and running in Eclipse Neon RCP
Working directory in this example is ~/WalaSwift
Working WALA build is at ~/WalaSwift/WALA

******Machine Profile:******
*  	macOS Sierra 10.12.5
* 	Xcode version 8.3.3 
* 	java: 1.8.0.131

Update ```~/.bash_profile```:
> \# CMake _
    PATH="/Applications/CMake.app/Contents/bin:${PATH}"
    export PATH
> \# WALA and Swift
> export WALA_HOME=\~/WalaSwift/WALA
> export SWIFT_WALA_HOME=\~/WalaSwift/swift-wala

```> mkdir swift-source```

```> cd swift-source```

```swift-source> git clone --branch wala https://github.com/uasys/swift/```

```cd swift```

```swift> utils/update-checkout --clone```

```swift> git checkout wala```

```swift> git branch  <confirm correct wala branch - it will revert to Master during this process>```

```swift> git pull    <confirm branch is up-to-date>```

```swift> utils/build-script -r -t ```

* Successful!  
* ~30-minute build on rMBP i7-4980HQ.
* You should see a ton of "CAstValue: 3.7" output near the end.
