# Media.Fields

Additional fields that can be requested for media objects

``` swift
public enum Fields: String, Codable, CaseIterable, Field 
```

## Inheritance

`CaseIterable`, `Codable`, [`Field`](./Field), `String`

## Enumeration Cases

### `height`

``` swift
case height
```

### `width`

``` swift
case width
```

### `altText`

``` swift
case altText = "alt_text"
```

### `previewImageUrl`

``` swift
case previewImageUrl = "preview_image_url"
```

### `nonPublicMetrics`

``` swift
case nonPublicMetrics = "non_public_metrics"
```

### `publicMetrics`

``` swift
case publicMetrics = "public_metrics"
```

### `durationMs`

``` swift
case durationMs = "duration_ms"
```

### `url`

``` swift
case url
```

### `organicMetrics`

``` swift
case organicMetrics = "organic_metrics"
```

### `promotedMetrics`

``` swift
case promotedMetrics = "promoted_metrics"
```
