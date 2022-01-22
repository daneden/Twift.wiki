# Twift

``` swift
@MainActor
public class Twift: NSObject, ObservableObject 
```

## Inheritance

`NSObject`, `ObservableObject`

## Initializers

### `init(_:)`

Initialise an instance with the specified authentication type

``` swift
public init(_ authenticationType: AuthenticationType) 
```

## Properties

### `authenticationType`

The type of authentication access for this Twift instance

``` swift
public let authenticationType: AuthenticationType
```
