# FeliCaRequestSpecificationVersionResponse

Response from Request Specification Version command.

``` swift
public struct FeliCaRequestSpecificationVersionResponse: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(statusFlag1:statusFlag2:basicVersion:optionVersion:)`

``` swift
public init(statusFlag1: Int, statusFlag2: Int, basicVersion: Data?, optionVersion: Data?) 
```

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 14.0, *)
    public init(from coreNFCInstance: CoreNFC.NFCFeliCaRequestSpecificationVersionResponse) 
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

### `basicVersion`

Basic version.

``` swift
public var basicVersion: Data?
```

### `optionVersion`

Option version.

``` swift
public var optionVersion: Data?
```
