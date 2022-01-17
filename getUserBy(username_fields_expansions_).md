# getUserBy(username:fields:expansions:)

Returns a variety of information about a single user specified by the requested username.

``` swift
public func getUserBy(username: String,
                        fields: Set<User.Fields> = [],
                        expansions: [User.Expansions] = []
  )
```

Equivalent to `GET /2/users/by/username/:username`.

## Parameters

  - username: The screen name of the user to lookup.
  - fields: Any additional fields to include on returned objects
  - expansions: Objects and their corresponding fields that should be expanded in the `includes` property

## Returns

A Twitter API response object containing the User and any pinned tweets
