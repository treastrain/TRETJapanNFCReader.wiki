# ReaderError

Possible errors returned by NFCKit and CoreNFC framework reader session.

``` swift
public struct ReaderError: Error, LocalizedError, CustomNSError 
```

## Inheritance

`CustomNSError`, `Equatable`, `Error`, `LocalizedError`

## Initializers

### `init(_:userInfo:description:)`

Initialize an error within this domain with the given code and userInfo.

``` swift
public init(_ code: Code, userInfo: [String : Any] = [:], description: String? = nil) 
```

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 11.0, *)
    public init(from coreNFCInstance: CoreNFC.NFCReaderError) 
```

</dd>
</dl>

## Properties

### `readerErrorUnsupportedFeature`

NFCKit is not supported on the current platform.

``` swift
public static var readerErrorUnsupportedFeature: Code = .readerErrorUnsupportedFeature
```

### `readerErrorSecurityViolation`

Missing required entitlement and/or privacy settings from the client app.

``` swift
public static var readerErrorSecurityViolation: Code = .readerErrorSecurityViolation
```

### `readerErrorInvalidParameter`

Input parameter is invalid.

``` swift
public static var readerErrorInvalidParameter: Code = .readerErrorInvalidParameter
```

### `readerErrorInvalidParameterLength`

Length of input parameter is invalid, i.e. size of data container.

``` swift
public static var readerErrorInvalidParameterLength: Code = .readerErrorInvalidParameterLength
```

### `readerErrorParameterOutOfBound`

Parameter value is outside of the acceptable boundary / range.

``` swift
public static var readerErrorParameterOutOfBound: Code = .readerErrorParameterOutOfBound
```

### `readerErrorRadioDisabled`

NFC Radio is disabled.

``` swift
public static var readerErrorRadioDisabled: Code = .readerErrorRadioDisabled
```

### `readerTransceiveErrorTagConnectionLost`

Connection to the tag is lost.

``` swift
public static var readerTransceiveErrorTagConnectionLost: Code = .readerTransceiveErrorTagConnectionLost
```

### `readerTransceiveErrorRetryExceeded`

Maximum data transmission retry has reached.

``` swift
public static var readerTransceiveErrorRetryExceeded: Code = .readerTransceiveErrorRetryExceeded
```

### `readerTransceiveErrorTagResponseError`

Tag response is invalid or tag does not provide a response.  Additional error information may be contain in the underlying user info dictionary.

``` swift
public static var readerTransceiveErrorTagResponseError: Code = .readerTransceiveErrorTagResponseError
```

### `readerTransceiveErrorSessionInvalidated`

Session has been previously invalidated.

``` swift
public static var readerTransceiveErrorSessionInvalidated: Code = .readerTransceiveErrorSessionInvalidated
```

### `readerTransceiveErrorPacketTooLong`

Packet length has exceeded the limit.

``` swift
public static var readerTransceiveErrorPacketTooLong: Code = .readerTransceiveErrorPacketTooLong
```

### `readerTransceiveErrorTagNotConnected`

Tag is not in the connected state.

``` swift
public static var readerTransceiveErrorTagNotConnected: Code = .readerTransceiveErrorTagNotConnected
```

### `readerSessionInvalidationErrorUserCanceled`

Session is invalidated by the user.

``` swift
public static var readerSessionInvalidationErrorUserCanceled: Code = .readerSessionInvalidationErrorUserCanceled
```

### `readerSessionInvalidationErrorSessionTimeout`

Session is timed out.

``` swift
public static var readerSessionInvalidationErrorSessionTimeout: Code = .readerSessionInvalidationErrorSessionTimeout
```

### `readerSessionInvalidationErrorSessionTerminatedUnexpectedly`

Session is terminated unexpectly.

``` swift
public static var readerSessionInvalidationErrorSessionTerminatedUnexpectedly: Code = .readerSessionInvalidationErrorSessionTerminatedUnexpectedly
```

### `readerSessionInvalidationErrorSystemIsBusy`

Core NFC is temporary unavailable due to system resource constraints.

``` swift
public static var readerSessionInvalidationErrorSystemIsBusy: Code = .readerSessionInvalidationErrorSystemIsBusy
```

### `readerSessionInvalidationErrorFirstNDEFTagRead`

Session is terminated after the 1st NDEF tag is read.

``` swift
public static var readerSessionInvalidationErrorFirstNDEFTagRead: Code = .readerSessionInvalidationErrorFirstNDEFTagRead
```

### `tagCommandConfigurationErrorInvalidParameters`

``` swift
public static var tagCommandConfigurationErrorInvalidParameters: Code = .tagCommandConfigurationErrorInvalidParameters
```

### `ndefReaderSessionErrorTagNotWritable`

NDEF tag is not writable.

``` swift
public static var ndefReaderSessionErrorTagNotWritable: Code = .ndefReaderSessionErrorTagNotWritable
```

### `ndefReaderSessionErrorTagUpdateFailure`

NDEF tag write fails.

``` swift
public static var ndefReaderSessionErrorTagUpdateFailure: Code = .ndefReaderSessionErrorTagUpdateFailure
```

### `ndefReaderSessionErrorTagSizeTooSmall`

NDEF tag memory size is too small to store the desired data.

``` swift
public static var ndefReaderSessionErrorTagSizeTooSmall: Code = .ndefReaderSessionErrorTagSizeTooSmall
```

### `ndefReaderSessionErrorZeroLengthMessage`

NDEF tag does not contain any NDEF message.

``` swift
public static var ndefReaderSessionErrorZeroLengthMessage: Code = .ndefReaderSessionErrorZeroLengthMessage
```

### `errorDomain`

``` swift
public static var errorDomain: String = ErrorDomain
```

### `code`

``` swift
public var code: Code
```

### `errorCode`

``` swift
public var errorCode: Int
```

### `errorUserInfo`

``` swift
public var errorUserInfo: [String : Any]
```

### `errorDescription`

``` swift
public var errorDescription: String?
```

## Operators

### `==`

``` swift
public static func == (lhs: ReaderError, rhs: ReaderError) -> Bool 
```

### `==`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 11.0, *)
    public static func == (lhs: ReaderError, rhs: CoreNFC.NFCReaderError) -> Bool 
```

</dd>
</dl>

### `==`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 11.0, *)
    public static func == (lhs: CoreNFC.NFCReaderError, rhs: ReaderError) -> Bool 
```

</dd>
</dl>
