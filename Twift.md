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
public init(clientCredentials: OAuthCredentials, userCredentials: OAuthCredentials? = nil) 
```

### `init(bearerToken:)`

``` swift
public init(bearerToken: String) 
```

## Properties

### `userCredentials`

``` swift
@Published public var userCredentials: OAuthCredentials?
```

### `bearerToken`

``` swift
@Published public var bearerToken: String?
```

## Methods

### `presentationAnchor(for:)`

Inherited from ASWebAuthenticationPresentationContextProviding.presentationAnchor(for:​).

``` swift
public func presentationAnchor(for session: ASWebAuthenticationSession) -> ASPresentationAnchor 
```
