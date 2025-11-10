

## Sequence diagram

```mermaid
sequenceDiagram
   external-client ->> Cloudflare-worker: requests a signed url to upload user video.   
   Note over Cloudflare-worker: creates new entry in kv and stores video uid
   Cloudflare-worker -->> external-client: returns signed url to upload video.
   external-client ->> Cloudflare-streams: starts uloading video (This would happen even before the user clicks on the upload button)
    alt user uploads video
        external-client ->> Cloudflare-worker: sends metadata of video along with user delegated identity
        Note over Cloudflare-worker: stores the video metadata in kv for the video uid.
        Cloudflare-streams ->> Cloudflare-worker: sends request to mark video as ready
        Note over Cloudflare-worker: adds video to canisters using users delegated identity and emits respective events.
    else user cancels upload
        Note over Cloudflare-worker: deletes kv storage after 30 days and deletes video.
    end
   
```


## Base url
`https://yral-upload-video.go-bazzinga.workers.dev/`

## Endpoints

### GET /get_upload_url [deprecated]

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

### GET /get_upload_url_v2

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
    "watermark": null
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


### POST /mark_post_as_published

Updates metadata and marks post ready to be uploaded to canisters.

```js
{
  "post_id": "12345",                          // Unique identifier for the video
  "delegated_identity_wire": <Delegated-Identity-Wire>
}
```

Example Response:

```js
{
  "message": null/String,
  "success": Bool,
  "data": {}/null
}
```
