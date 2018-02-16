## Quick example
```bash
curl -X PUT http://localhost:8045/memories/1?name=NewName | python -mjson.tool

{
    "data": {
        "id": 1,
        "name": "NewName"
    },
    "status": 200
}
```

## Description
This method updates and returns the memory metadata.

## Resource URL
http://localhost:8045/memories/:id

## Parameters
<table>
<tr>
  <td valign="top"><b>name</b></td>
  <td>The new name to assign to the Memory
      <br><br>Example: <i>NewName</i></td>
</tr>
</table>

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