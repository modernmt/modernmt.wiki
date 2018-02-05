## Quick example
```bash
curl -X DELETE http://localhost:8045/memories/1 | python -mjson.tool

{
    "status": 200
}
```

## Description
This method deletes the specified memory and all its content.

## Resource URL
http://localhost:8045/memories/:id

## Parameters
None. The id of the memory is specified directly in the URL.

## Response Fields
None.