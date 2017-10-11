## Quick example
```bash
curl -X GET http://localhost:8045/ | python -mjson.tool

{
    "data": {
        "build": {
            "number": 201710110716,
            "version": "2.0"
        },
        "cluster": {
            "nodes": [
                {
                    "channels": {
                        "0": 7070,
                        "1": 0
                    },
                    "languages": [
                        {
                            "source": "en",
                            "target": "it"
                        }
                    ],
                    "status": "READY",
                    "uuid": "b66b1137-e4ba-41e3-81ed-c668191894de"
                }
            ]
        }
    },
    "status": 200
}
```

## Description
This method returns information about the server medatata, including the MMT build version and the current MMT cluster topology.

## Resource URL
http://localhost:8045/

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
<tr>
  <td valign="top"><b>channels</b></td>
  <td>The current offset of this Node for every DataChannel.</td>
</tr>
<tr>
  <td valign="top"><b>languages</b></td>
  <td>The langauges supported by a node</td>
</tr>
<tr>
  <td valign="top"><b>status</b></td>
  <td>The node status. When a node is operating normally the status is <i>READY</i>.</td>
</tr>
<tr>
  <td valign="top"><b>uuid</b></td>
  <td>An unique id of the node within the cluster.</td>
</tr>
</table>