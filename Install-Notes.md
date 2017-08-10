[Initial state: WALA built and running in Eclipse Neon RCP]
[Working directory in this example is ~/WalaSwift]
[Working WALA is at ~/WalaSwift/WALA]

******Machine Profile:******
*  	macOS Sierra 10.12.5
* 	Xcode version 8.3.3 
* 	CMake: 3.9.0
* 	ninja: 1.7.2
* 	clang: 8.1.0.8020042
* 	clang++: 8.1.0.8020042
* 	SWIG: 3.0.12
* 	java: 1.8.0.131

```> git clone swift-wala``` [https://github.com/uasys/swift-wala]
* swift-wala is a private repo
* Import swift-wala into Eclipse

Updated ```~/.bash_profile```:
> \# CMake

> PATH="/Applications/CMake.app/Contents/bin:${PATH}"

> export PATH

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
