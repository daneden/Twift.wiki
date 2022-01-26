# List.Expansions

Fields that can be expanded on the `List` type

``` swift
public enum Expansions: Expansion 
```

## Inheritance

[`Expansion`](./Expansion)

## Enumeration Cases

### `ownerId`

The User object for the list’s owner

``` swift
case ownerId(fields: Set<User.Field>)
```
