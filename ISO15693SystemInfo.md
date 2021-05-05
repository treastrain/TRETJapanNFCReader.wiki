# ISO15693SystemInfo

Response of Get System Info commnad.

``` swift
public struct ISO15693SystemInfo: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(uniqueIdentifier:dataStorageFormatIdentifier:applicationFamilyIdentifier:blockSize:totalBlocks:icReference:)`

``` swift
public init(uniqueIdentifier: Data, dataStorageFormatIdentifier: Int, applicationFamilyIdentifier: Int, blockSize: Int, totalBlocks: Int, icReference: Int) 
```

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 14.0, *)
    public init(from coreNFCInstance: CoreNFC.NFCISO15693SystemInfo) 
```

</dd>
</dl>

## Properties

### `uniqueIdentifier`

UID.

``` swift
public var uniqueIdentifier: Data
```

### `dataStorageFormatIdentifier`

DSFID. Value of -1 will be returned if tag response does not contain the information.

``` swift
public var dataStorageFormatIdentifier: Int
```

### `applicationFamilyIdentifier`

AFI. Value of -1 will be returned if tag response does not contain the information.

``` swift
public var applicationFamilyIdentifier: Int
```

### `blockSize`

``` swift
public var blockSize: Int
```

### `totalBlocks`

Total number of blocks. Value of -1 will be returned if tag response does not contain the information.

``` swift
public var totalBlocks: Int
```

### `icReference`

IC Reference. Value of -1 will be returned if tag response does not contain the information.

``` swift
public var icReference: Int
```
