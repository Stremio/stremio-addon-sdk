## defineSkipsHandler

This method handles skips requests, which provide the recap, intro and outro segments of a video.

### Arguments:

`args` - request object; parameters defined below

### Returns:

A promise resolving to an object containing `{ skips: [] }` with an array of [Skip Objects](../responses/skips.md).

The resolving object can also include the following cache related properties:

- `{ cacheMaxAge: int }` (in seconds) which sets the `Cache-Control` header to `max-age=$cacheMaxAge` and overwrites the global cache time set in `serveHTTP` [options](../../README.md#servehttpaddoninterface-options)

- `{ staleRevalidate: int }` (in seconds) which sets the `Cache-Control` header to `stale-while-revalidate=$staleRevalidate`

- `{ staleError: int }` (in seconds) which sets the `Cache-Control` header to `stale-if-error=$staleError`


## Request Parameters

``type`` - type of the item that we're requesting skips for; e.g. `movie`, `series`, `channel`, `tv` (see [Content Types](../responses/content.types.md))

``id`` - string id of the video that we're requesting skips for (videoId); see [Meta Object](../responses/meta.md)

``extra`` - object that holds additional properties; parameters defined below

``config`` - object with user settings, see [Manifest - User Data](../responses/manifest.md#user-data)


## Extra Parameters

``duration`` - string specifying the duration of the video in **milliseconds**

``videoSize`` - string specifying the size of the video file in bytes

All extra parameters are optional and only sent when Stremio knows them. Use them to match the segments to the exact release of the video.


## Basic Example

```javascript
builder.defineSkipsHandler(function(args) {
    if (args.id === 'tt0898266:9:17') {
        return Promise.resolve({
            skips: [
                { type: 'recap', start: 0, end: 62000 },
                { type: 'intro', start: 95500, end: 185500 },
                { type: 'outro', start: 2541000 }
            ]
        })
    } else {
        // otherwise return no skips
        return Promise.resolve({ skips: [] })
    }
})
```

[Skip Object Definition](../responses/skips.md)
