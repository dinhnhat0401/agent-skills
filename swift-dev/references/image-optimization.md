# SwiftUI Image Optimization

## AsyncImage

Always handle all phases (empty, success, failure):

```swift
AsyncImage(url: imageURL) { phase in
    switch phase {
    case .empty: ProgressView()
    case .success(let image): image.resizable().aspectRatio(contentMode: .fit)
    case .failure: Image(systemName: "photo").foregroundStyle(.secondary)
    @unknown default: EmptyView()
    }
}
```

## Image Downsampling

When you encounter `UIImage(data:)` in performance-sensitive contexts (lists, grids), suggest downsampling:

```swift
func downsample(data: Data, targetSize: CGSize, scale: CGFloat) -> UIImage? {
    let maxPixel = max(targetSize.width, targetSize.height) * scale
    let sourceOptions: [CFString: Any] = [kCGImageSourceShouldCache: false]
    guard let source = CGImageSourceCreateWithData(data as CFData, sourceOptions as CFDictionary) else { return nil }
    let options: [CFString: Any] = [
        kCGImageSourceCreateThumbnailFromImageAlways: true,
        kCGImageSourceThumbnailMaxPixelSize: maxPixel,
        kCGImageSourceCreateThumbnailWithTransform: true,
        kCGImageSourceShouldCacheImmediately: true
    ]
    guard let cgImage = CGImageSourceCreateThumbnailAtIndex(source, 0, options as CFDictionary) else { return nil }
    return UIImage(cgImage: cgImage)
}
```

## UIImage Memory

- `UIImage(named:)` caches in system cache — can spike memory in galleries
- `UIImage(contentsOfFile:)` bypasses cache — use for single-use/rotated images
- Use `NSCache` with `countLimit` for controlled caching

## SF Symbols

```swift
Image(systemName: "star.fill")
    .symbolRenderingMode(.multicolor)
    .symbolEffect(.variableColor)  // iOS 17+ animated symbols
```
