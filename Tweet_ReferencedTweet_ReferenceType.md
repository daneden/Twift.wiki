# Tweet.ReferencedTweet.ReferenceType

The type of reference for referenced Tweets

``` swift
public enum ReferenceType: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `quoted`

The referenced Tweet was quoted in the author's Tweet

``` swift
case quoted
```

### `repliedTo`

The author's Tweet was a reply to the referenced Tweet

``` swift
case repliedTo = "replied_to"
```

### `retweeted`

``` swift
case retweeted
```
