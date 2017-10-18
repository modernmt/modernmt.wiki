## Quick example
```bash
curl -X GET -H "MMT-apiKey:<my_api_key>" http://api.modernmt.eu/memories/imports/00000000-0000-0000-0000-000000000001 | python -mjson.tool

{
    "data": {
        "begin": 0,
        "dataChannel": 0,
        "end": 50487,
        "id": "00000000-0000-0000-0000-000000000001",
        "memory": 7,
        "progress": 0.43
        "size": 50488
    },
    "status": 200
}
```

## Description
This method returns an *Import Job* status.

## Resource URL
http://localhost:8045/memories/imports/:id

## Parameters
None. The id of the import job is specified directly in the URL.

## Response Fields
<table>
<tr>
  <td valign="top"><b>id</b></td>
  <td>The id of the import job. The id is a UUID (128-bit number).</td>
</tr>
<tr>
  <td valign="top"><b>memory</b></td>
  <td>The id of the memory that is receiving the updates.</td>
</tr>
<tr>
  <td valign="top"><b>dataChannel</b></td>
  <td>The id of the data channel where this contribution was written by MMT</td>
</tr>
<tr>
  <td valign="top"><b>begin</b></td>
  <td>The start position of this contribution in the data channel.</td>
</tr>
<tr>
  <td valign="top"><b>end</b></td>
  <td>The end position of this contribution in the data channel.</td>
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