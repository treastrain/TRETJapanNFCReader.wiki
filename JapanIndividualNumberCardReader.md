# JapanIndividualNumberCardReader

A reader for detecting Japan Individual Number Card (個人番号カード、マイナンバーカード).

``` swift
@available(iOS 13.0, *)
open class JapanIndividualNumberCardReader: NSObject 
```

## Inheritance

`NFCTagReaderSessionDelegate`, `NSObject`

## Initializers

### `init(configuration:delegate:queue:)`

Creates the Japan Individual Number Card (個人番号カード、マイナンバーカード) reader.

``` swift
public init(configuration: NFCKitReaderConfiguration, delegate: JapanIndividualNumberCardReaderDelegate?, queue: DispatchQueue? = nil) 
```

#### Parameters

  - configuration: A configuration object that specifies certain behaviors.
  - delegate: An object that handles callbacks from the reader.
  - queue: A dispatch queue that the reader uses when making callbacks to the delegate. When queue is nil, the reader creates and uses a serial dispatch queue.

## Methods

### `read(items:electronicCertificateForTheBearersSignaturePIN:electronicCertificateForUserIdentificationPIN:cardInfoInputSupportApplicationPIN:basicResidentRegistrationPIN:didBecomeActive:didInvalidateWithError:)`

<dl>
<dt><code>os(iOS)</code></dt>
<dd>

``` swift
func read(
        items: JapanIndividualNumberCardItem...,
        electronicCertificateForTheBearersSignaturePIN: String = "",
        electronicCertificateForUserIdentificationPIN: String = "",
        cardInfoInputSupportApplicationPIN: String = "",
        basicResidentRegistrationPIN: String = "",
        didBecomeActive: ((JapanIndividualNumberCardReader) -> Void)? = nil,
        didInvalidateWithError: ((JapanIndividualNumberCardReader, Error) -> Void)? = nil
    ) 
```

</dd>
</dl>

### `read(items:electronicCertificateForTheBearersSignaturePIN:electronicCertificateForUserIdentificationPIN:cardInfoInputSupportApplicationPIN:basicResidentRegistrationPIN:didBecomeActive:didInvalidateWithError:)`

<dl>
<dt><code>os(iOS)</code></dt>
<dd>

``` swift
func read(
        items: [JapanIndividualNumberCardItem],
        electronicCertificateForTheBearersSignaturePIN: String = "",
        electronicCertificateForUserIdentificationPIN: String = "",
        cardInfoInputSupportApplicationPIN: String = "",
        basicResidentRegistrationPIN: String = "",
        didBecomeActive: ((JapanIndividualNumberCardReader) -> Void)? = nil,
        didInvalidateWithError: ((JapanIndividualNumberCardReader, Error) -> Void)? = nil
    ) 
```

</dd>
</dl>

### `tagReaderSessionDidBecomeActive(_:)`

<dl>
<dt><code>os(iOS)</code></dt>
<dd>

``` swift
public func tagReaderSessionDidBecomeActive(_ session: NFCTagReaderSession) 
```

</dd>
</dl>

### `tagReaderSession(_:didInvalidateWithError:)`

<dl>
<dt><code>os(iOS)</code></dt>
<dd>

``` swift
public func tagReaderSession(_ session: NFCTagReaderSession, didInvalidateWithError error: Error) 
```

</dd>
</dl>

### `tagReaderSession(_:didDetect:)`

<dl>
<dt><code>os(iOS)</code></dt>
<dd>

``` swift
public func tagReaderSession(_ session: NFCTagReaderSession, didDetect tags: [NFCTag]) 
```

</dd>
</dl>
