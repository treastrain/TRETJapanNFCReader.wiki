# NFCReaderSessionProtocol

A general interface for interacting with a reader session.

``` swift
public protocol NFCReaderSessionProtocol 
```

## Requirements

### isReady

A Boolean value that indicates whether the reader session is started and ready to use.

``` swift
var isReady: Bool 
```

### alertMessage

A custom description that helps users understand how they can use NFC reader mode in your app.

``` swift
var alertMessage: String 
```

### begin()

Starts the reader session.

``` swift
func begin()
```

### invalidate(errorMessage:​)

Closes the reader session and displays an error message to the user.

``` swift
func invalidate(errorMessage: String?)
```

#### Parameters

  - errorMessage: The error message to display.
