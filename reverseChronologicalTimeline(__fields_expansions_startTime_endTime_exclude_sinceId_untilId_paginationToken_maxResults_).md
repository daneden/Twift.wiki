# reverseChronologicalTimeline(\_:fields:expansions:startTime:endTime:exclude:sinceId:untilId:paginationToken:maxResults:)

``` swift
public func reverseChronologicalTimeline(_ userId: User.ID,
                                           fields: Set<Tweet.Field> = [],
                                           expansions: [Tweet.Expansions] = [],
                                           startTime: Date? = nil,
                                           endTime: Date? = nil,
                                           exclude: [TweetExclusion]? = nil,
                                           sinceId: Tweet.ID? = nil,
                                           untilId: Tweet.ID? = nil,
                                           paginationToken: String? = nil,
                                           maxResults: Int = 10
  )
```
