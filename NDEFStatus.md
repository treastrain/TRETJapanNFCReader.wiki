# NDEFStatus

Constants that indicate status for an NDEF tag.

``` swift
public enum NDEFStatus: UInt 
```

## Inheritance

`UInt`

## Enumeration Cases

### `notSupported`

Tag is not NDEF formatted; NDEF read and write are disallowed.

``` swift
case notSupported = 1
```

### `readWrite`

Tag is NDEF read and writable.

``` swift
case readWrite = 2
```

### `readOnly`

Tag is NDEF read-only; NDEF writing is disallowed.

``` swift
case readOnly = 3
```
