## Quick example
```bash

curl -X POST http://localhost:8045/memories -d "name=NewMemory" | python -mjson.tool

{
    "data": {
        "id": 4,
        "name": "NewMemory"
    },
    "status": 200
}
```

## Description
This method creates a brand new empty memory.

## Resource URL
http://localhost:8045/memories

## Parameters
<table>
<tr>
  <td valign="top"><b>name</b></td>
  <td>The memory name.
      <br><br>Example: <i>NewMemory</i></td>
</tr>
</table>

## Response Fields
<table>
<tr>
  <td valign="top"><b>id</b></td>
  <td>The id of the memory just created.</td>
</tr>
<tr>
  <td valign="top"><b>name</b></td>
  <td>The name of the memory.</td>
</tr>
</table>