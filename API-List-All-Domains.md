
## Quick example
```bash
curl -X GET http://localhost:8045/memories | python -mjson.tool

{
    "data": [
        {"id": 1, "name": "europarl"},
        {"id": 2, "name": "ibm"},
        {"id": 3, "name": "microsoft"}
    ],
    "status": 200
}
```

## Description
This method returns all the memories in the system.

## Resource URL
http://localhost:8045/memories

## Parameters
None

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