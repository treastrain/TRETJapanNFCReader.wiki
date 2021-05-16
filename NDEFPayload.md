# NDEFPayload

``` swift
public struct NDEFPayload 
```

## Initializers

### `init(format:type:identifier:payload:)`

Creates a payload record with the specified format, type, identifier, and payload data.

``` swift
public init(format: TypeNameFormat, type: Data, identifier: Data, payload: Data) 
```

This initializer uses the maximum payload chunk size defined by the NFC NDEF specification, which is 2^32-1 octets. If the payload size is bigger than the maximum size, the initializer splits the record into multiple record chunks.

#### Parameters

  - format: A NFC type name format value.
  - type: A data object describing the type of payload. If the data is empty, the method excludes this field from the payload record.
  - identifier: A URI reference that identifies the payload. If the data is empty, the method excludes this field from the payload record.
  - payload: A data object containing the payload data. If the data is empty, the method excludes this field from the payload record.

### `init(format:type:identifier:payload:chunkSize:)`

Creates a payload record with the specified format, type, identifier, payload data, and data chunk size.

``` swift
@available(*, unavailable, message: "This initializer is not yet implemented.")
    public init(format: TypeNameFormat, type: Data, identifier: Data, payload: Data, chunkSize: Int) 
```

#### Parameters

  - format: A NFC type name format value.
  - type: A data object describing the type of payload. If the data is empty, the method excludes this field from the payload record.
  - identifier: A URI reference that identifies the payload. If the data is empty, the method excludes this field from the payload record.
  - payload: A data object containing the payload data. If the data is empty, the method excludes this field from the payload record.
  - chunkSize: The maximum size of a payload chunk. A value of zero indicates that the payload fits in a single record, that is, no chunking of the payload.

## Properties

### `typeNameFormat`

The Type Name Format field of the payload, as defined by the NDEF specification.

``` swift
public var typeNameFormat: TypeNameFormat
```

### `type`

The type of the payload, as defined by the NDEF specification.

``` swift
public var type: Data
```

### `identifier`

The identifier of the payload, as defined by the NDEF specification.

``` swift
public var identifier: Data
```

### `payload`

The payload, as defined by the NDEF specification.

``` swift
public var payload: Data
```

## Methods

### `wellKnownTypeURIPayload(url:)`

Creates a payload record with a URI specified as a URL.

``` swift
@available(*, unavailable, message: "This method is not yet implemented.")
    public static func wellKnownTypeURIPayload(url: URL) -> Self? 
```

#### Parameters

  - url: A URL object.

#### Returns

An NDEF payload record.

### `wellKnownTypeURIPayload(string:)`

Creates a payload record with a URI specified as a string.

``` swift
@available(*, unavailable, message: "This method is not yet implemented.")
    public static func wellKnownTypeURIPayload(string uri: String) -> Self? 
```

Use this method to create NDEF URI payload records that you can't create using a URL object, such as a URI containing special characters not represented by 7-bit ASCII encoding such as ä and ö.

#### Parameters

  - uri: A URL string.

#### Returns

An NDEF payload record.

### `wellKnownTypeTextPayload(string:locale:)`

Creates a payload record with text.

``` swift
@available(*, unavailable, message: "This method is not yet implemented.")
    public static func wellKnownTypeTextPayload(string text: String, locale: Locale) -> Self? 
```

#### Parameters

  - text: Text to include in the payload.
  - locale: A locale object. This method saves the IANA language code, specified by the locale, to the payload.

#### Returns

An NDEF payload record.

### `wellKnownTypeTextPayload()`

Returns the text and locale of a valid Well Known Type Text payload.

``` swift
@available(*, unavailable, message: "This method is not yet implemented.")
    public func wellKnownTypeTextPayload() -> (String?, Locale?) 
```

#### Returns

A tuple containing a string and locale from a Well Known Type Text payload. The string and locale can be `nil`.

### `wellKnownTypeURIPayload()`

Returns the URL of a valid Well Known Type URI payload.

``` swift
@available(*, unavailable, message: "This method is not yet implemented.")
    public func wellKnownTypeURIPayload() -> URL? 
```

#### Returns

A URL when the payload contains a Well Know Type URI; otherwise, `nil`.
