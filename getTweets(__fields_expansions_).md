# getTweets(\_:fields:expansions:)

Returns a variety of information about the Tweet specified by the requested ID or list of IDs.

``` swift
public func getTweets(_ tweetIds: [Tweet.ID],
                        fields: Set<Tweet.Fields> = [],
                        expansions: [Tweet.Expansions] = []
  )
```

## Parameters

  - tweetIds: A comma separated list of Tweet IDs. Up to 100 are allowed in a single request.
  - fields: A `RequestFields` object describing the fields to return on the returned Tweets and any included objects specified in `expansions`.
  - expansions: Expansions enable you to request additional data objects that relate to the originally returned Tweets. Submit a list of desired expansions in a comma-separated list without spaces. The ID that represents the expanded data object will be included directly in the Tweet data object, but the expanded object metadata will be returned within the includes response object, and will also include the ID so that you can match this data object to the original Tweet object.

## Returns

A response object containing the requested Tweets and additional data objects.
