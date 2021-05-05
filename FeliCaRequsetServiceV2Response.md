# FeliCaRequsetServiceV2Response

Response from Request Service V2 command.

``` swift
public struct FeliCaRequsetServiceV2Response: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(statusFlag1:statusFlag2:encryptionIdentifier:nodeKeyVersionListAES:nodeKeyVersionListDES:)`

``` swift
public init(statusFlag1: Int, statusFlag2: Int, encryptionIdentifier: FeliCaEncryptionId, nodeKeyVersionListAES: [Data]?, nodeKeyVersionListDES: [Data]?) 
```

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 14.0, *)
    public init(from coreNFCInstance: CoreNFC.NFCFeliCaRequsetServiceV2Response) 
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

### `encryptionIdentifier`

Encryption identifier.

``` swift
public var encryptionIdentifier: FeliCaEncryptionId
```

### `nodeKeyVersionListAES`

Node key version list for AES.

``` swift
public var nodeKeyVersionListAES: [Data]?
```

### `nodeKeyVersionListDES`

Node key version list for DES.

``` swift
public var nodeKeyVersionListDES: [Data]?
```
