# InfoPlistChecker

``` swift
public enum InfoPlistChecker 
```

## Methods

### `check(forISO7816ApplicationIdentifiers:)`

``` swift
public static func check(forISO7816ApplicationIdentifiers applicationIdentifiers: [String]) -> Result<Void, InfoPlistCheckerError> 
```

### `check(with:)`

``` swift
public static func check(with requiredArrays: [(key: String, values: [String])]) -> Result<Void, InfoPlistCheckerError> 
```
