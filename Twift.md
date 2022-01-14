# Twift

``` swift
@MainActor
public class Twift: NSObject, ObservableObject 
```

## Inheritance

`ASWebAuthenticationPresentationContextProviding`, `NSObject`, `ObservableObject`

## Initializers

### `init(clientCredentials:userCredentials:)`

``` swift
public init(clientCredentials: OAuthToken, userCredentials: OAuthToken? = nil) 
```

### `init(bearerToken:)`

``` swift
public init(bearerToken: String) 
```

## Properties

### `userCredentials`

``` swift
@Published public var userCredentials: OAuthToken?
```

### `bearerToken`

``` swift
@Published public var bearerToken: String?
```

## Methods

### `presentationAnchor(for:)`

``` swift
public func presentationAnchor(for session: ASWebAuthenticationSession) -> ASPresentationAnchor 
```
