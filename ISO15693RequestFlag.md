# ISO15693RequestFlag

``` swift
public struct ISO15693RequestFlag: OptionSet, Codable 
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
    public init(from coreNFCInstance: CoreNFC.NFCISO15693RequestFlag) 
```

</dd>
</dl>

## Properties

### `dualSubCarriers`

``` swift
public static var dualSubCarriers 
```

### `highDataRate`

``` swift
public static var highDataRate 
```

### `protocolExtension`

``` swift
public static var protocolExtension 
```

### `select`

``` swift
public static var select 
```

### `address`

``` swift
public static var address 
```

### `option`

``` swift
public static var option 
```

### `commandSpecificBit8`

``` swift
public static var commandSpecificBit8 
```

### `rawValue`

``` swift
public let rawValue: UInt8
```

### `allCases`

``` swift
public static var allCases: [Self] = [
        .dualSubCarriers,
        .highDataRate,
        .protocolExtension,
        .select,
        .address,
        .option,
        .commandSpecificBit8
    ]
```

### `RequestFlagAddress`

``` swift
@available(*, renamed: "ISO15693RequestFlag.address")
    public static var RequestFlagAddress = Self.address
```

### `RequestFlagDualSubCarriers`

``` swift
@available(*, renamed: "ISO15693RequestFlag.dualSubCarriers")
    public static var RequestFlagDualSubCarriers = Self.dualSubCarriers
```

### `RequestFlagHighDataRate`

``` swift
@available(*, renamed: "ISO15693RequestFlag.highDataRate")
    public static var RequestFlagHighDataRate = Self.highDataRate
```

### `RequestFlagOption`

``` swift
@available(*, renamed: "ISO15693RequestFlag.option")
    public static var RequestFlagOption = Self.option
```

### `RequestFlagProtocolExtension`

``` swift
@available(*, renamed: "ISO15693RequestFlag.protocolExtension")
    public static var RequestFlagProtocolExtension = Self.protocolExtension
```

### `RequestFlagSelect`

``` swift
@available(*, renamed: "ISO15693RequestFlag.select")
    public static var RequestFlagSelect = Self.select
```
