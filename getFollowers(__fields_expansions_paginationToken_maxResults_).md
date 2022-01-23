# getFollowers(\_:fields:expansions:paginationToken:maxResults:)

Returns a list of users who are followers of the specified user ID.

``` swift
public func getFollowers(_ userId: User.ID? = nil,
                           fields: Set<User.Field> = [],
                           expansions: [User.Expansions] = [],
                           paginationToken: String? = nil,
                           maxResults: Int = 100
  )
```

Equivalent to `GET /2/users/:id/followers`.

## Parameters

  - userId: The user ID whose followers you would like to retrieve. When set to `nil`, this method will try to use the currently-authenticated user's ID.
  - fields: Any additional fields to include on returned objects
  - expansions: Objects and their corresponding fields that should be expanded in the `includes` property
  - paginationToken: When iterating over pages of results, you can pass in the `nextToken` from the previously-returned value to get the next page of results
  - maxResults: The maximum number of results to fetch.

## Returns

A Twitter API response object containing an array of `User` structs and any pinned tweets in the `includes` property
