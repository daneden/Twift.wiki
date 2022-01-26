# List

The list object contains Twitter Lists metadata describing the referenced List. The List object is the primary object returned in the List lookup endpoint.

``` swift
public struct List: Codable, Identifiable 
```

## Inheritance

`Codable`, [`Expandable`](./Expandable), [`Fielded`](./Fielded), `Identifiable`

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = String
```

### `Field`

Additional fields that can be requested on the `List` object

``` swift
public typealias Field = PartialKeyPath<Self>
```

## Properties

### `id`

The unique identifier of this List.

``` swift
public let id: ID
```

### `name`

The name of the List, as defined when creating the List.

``` swift
public let name: String
```

### `createdAt`

The UTC datetime that the List was created on Twitter.

``` swift
public let createdAt: Date?
```

### `description`

A brief description to let users know about the List.

``` swift
public let description: String?
```

### `followerCount`

Shows how many users follow this List

``` swift
public let followerCount: Int?
```

### `memberCount`

Shows how many members are part of this List.

``` swift
public let memberCount: Int?
```

### `` `private` ``

Indicates if the List is private.

``` swift
public let `private`: Bool?
```

### `ownerId`

Unique identifier of this List's owner.

``` swift
public let ownerId: User.ID?
```
