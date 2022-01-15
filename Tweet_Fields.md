# Tweet.Fields

Optional fields that can be requested for Tweet objects

``` swift
public enum Fields: String, Codable, CaseIterable 
```

## Inheritance

`CaseIterable`, `Codable`, `String`

## Enumeration Cases

### `attachments`

``` swift
case attachments
```

### `author_id`

``` swift
case author_id
```

### `context_annotations`

``` swift
case context_annotations
```

### `conversation_id`

``` swift
case conversation_id
```

### `created_at`

``` swift
case created_at
```

### `entities`

``` swift
case entities
```

### `geo`

``` swift
case geo
```

### `id`

``` swift
case id
```

### `in_reply_to_user_id`

``` swift
case in_reply_to_user_id
```

### `lang`

``` swift
case lang
```

### `non_public_metrics`

``` swift
case non_public_metrics
```

### `public_metrics`

``` swift
case public_metrics
```

### `organic_metrics`

``` swift
case organic_metrics
```

### `promoted_metrics`

``` swift
case promoted_metrics
```

### `possibly_sensitive`

``` swift
case possibly_sensitive
```

### `referenced_tweets`

``` swift
case referenced_tweets
```

### `reply_settings`

``` swift
case reply_settings
```

### `source`

``` swift
case source
```

### `text`

``` swift
case text
```

### `withheld`

``` swift
case withheld
```

## Properties

### `typicalCases`

All fields except for those that the Twitter API doesn't return after 90 days

``` swift
public static var typicalCases: [Fields] 
```
