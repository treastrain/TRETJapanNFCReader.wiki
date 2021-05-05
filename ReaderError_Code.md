# ReaderError.Code

``` swift
public enum Code: Int, CaseIterable 
```

## Inheritance

`CaseIterable`, `Int`

## Enumeration Cases

### `readerErrorUnsupportedFeature`

The reader session does not support this feature.

``` swift
case readerErrorUnsupportedFeature = 1
```

### `readerErrorSecurityViolation`

A security violation associated with the reader session has occurred.

``` swift
case readerErrorSecurityViolation = 2
```

### `readerErrorInvalidParameter`

An input parameter is invalid.

``` swift
case readerErrorInvalidParameter = 3
```

### `readerErrorInvalidParameterLength`

The length of an input parameter is invalid.

``` swift
case readerErrorInvalidParameterLength = 4
```

### `readerErrorParameterOutOfBound`

A parameter value is outside of the acceptable boundary.

``` swift
case readerErrorParameterOutOfBound = 5
```

### `readerErrorRadioDisabled`

The NFC wireless radio on the device is disabled.

``` swift
case readerErrorRadioDisabled = 6
```

### `readerTransceiveErrorTagConnectionLost`

The reader lost the connection to the tag.

``` swift
case readerTransceiveErrorTagConnectionLost = 100
```

### `readerTransceiveErrorRetryExceeded`

Too many retries have occurred.

``` swift
case readerTransceiveErrorRetryExceeded = 101
```

### `readerTransceiveErrorTagResponseError`

The tag has responded with an error.

``` swift
case readerTransceiveErrorTagResponseError = 102
```

### `readerTransceiveErrorSessionInvalidated`

The reader session is invalid.

``` swift
case readerTransceiveErrorSessionInvalidated = 103
```

### `readerTransceiveErrorTagNotConnected`

The tag isn’t in the connected state.

``` swift
case readerTransceiveErrorTagNotConnected = 104
```

### `readerTransceiveErrorPacketTooLong`

The packet length exceeds the limit supported by the tag.

``` swift
case readerTransceiveErrorPacketTooLong = 105
```

### `readerSessionInvalidationErrorUserCanceled`

The user canceled the reader session.

``` swift
case readerSessionInvalidationErrorUserCanceled = 200
```

### `readerSessionInvalidationErrorSessionTimeout`

The reader session timed out.

``` swift
case readerSessionInvalidationErrorSessionTimeout = 201
```

### `readerSessionInvalidationErrorSessionTerminatedUnexpectedly`

The reader session terminated unexpectedly.

``` swift
case readerSessionInvalidationErrorSessionTerminatedUnexpectedly = 202
```

### `readerSessionInvalidationErrorSystemIsBusy`

The reader session failed because the system is busy.

``` swift
case readerSessionInvalidationErrorSystemIsBusy = 203
```

### `readerSessionInvalidationErrorFirstNDEFTagRead`

The first NDEF tag read by this session is invalid.

``` swift
case readerSessionInvalidationErrorFirstNDEFTagRead = 204
```

### `tagCommandConfigurationErrorInvalidParameters`

The tag has been configured with invalid parameters.

``` swift
case tagCommandConfigurationErrorInvalidParameters = 300
```

### `ndefReaderSessionErrorTagNotWritable`

The NDEF tag isn’t writable.

``` swift
case ndefReaderSessionErrorTagNotWritable = 400
```

### `ndefReaderSessionErrorTagUpdateFailure`

The reader session failed to update the NDEF tag.

``` swift
case ndefReaderSessionErrorTagUpdateFailure = 401
```

### `ndefReaderSessionErrorTagSizeTooSmall`

The NDEF tag memory size is too small to store the data.

``` swift
case ndefReaderSessionErrorTagSizeTooSmall = 402
```

### `ndefReaderSessionErrorZeroLengthMessage`

The NDEF tag doesn’t contain an NDEF message.

``` swift
case ndefReaderSessionErrorZeroLengthMessage = 403
```

### `kitErrorCoreNFCAndNFCKitErrorCodeConversionFailed`

``` swift
case kitErrorCoreNFCAndNFCKitErrorCodeConversionFailed = 999999999
```
