# NDEFMessage

``` swift
public struct NDEFMessage 
```

## Initializers

### `init(records:)`

The length, in bytes, of the NDEF message when stored on an NFC tag.

``` swift
public init(records: [NDEFPayload]) 
```

The maximum length of an NDEF message is 128 KB.
Creates an NDEF message with the specified records.

#### Parameters

  - records: An array of payload objects for the message. To create an empty message, pass in an empty array.

### `init?(data:)`

Creates an NDEF message from raw data representing the message.

``` swift
@available(*, unavailable, message: "This initializer is not yet implemented.")
    public init?(data: Data) 
```

#### Parameters

  - data: A data object containing the raw bytes of a complete NDEF message. The data must contain only one NDEF message, and the message must contain NDEF payloads that are valid according to the NFC Forum NDEF RTD specification.

## Properties

### `records`

An array of records for the message.

``` swift
public let records: [NDEFPayload]
```
