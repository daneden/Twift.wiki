# getFollowedLists(\_:fields:expansions:paginationToken:maxResults:)

Returns all Lists a specified user follows.

``` swift
public func getFollowedLists(_ userId: User.ID? = nil,
                               fields: Set<List.Field> = [],
                               expansions: [List.Expansions],
                               paginationToken: String? = nil,
                               maxResults: Int = 100
  )
```

## Parameters

  - userId: The user ID whose followed Lists you would like to retrieve. When set to `nil`, this method will try to use the currently-authenticated user's ID.
  - fields: Any additional fields to include on returned objects
  - expansions: Objects and their corresponding fields that should be expanded in the `includes` property
  - paginationToken: When iterating over pages of results, you can pass in the `nextToken` from the previously-returned value to get the next page of results
  - maxResults: The maximum number of results to fetch.

## Returns

A response object containing an array of lists followed by the user, any requested expansions, and a meta object with pagination information
