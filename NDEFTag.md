# NDEFTag

``` swift
public struct NDEFTag 
```

## Inheritance

[`NDEFTagProtocol`](./NDEFTagProtocol)

## Properties

### `isAvailable`

``` swift
public var isAvailable: Bool 
```

## Methods

### `queryNDEFStatus(resultHandler:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 13.0, *)
    public func queryNDEFStatus(resultHandler: @escaping (Result<(NDEFStatus, Int), Error>) -> Void) 
```

</dd>
</dl>

### `readNDEF(resultHandler:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 13.0, *)
    public func readNDEF(resultHandler: @escaping (Result<NDEFMessage?, Error>) -> Void) 
```

</dd>
</dl>

### `writeNDEF(_:resultHandler:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 13.0, *)
    public func writeNDEF(_ ndefMessage: NDEFMessage, resultHandler: @escaping (Result<Void, Error>) -> Void) 
```

</dd>
</dl>

### `writeLock(resultHandler:)`

<dl>
<dt><code>os(iOS) && !targetEnvironment(macCatalyst)</code></dt>
<dd>

``` swift
@available(iOS 13.0, *)
    public func writeLock(resultHandler: @escaping (Result<Void, Error>) -> Void) 
```

</dd>
</dl>
