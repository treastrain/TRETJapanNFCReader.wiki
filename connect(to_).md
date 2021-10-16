# connect(to:)

<dl>
<dt><code>canImport(CoreNFC)</code></dt>
<dd>

Connects the reader session to a tag and activates that tag.

``` swift
@available(iOS 15.0, *)
    open func connect(to tag: NFCNDEFTag)
```

A tag stays connected until your app connects to a different tag or restarts polling. Connecting to a tag that is already connected has no effect.

## Parameters

  - tag: A tag to which the reader session should attempt to connect.

## Returns

A Result with the cases:​ success:​ A `Void`. failure:​ An `NFCReaderError` object indicating that a communication issue with the tag occurred.

</dd>
</dl>

# connect(to:)

<dl>
<dt><code>canImport(CoreNFC)</code></dt>
<dd>

Connects the reader session to a tag and activates that tag.

``` swift
@available(iOS 15.0, *)
    open func connect(to tag: NFCTag)
```

A tag stays connected until your app connects to a different tag or restarts polling. Connecting to a tag that is already connected has no effect.

## Parameters

  - tag: A tag to which the reader session should attempt to connect.

## Returns

A Result with the cases:​ success:​ A `Void`. failure:​ An `NFCReaderError` object indicating that a communication issue with the tag occurred.

</dd>
</dl>
