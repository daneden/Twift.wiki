# upload(mediaData:mimeType:)

Uploads media data and returns an ID string that can be used to attach media to Tweets

``` swift
public func upload(mediaData: Data, mimeType: Media.MimeType)
```

## Parameters

  - mediaData: The media data to upload
  - mimeType: The type of media you're uploading

## Returns

A `MediaUploadResponse` object containing information about the uploaded media, including its `mediaIdString`, which is used to attach media to Tweets
