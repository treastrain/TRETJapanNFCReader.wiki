# NDEFPayload.TypeNameFormat

The Type Name Format values that specify the content type for the payload data in an NFC NDEF message.

``` swift
public enum TypeNameFormat: UInt8 
```

## Inheritance

`UInt8`

## Initializers

### `init?(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public init?(from coreNFCInstance: CoreNFC.NFCTypeNameFormat) 
```

</dd>
</dl>

## Enumeration Cases

### `empty`

A type indicating that the payload contains no data.

``` swift
case empty = 0
```

### `nfcWellKnown`

A type indicating that the payload contains well-known NFC record type data.

``` swift
case nfcWellKnown = 1
```

### `media`

A type indicating that the payload contains media data as defined by RFC 2046.

``` swift
case media = 2
```

### `absoluteURI`

A type indicating that the payload contains a uniform resource identifier.

``` swift
case absoluteURI = 3
```

### `nfcExternal`

A type indicating that the payload contains NFC external type data.

``` swift
case nfcExternal = 4
```

### `unknown`

A type indicating that the payload data type is unknown.

``` swift
case unknown = 5
```

### `unchanged`

A type indicating that the payload is part of a series of records containing chunked data.

``` swift
case unchanged = 6
```
