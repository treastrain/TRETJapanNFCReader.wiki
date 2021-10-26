# NFCKitReaderError

``` swift
public enum NFCKitReaderError: Error 
```

## Inheritance

`Error`

## Enumeration Cases

### `readingUnavailable`

[`NFCTagReaderSession.readingAvailable`](https:​//developer.apple.com/documentation/corenfc/nfcreadersession/3043845-readingavailable) is `false`.

``` swift
case readingUnavailable
```

### `systemMemoryResourcesAreUnavailable`

Could not initialize the reader session due to unavailability of system memory resources.

``` swift
case systemMemoryResourcesAreUnavailable
```

### `notStartedScanBecausePINFormatInvalid`

PIN が指定の形式を満たしていないため、スキャンを開始できません

``` swift
case notStartedScanBecausePINFormatInvalid
```
