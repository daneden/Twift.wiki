# getTweet(\_:fields:expansions:)

Returns a variety of information about a single Tweet specified by the requested ID.

``` swift
public func getTweet(_ tweetId: Tweet.ID,
                       fields: Set<Tweet.Fields> = [],
                       expansions: [Tweet.Expansions] = []
  )
```

## Parameters

  - tweetId: Unique identifier of the Tweet to request.
  - fields: A `RequestFields` object describing the fields to return on the returned Tweets and any included objects specified in `expansions`.
  - expansions: Expansions enable you to request additional data objects that relate to the originally returned Tweets. Submit a list of desired expansions in a comma-separated list without spaces. The ID that represents the expanded data object will be included directly in the Tweet data object, but the expanded object metadata will be returned within the includes response object, and will also include the ID so that you can match this data object to the original Tweet object.

## Returns

A response object containing the requested Tweet and additional data objects.
