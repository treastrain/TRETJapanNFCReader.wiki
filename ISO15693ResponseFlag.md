# ISO15693ResponseFlag

``` swift
public struct ISO15693ResponseFlag: OptionSet, Codable 
```

## Inheritance

`CaseIterable`, `Codable`, `OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: UInt8) 
```

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 14.0, *)
    public init(from coreNFCInstance: CoreNFC.NFCISO15693ResponseFlag) 
```

</dd>
</dl>

## Properties

### `error`

``` swift
public static var error 
```

### `responseBufferValid`

``` swift
public static var responseBufferValid 
```

### `finalResponse`

``` swift
public static var finalResponse 
```

### `protocolExtension`

``` swift
public static var protocolExtension 
```

### `blockSecurityStatusBit5`

``` swift
public static var blockSecurityStatusBit5 
```

### `blockSecurityStatusBit6`

``` swift
public static var blockSecurityStatusBit6 
```

### `waitTimeExtension`

``` swift
public static var waitTimeExtension 
```

### `rawValue`

``` swift
public let rawValue: UInt8
```

### `allCases`

``` swift
public static var allCases: [ISO15693ResponseFlag] = [
        .error,
        .responseBufferValid,
        .finalResponse,
        .protocolExtension,
        .blockSecurityStatusBit5,
        .blockSecurityStatusBit6,
        .waitTimeExtension,
    ]
```
