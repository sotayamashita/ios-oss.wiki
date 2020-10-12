## `bin/carthage.sh: line 46: 34242 Segmentation fault: 11  carthage update --platform iOS`

- https://github.com/Carthage/Carthage/issues/2760




## `make bootstrap` fails.

### Environments
- Xcode 12.0.1

### Reference
- https://github.com/Carthage/Carthage/issues/3019
- https://github.com/Alamofire/Alamofire/issues/3304
- https://github.com/Carthage/Carthage/issues/3019

### Error log
```txt
$ make bootstrap
(snip)
*** Building scheme "Alamofire iOS" in Alamofire.xcworkspace
Build Failed
	Task failed with exit code 1:
	/usr/bin/xcrun lipo -create /Users/sotayamashita/Library/Caches/org.carthage.CarthageKit/DerivedData/12.0.1_12A7300/Alamofire/5.2.2/Build/Intermediates.noindex/ArchiveIntermediates/Alamofire\ iOS/IntermediateBuildFilesPath/UninstalledProducts/iphoneos/Alamofire.framework/Alamofire /Users/sotayamashita/Library/Caches/org.carthage.CarthageKit/DerivedData/12.0.1_12A7300/Alamofire/5.2.2/Build/Products/Release-iphonesimulator/Alamofire.framework/Alamofire -output /Users/sotayamashita/Documents/workspace/ios-oss/Carthage/Build/iOS/Alamofire.framework/Alamofire

This usually indicates that project itself failed to compile. Please check the xcodebuild log for more details: /var/folders/qs/gdz0b0x50r32xk12dbjytg_c0000gn/T/carthage-xcodebuild.a7k0ui.log
make: *** [carthage-bootstrap] Error 1
```