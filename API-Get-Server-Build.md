***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick example
```bash
curl -X GET http://localhost:8045/_build | python -mjson.tool

{
    "data": {
        "number": "201701191452",
        "version": "0.14"
    },
    "status": 200
}
```

## Description
This method returns the information about the server build version.

## Resource URL
http://localhost:8045/_build

## Parameters
None.

## Response Fields
<table>
<tr>
  <td valign="top"><b>number</b></td>
  <td>A sequential value indicating the exact build number.<br>
      Currently it is implemented as an encoded timestamp: <i>yyyyMMddHHmm</i></td>
</tr>
<tr>
  <td valign="top"><b>version</b></td>
  <td>The version number of this build.</td>
</tr>
</table>