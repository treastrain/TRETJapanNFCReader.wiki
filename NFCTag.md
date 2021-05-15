# NFCTag

An object that represents an NFC tag object.

``` swift
public enum NFCTag 
```

## Initializers

### `init(from:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 13.0, *)
    public init(from coreNFCInstance: CoreNFC.NFCTag) 
```

</dd>
</dl>

## Enumeration Cases

### `feliCa`

FeliCa tag.

``` swift
case feliCa(FeliCaTag)
```

### `iso7816`

ISO14443-4 type A / B tag with ISO7816 communication.

``` swift
case iso7816
```

### `iso15693`

ISO15693 tag.

``` swift
case iso15693
```

### `miFare`

MiFare technology tag (MIFARE Plus, UltraLight, DESFire) base on ISO14443.

``` swift
case miFare
```

## Properties

### `isAvailable`

Check whether a detected tag is available.  Returns `true` if tag is available in the current reader session. A tag remove from the RF field will become unavailable.  Tag in disconnected state will return `false`.

``` swift
public var isAvailable: Bool 
```
