# NDEFPayload

``` swift
public struct NDEFPayload 
```

## Initializers

### `init(format:type:identifier:payload:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Creates a payload record with the specified format, type, identifier, and payload data.

``` swift
@available(iOS 13.0, *)
    public init(format: TypeNameFormat, type: Data, identifier: Data, payload: Data) 
```

This initializer uses the maximum payload chunk size defined by the NFC NDEF specification, which is 2^32-1 octets. If the payload size is bigger than the maximum size, the initializer splits the record into multiple record chunks.

#### Parameters

  - format: A NFC type name format value.
  - type: A data object describing the type of payload. If the data is empty, the method excludes this field from the payload record.
  - identifier: A URI reference that identifies the payload. If the data is empty, the method excludes this field from the payload record.
  - payload: A data object containing the payload data. If the data is empty, the method excludes this field from the payload record.

</dd>
</dl>

### `init(format:type:identifier:payload:chunkSize:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Creates a payload record with the specified format, type, identifier, payload data, and data chunk size.

``` swift
@available(iOS 13.0, *)
    public init(format: TypeNameFormat, type: Data, identifier: Data, payload: Data, chunkSize: Int) 
```

#### Parameters

  - format: A NFC type name format value.
  - type: A data object describing the type of payload. If the data is empty, the method excludes this field from the payload record.
  - identifier: A URI reference that identifies the payload. If the data is empty, the method excludes this field from the payload record.
  - payload: A data object containing the payload data. If the data is empty, the method excludes this field from the payload record.
  - chunkSize: The maximum size of a payload chunk. A value of zero indicates that the payload fits in a single record, that is, no chunking of the payload.

</dd>
</dl>

## Properties

### `typeNameFormat`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

The Type Name Format field of the payload, as defined by the NDEF specification.

``` swift
@available(iOS 11.0, *)
    public var typeNameFormat: TypeNameFormat 
```

</dd>
</dl>

### `type`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

The type of the payload, as defined by the NDEF specification.

``` swift
@available(iOS 11.0, *)
    public var type: Data 
```

</dd>
</dl>

### `identifier`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

The identifier of the payload, as defined by the NDEF specification.

``` swift
@available(iOS 11.0, *)
    public var identifier: Data 
```

</dd>
</dl>

### `payload`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

The payload, as defined by the NDEF specification.

``` swift
@available(iOS 11.0, *)
    public var payload: Data 
```

</dd>
</dl>

## Methods

### `wellKnownTypeURIPayload(url:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Creates a payload record with a URI specified as a URL.

``` swift
@available(iOS 13.0, *)
    public static func wellKnownTypeURIPayload(url: URL) -> Self? 
```

#### Parameters

  - url: A URL object.

#### Returns

An NDEF payload record.

</dd>
</dl>

### `wellKnownTypeURIPayload(string:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Creates a payload record with a URI specified as a string.

``` swift
@available(iOS 13.0, *)
    public static func wellKnownTypeURIPayload(string uri: String) -> Self? 
```

Use this method to create NDEF URI payload records that you can't create using a URL object, such as a URI containing special characters not represented by 7-bit ASCII encoding such as ä and ö.

#### Parameters

  - uri: A URL string.

#### Returns

An NDEF payload record.

</dd>
</dl>

### `wellKnownTypeTextPayload(string:locale:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Creates a payload record with text.

``` swift
@available(iOS 13.0, *)
    public static func wellKnownTypeTextPayload(string text: String, locale: Locale) -> Self? 
```

#### Parameters

  - text: Text to include in the payload.
  - locale: A locale object. This method saves the IANA language code, specified by the locale, to the payload.

#### Returns

An NDEF payload record.

</dd>
</dl>

### `wellKnownTypeTextPayload()`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Returns the text and locale of a valid Well Known Type Text payload.

``` swift
@available(iOS 13.0, *)
    public func wellKnownTypeTextPayload() -> (String?, Locale?) 
```

#### Returns

A tuple containing a string and locale from a Well Known Type Text payload. The string and locale can be `nil`.

</dd>
</dl>

### `wellKnownTypeURIPayload()`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

Returns the URL of a valid Well Known Type URI payload.

``` swift
@available(iOS 13.0, *)
    public func wellKnownTypeURIPayload() -> URL? 
```

#### Returns

A URL when the payload contains a Well Know Type URI; otherwise, `nil`.

</dd>
</dl>
