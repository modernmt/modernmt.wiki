***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick example
```bash
curl -X POST http://localhost:8045/domains -d "name=MyDomain" | python -mjson.tool

{
    "data": {
        "id": 4,
        "name": "MyDomain"
    },
    "status": 200
}
```

## Description
This method creates a brand new empty domain.

## Resource URL
http://localhost:8045/domains

## Parameters
<table>
<tr>
  <td valign="top"><b>name</b></td>
  <td>The domain name.
      <br><br>Example: <i>MyDomain</i></td>
</tr>
</table>

## Response Fields
<table>
<tr>
  <td valign="top"><b>id</b></td>
  <td>The id of the domain just created.</td>
</tr>
<tr>
  <td valign="top"><b>name</b></td>
  <td>The name of the domain.</td>
</tr>
</table>