## Endpoints

## Base url
`https://yral-upload-video.go-bazzinga.workers.dev/`


### GET /get_upload_url

Retrieves an upload URL for video uploads.

Example Response 

```js
{
  "message": "Upload URL retrieved successfully",
  "success": true,
  "data": {
    "scheduledDeletion": "2025-04-10T00:00:00Z",  // Optional: when the upload URL will expire
    "uid": "12345",                                // Optional: unique identifier for the upload session
    "uploadURL": "https://upload.example.com/12345", // Optional: URL to upload the video
    "watermark": {
      "created": "2025-03-01T12:00:00Z",         // Optional: timestamp when the watermark was created
      "downloadedFrom": "https://watermark.example.com", // Optional: source URL of the watermark
      "height": 100.0,                             // Optional: height of the watermark in pixels
      "name": "Sample Watermark",                 // Optional: name of the watermark
      "opacity": 0.75,                            // Optional: opacity level (0.0 to 1.0)
      "padding": 10.0,                            // Optional: padding around the watermark
      "position": "bottom-right",                // Optional: position on the video (e.g., top-left, bottom-right)
      "scale": 1.0,                               // Optional: scaling factor for the watermark
      "size": 50.0,                               // Optional: size of the watermark in pixels
      "uid": "watermark-67890"                   // Optional: unique ID for the watermark
    }
  }
}
```


### POST /update_metadata

Updates metadata and marks post ready to be uploaded to canisters.

```js
{
  "video_uid": "12345",                          // Unique identifier for the video
  "delegated_identity_wire": <Delegated-Identity-Wire>
  "meta": {
    "title": "My Vacation Video",
    "description": "A fun trip to the mountains",
    "tags": "vacation, mountains, adventure"
  },
  "post_details": <PostDetailsFromFrontend>
}
```

Example Response:

```js
{
  "message": "Metadata updated successfully",
  "success": true,
  "data": {}
}
```


