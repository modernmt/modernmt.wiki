## Quick example
```bash
curl -X GET http://localhost:8045/memories/1 | python -mjson.tool

{
    "data": {
        "id": 1,
        "name": "europarl"
    },
    "status": 200
}
```

## Description
This method returns a memory metadata.

## Resource URL
http://localhost:8045/memories/:id

## Parameters
None. The id of the memory is specified directly in the URL.

## Response Fields
<table>
<tr>
  <td valign="top"><b>id</b></td>
  <td>The id of the memory.</td>
</tr>
<tr>
  <td valign="top"><b>name</b></td>
  <td>The name of the memory.</td>
</tr>
</table>