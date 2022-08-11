# Media

Media refers to any image, GIF, or video attached to a Tweet. The media object is not a primary object on any endpoint, but can be found and expanded in the Tweet object.

``` swift
public struct Media: Codable, Identifiable 
```

## Inheritance

`Codable`, [`Fielded`](./Fielded), `Identifiable`

## Nested Type Aliases

### `ID`

``` swift
public typealias ID = String
```

### `Field`

Additional fields that can be requested on the `Media` object

``` swift
public typealias Field = PartialKeyPath<Self>
```

## Properties

### `mediaKey`

Unique identifier of the expanded media content.

``` swift
public let mediaKey: ID
```

### `id`

A convenience accessor for the `mediaKey` property mapped to the more standard `id` key path

``` swift
public var id: ID 
```

### `type`

Type of media

``` swift
public let type: MediaType
```

### `durationMs`

Available when type is video. Duration in milliseconds of the video.

``` swift
public let durationMs: Int?
```

### `height`

Height of this content in pixels.

``` swift
public let height: Int?
```

### `nonPublicMetrics`

Non-public engagement metrics for the media content at the time of the request.
Requires user context authentication.

``` swift
public let nonPublicMetrics: Metrics?
```

### `organicMetrics`

Engagement metrics for the media content, tracked in an organic context, at the time of the request.
Requires user context authentication.

``` swift
public let organicMetrics: Metrics?
```

### `promotedMetrics`

Engagement metrics for the media content, tracked in a promoted context, at the time of the request.
Requires user context authentication.

``` swift
public let promotedMetrics: Metrics?
```

### `publicMetrics`

Public engagement metrics for the media content at the time of the request.

``` swift
public let publicMetrics: PublicMetrics?
```

### `width`

Width of this content in pixels.

``` swift
public let width: Int?
```

### `altText`

A description of an image to enable and support accessibility. Can be up to 1000 characters long. Alt text can only be added to images at the moment.

``` swift
public let altText: String?
```

### `previewImageUrl`

URL to the static placeholder preview of this content.

``` swift
public let previewImageUrl: URL?
```

### `url`

URL to the media content

``` swift
public let url: URL?
```

### `variants`

Each media object may have multiple display or playback variants, with different resolutions or formats

``` swift
public let variants: [Variant]?
```
