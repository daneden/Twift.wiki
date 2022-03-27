# TwiftError

The error types relating to Twift instances and methods.

``` swift
public enum TwiftError: Error 
```

## Inheritance

`Error`, `LocalizedError`

## Enumeration Cases

### `WrongAuthenticationType`

This error is thrown when there is an attempt to make a request without the right credentials (usually either a bearer token or client & user credentials)

``` swift
case WrongAuthenticationType(needs: Twift.AuthenticationTypeRepresentation)
```

### `OAuthTokenError`

This error is thrown when there was a problem obtaining an OAuth request token from Twitter. This usually happens if the callback URL is invalid or not allowed on the client application.

``` swift
case OAuthTokenError
```

### `UnknownError`

This error is thrown only when no other error type adequately matches the encountered problem.

``` swift
case UnknownError(_ context: Any? = nil)
```

### `RangeOutOfBoundsError`

This error is thrown when the called function expected an integer within a specified range but was passed a value outside that range.

``` swift
case RangeOutOfBoundsError(min: Int = 1, max: Int = 1000, fieldName: String, actual: Int)
```

### `MissingUserID`

This error is thrown when the function called expects a User ID but the caller did not provide one and one could not be found in the current Twift instance.

``` swift
case MissingUserID
```

## Properties

### `errorDescription`

The human-readable description for the error

``` swift
public var errorDescription: String? 
```
