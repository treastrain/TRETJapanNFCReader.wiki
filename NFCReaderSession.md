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

``` swift
public var isReady = false
```

### `alertMessage`

``` swift
public var alertMessage: String = ""
```

## Methods

### `begin()`

``` swift
public func begin() 
```

### `invalidate(errorMessage:)`

``` swift
public func invalidate(errorMessage: String?) 
```
