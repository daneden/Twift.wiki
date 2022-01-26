# MediaUploadResponse.MediaProcessingInfo.State

``` swift
public enum State: String, Codable 
```

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `pending`

The media is queued to be processed

``` swift
case pending
```

### `inProgress`

The media is currently being processed

``` swift
case inProgress = "in_progress"
```

### `failed`

The media could not be processed

``` swift
case failed
```

### `succeeded`

The media was successfully processed and is ready to be attached to a Tweet

``` swift
case succeeded
```
