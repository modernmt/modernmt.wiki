***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick example
```bash
curl -X GET http://localhost:8045/domains | python -mjson.tool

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
This method returns all the domains in the system.

## Resource URL
http://localhost:8045/domains

## Parameters
None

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