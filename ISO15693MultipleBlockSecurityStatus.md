# ISO15693MultipleBlockSecurityStatus

Response of Get Multiple Block Security Status command.

``` swift
public struct ISO15693MultipleBlockSecurityStatus: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(blockSecurityStatus:)`

``` swift
public init(blockSecurityStatus: [Int]) 
```

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 14.0, *)
    public init(from coreNFCInstance: CoreNFC.NFCISO15693MultipleBlockSecurityStatus) 
```

</dd>
</dl>

## Properties

### `blockSecurityStatus`

Array of block security status information

``` swift
public var blockSecurityStatus: [Int]
```
