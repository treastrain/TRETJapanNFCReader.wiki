# FeliCaPollingResponse

Response from Polling command.

``` swift
public struct FeliCaPollingResponse: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(manufactureParameter:requestData:)`

``` swift
public init(manufactureParameter: Data, requestData: Data?) 
```

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 14.0, *)
    public init(from coreNFCInstance: CoreNFC.NFCFeliCaPollingResponse) 
```

</dd>
</dl>

## Properties

### `manufactureParameter`

PMm

``` swift
public var manufactureParameter: Data
```

### `requestData`

Data requested by the Request Code

``` swift
public var requestData: Data?
```
