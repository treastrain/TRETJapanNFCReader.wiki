# NFCReaderSession

The abstract base class that represents a reader session for detecting NFC tags.

``` swift
open class NFCReaderSession: NFCReaderSessionProtocol 
```

## Inheritance

[`NFCReaderSessionProtocol`](./NFCReaderSessionProtocol)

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
weak open var delegate: AnyObject?
```

### `sessionQueue`

The queue on which the reader session delegate callbacks and completion block handlers are dispatched.

``` swift
open var sessionQueue: DispatchQueue = .main
```

### `isReady`

A Boolean value that indicates whether the reader session is started and ready to use.

``` swift
public var isReady = false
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
public func invalidate(errorMessage: String?) 
```
