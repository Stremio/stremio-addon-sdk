## Skip Object

Used as a response for [`defineSkipsHandler`](../requests/defineSkipsHandler.md)

``type`` - **required** - string, the segment type, can be either `recap`, `intro` or `outro`

``start`` - **required** - integer, start of the segment in milliseconds

``end`` - **required** for `recap` and `intro`, **optional** for `outro` - integer, end of the segment in milliseconds; omitting it for an `outro` means it lasts until the end of the video


### Example

```json
{
  "skips": [
    { "type": "recap", "start": 0, "end": 62000 },
    { "type": "intro", "start": 95500, "end": 185500 },
    { "type": "outro", "start": 2541000 }
  ]
}
```
