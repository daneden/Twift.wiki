# getUser(\_:fields:expansions:)

Returns a variety of information about a single user specified by the requested ID.

``` swift
public func getUser(_ userId: User.ID,
                      fields: Set<User.Fields> = [],
                      expansions: [User.Expansions] = []
  )
```

Equivalent to `GET /2/users/:id`.

## Parameters

  - userId: The ID of the user to lookup.
  - fields: Any additional fields to include on returned objects
  - expansions: Objects and their corresponding fields that should be expanded in the `includes` property

## Returns

A Twitter API response object containing the User and any pinned tweets
