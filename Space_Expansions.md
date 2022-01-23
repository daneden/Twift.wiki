# Space.Expansions

Available expansions for Spaces

``` swift
public enum Expansions: Expansion 
```

## Inheritance

[`Expansion`](./Expansion)

## Enumeration Cases

### `hostIds`

Expands the specified fields on the Users associated with the host IDs

``` swift
case hostIds(_ fields: Set<User.Field>)
```

### `creatorId`

Expands the specified fields on the User associated with the creator ID

``` swift
case creatorId(_ fields: Set<User.Field>)
```

### `speakerIds`

Expands the specified fields on the Users associated with the speaker IDs

``` swift
case speakerIds(_ fields: Set<User.Field>)
```

### `mentionedUserIds`

Expands the specified fields on the Users associated with the mentioned user IDs

``` swift
case mentionedUserIds(_ fields: Set<User.Field>)
```

### `topics`

``` swift
case topics(_ fields: Set<Topic.Field>)
```
