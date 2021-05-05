# FeliCaStatusFlag

Response status flags.

``` swift
public struct FeliCaStatusFlag: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(statusFlag1:statusFlag2:)`

``` swift
public init(statusFlag1: Int, statusFlag2: Int) 
```

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 14.0, *)
    public init(from coreNFCInstance: CoreNFC.NFCFeliCaStatusFlag) 
```

</dd>
</dl>

## Properties

### `statusFlag1`

Status flag 1.

``` swift
public var statusFlag1: Int
```

### `statusFlag2`

Status flag 2.

``` swift
public var statusFlag2: Int
```
