# Tweet

``` swift
public struct Tweet: Codable, Identifiable 
```

## Inheritance

`Codable`, [`Expandable`](./Expandable), `Identifiable`, [`PrivateFielded`](./PrivateFielded)

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = String
```

### `Field`

Additional fields that can be requested for this Tweet

``` swift
public typealias Field = PartialKeyPath<Self>
```

## Properties

### `id`

The unique identifier of the represented Tweet

``` swift
public let id: ID
```

### `text`

The actual UTF-8 text of the Tweet.

``` swift
public let text: String
```

### `attachments`

Specifies the type of attachments (if any) present in this Tweet

``` swift
public let attachments: Attachments?
```

### `authorId`

The unique identifier of the User who posted this Tweet.

``` swift
public let authorId: User.ID?
```

### `conversationId`

The Tweet ID of the original Tweet of the conversation (which includes direct replies, replies of replies)

``` swift
public let conversationId: Tweet.ID?
```

### `createdAt`

Creation time of the Tweet

``` swift
public let createdAt: Date?
```

### `entities`

Entities which have been parsed out of the text of the Tweet.

``` swift
public let entities: Entities?
```

### `geo`

Contains details about the location tagged by the user in this Tweet, if they specified one.

``` swift
public let geo: Geo?
```

### `inReplyToUserId`

If the represented Tweet is a reply, this field will contain the original Tweet’s author ID. This will not necessarily always be the user directly mentioned in the Tweet.

``` swift
public let inReplyToUserId: User.ID?
```

### `lang`

Language of the Tweet, if detected by Twitter. Returned as a BCP47 language tag.

``` swift
public let lang: String?
```

### `nonPublicMetrics`

Non-public engagement metrics for the Tweet at the time of the request. Requires user context authentication.

``` swift
public let nonPublicMetrics: NonPublicMetrics?
```

### `organicMetrics`

Engagement metrics, tracked in an organic context, for the Tweet at the time of the request. Requires user context authentication.

``` swift
public let organicMetrics: OrganicMetrics?
```

### `possiblySensitive`

This field only surfaces when a Tweet contains a link. The meaning of the field doesn’t pertain to the Tweet content itself, but instead it is an indicator that the URL contained in the Tweet may contain content or media identified as sensitive content.

``` swift
public let possiblySensitive: Bool?
```

### `promotedMetrics`

Engagement metrics, tracked in a promoted context, for the Tweet at the time of the request. Requires user context authentication.

``` swift
public let promotedMetrics: PromotedMetrics?
```

### `publicMetrics`

Public engagement metrics for the Tweet at the time of the request.

``` swift
public let publicMetrics: PublicMetrics?
```

### `referencedTweets`

A list of Tweets this Tweet refers to. For example, if the parent Tweet is a Retweet, a Retweet with comment (also known as Quoted Tweet) or a Reply, it will include the related Tweet referenced to by its parent.

``` swift
public let referencedTweets: [ReferencedTweet]?
```

### `replySettings`

Shows you who can reply to a given Tweet.

``` swift
public let replySettings: ReplyAudience?
```

### `source`

The name of the app the user Tweeted from.

``` swift
public let source: String?
```

### `withheld`

When present, contains withholding details for withheld content.

``` swift
public let withheld: WithheldInformation?
```

### `publicFields`

Publicly-available fields

``` swift
public static var publicFields: Set<Field> = [
    \.attachments,
     \.authorId,
     \.conversationId,
     \.createdAt,
     \.entities,
     \.geo,
     \.inReplyToUserId,
     \.lang,
     \.publicMetrics,
     \.possiblySensitive,
     \.referencedTweets,
     \.replySettings,
     \.source,
     \.withheld
  ]
```

### `privateFields`

Fields that are only visible to the Tweet author or promoter

``` swift
public static var privateFields: Set<Field> = [
    \.nonPublicMetrics,
     \.organicMetrics,
     \.promotedMetrics
  ]
```
