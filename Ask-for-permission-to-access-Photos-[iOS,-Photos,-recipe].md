- `import Photos`
- request permission:
```swift
PHPhotoLibrary.requestAuthorization { (status: PHAuthorizationStatus) in
    
    switch status {
    case .authorized:
        // access photo from photo library
        break
    default:
        break
    }
}
```
- add key `NSPhotoLibraryUsageDescription` in `info.plist` file else get this error:
```
[access] This app has crashed because it attempted to access privacy-sensitive data without a usage description.  The app's Info.plist must contain an NSPhotoLibraryUsageDescription key with a string value explaining to the user how the app uses this data.
```

```xml
<key>NSPhotoLibraryUsageDescription</key>
	<string>RX Photos needs your permission</string>
```