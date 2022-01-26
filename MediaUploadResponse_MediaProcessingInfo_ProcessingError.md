# MediaUploadResponse.MediaProcessingInfo.ProcessingError

An error associated with media processing

``` swift
public struct ProcessingError: Codable 
```

## Inheritance

`Codable`

## Properties

### `code`

The status code for this error

``` swift
public let code: Int
```

### `name`

The name of the error

``` swift
public let name: String
```

### `message`

A longer description of the processing error

``` swift
public let message: String?
```
