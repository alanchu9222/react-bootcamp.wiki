* Error when testing mongodb Web Hook for PUT:
```
{
    "error": "TypeError: invalid character '}' looking for beginning of object key string",
    "error_code": "FunctionExecutionError",
    "link": "https://stitch.mongodb.com/groups/5d50fe40ff7a25b2e8889b0d/apps/5db26fd51085a93f39191d00/logs?co_id=5db511e3d757deea8bea4030"
}
```
* Solution: Validate the json using [jsonlint](https://jsonlint.com/)
* A malformed JSON input to the http PUT request can result in this error