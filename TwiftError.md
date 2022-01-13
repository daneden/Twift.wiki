# TwiftError

``` swift
public enum TwiftError: Error 
```

## Inheritance

`Error`

## Enumeration Cases

### `CallbackURLError`

``` swift
case CallbackURLError
```

### `MissingCredentialsError`

``` swift
case MissingCredentialsError
```

### `DecodingError`

``` swift
case DecodingError(type: Any.Type, data: Data? = nil)
```

### `MalformedUserIDError`

``` swift
case MalformedUserIDError(_ malformedId: String)
```

### `OAuthTokenError`

``` swift
case OAuthTokenError
```

### `UnknownError`

``` swift
case UnknownError
```

### `RangeOutOfBoundsError`

``` swift
case RangeOutOfBoundsError(min: Int = 1, max: Int = 1000, fieldName: String, actual: Int)
```

## Properties

### `errorDescription`

``` swift
public var errorDescription: String 
```
