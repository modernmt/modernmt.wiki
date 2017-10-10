***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick example
```bash
curl -X GET http://localhost:8045/domains/imports/00000000-0000-0000-0000-000000000001 | python -mjson.tool

{
    "data": {
        "id": "00000000-0000-0000-0000-000000000001",
        "domain": 7,
        "size": 102,
        "progress": 0.43
    },
    "status": 200
}

```

## Description
This method returns an *Import Job* status.

## Resource URL
http://localhost:8045/domains/imports/:id

## Parameters
None. The id of the import job is specified directly in the URL.

## Response Fields
<table>
<tr>
  <td valign="top"><b>id</b></td>
  <td>The id of the import job. The id is a UUID (128-bit number).</td>
</tr>
<tr>
  <td valign="top"><b>domain</b></td>
  <td>The id of the domain that is receiving the updates.</td>
</tr>
<tr>
  <td valign="top"><b>size</b></td>
  <td>The number of translation units in this import job.</td>
</tr>
<tr>
  <td valign="top"><b>progress</b></td>
  <td>This value indicates the percentage of progress of the import job. A value of 1 (corresponding to 100%) indicates that the job is completed.</td>
</tr>
</table>