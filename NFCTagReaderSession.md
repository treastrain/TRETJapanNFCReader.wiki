# NFCTagReaderSession

A reader session for detecting ISO7816, ISO15693, FeliCa, and MIFARE tags.

``` swift
open class NFCTagReaderSession: NSObject, NFCReaderSessionProtocol 
```

## Inheritance

`CoreNFC.NFCTagReaderSessionDelegate`, [`NFCReaderSessionProtocol`](./NFCReaderSessionProtocol), `NSObject`

## Properties

### `readingAvailable`

A Boolean value that determines whether the device supports NFC tag reading.

``` swift
open class var readingAvailable: Bool 
```

Before creating a reader session, always check the `readingAvailable` property to determine whether the user’s device supports scanning for and detecting NFC tags.

### `delegate`

The delegate of the reader session.

``` swift
weak open var delegate: NFCTagReaderSessionDelegate?
```

### `sessionQueue`

The queue on which the reader session delegate callbacks and completion block handlers are dispatched.

``` swift
open var sessionQueue: DispatchQueue = .main
```

### `isReady`

A Boolean value that indicates whether the reader session is started and ready to use.

``` swift
public var isReady: Bool 
```

### `alertMessage`

A custom description that helps users understand how they can use NFC reader mode in your app.

``` swift
public var alertMessage: String = ""
```

## Methods

### `begin()`

Starts the reader session.

``` swift
public func begin() 
```

### `invalidate(errorMessage:)`

Closes the reader session and displays an error message to the user.

``` swift
public func invalidate(errorMessage: String? = nil) 
```

### `tagReaderSessionDidBecomeActive(_:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public func tagReaderSessionDidBecomeActive(_ session: CoreNFC.NFCTagReaderSession) 
```

</dd>
</dl>

### `tagReaderSession(_:didInvalidateWithError:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public func tagReaderSession(_ session: CoreNFC.NFCTagReaderSession, didInvalidateWithError error: Error) 
```

</dd>
</dl>

### `tagReaderSession(_:didDetect:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
public func tagReaderSession(_ session: CoreNFC.NFCTagReaderSession, didDetect tags: [CoreNFC.NFCTag]) 
```

</dd>
</dl>
