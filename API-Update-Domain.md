## Quick example
```bash
curl -X PUT http://localhost:8045/domains/1?name=NewName | python -mjson.tool

{
    "data": {
        "id": 1,
        "name": "NewName"
    },
    "status": 200
}
```

## Description
This method update and returns the domain metadata.

## Resource URL
http://localhost:8045/domains/:id

## Parameters
<table>
<tr>
  <td valign="top"><b>name</b></td>
  <td>The new name to assign to the Domain
      <br><br>Example: <i>NewName</i></td>
</tr>
</table>

## Response Fields
<table>
<tr>
  <td valign="top"><b>id</b></td>
  <td>The id of the domain.</td>
</tr>
<tr>
  <td valign="top"><b>name</b></td>
  <td>The name of the domain.</td>
</tr>
</table>