***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick example
```bash
curl -X GET http://localhost:8045/domains/1 | python -mjson.tool

{
    "data": {
        "id": 1,
        "name": "europarl"
    },
    "status": 200
}
```

## Description
This method returns a domain metadata.

## Resource URL
http://localhost:8045/domains/:id

## Parameters
None. The id of the domain is specified directly in the URL.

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