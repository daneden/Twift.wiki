# getPinnedLists(\_:fields:expansions:)

Returns all Lists a specified user has pinned.

``` swift
public func getPinnedLists(_ userId: User.ID? = nil,
                               fields: Set<List.Field> = [],
                               expansions: [List.Expansions] = []
  )
```

## Parameters

  - userId: The user ID whose pinned Lists you would like to retrieve. When set to `nil`, this method will try to use the currently-authenticated user's ID.
  - fields: Any additional fields to include on returned objects
  - expansions: Objects and their corresponding fields that should be expanded in the `includes` property

## Returns

A response object containing an array of lists pinned by the user, any requested expansions, and a meta object with pagination information
