# NFCTagReaderSession.PollingOption

Options that determine the type of tags that a reader session should detect during a polling sequence.

``` swift
struct PollingOption : OptionSet, Codable 
```

You can combine options to have the reader session scan and detect different tag types at the same time.

## Inheritance

`CaseIterable`, `Codable`, `OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: Int) 
```

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 13.0, *)
        public init(from coreNFCInstance: CoreNFC.NFCTagReaderSession.PollingOption) 
```

</dd>
</dl>

## Properties

### `iso14443`

The option for detecting ISO 7816-compatible and MIFARE tags.

``` swift
public static var iso14443 
```

Supports NFC type A and B modulation.

### `iso15693`

The option for detecting ISO 15693 tags.

``` swift
public static var iso15693 
```

### `iso18092`

The option for detecting FeliCa tags.

``` swift
public static var iso18092 
```

### `rawValue`

``` swift
public var rawValue: Int
```

### `allCases`

``` swift
public static var allCases: [Self] = [
        .iso14443,
        .iso15693,
        .iso18092,
    ]
```
