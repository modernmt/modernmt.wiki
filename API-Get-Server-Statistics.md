## Quick example
```bash
curl -X GET http://localhost:8045/_stat | python -mjson.tool

{
    "data": {
        "cluster": {
            "nodes": [
                {
                    "channelsPositions": {"0": 0, "1": 0},
                    "status": "READY",
                    "uuid": "96ac510a-f75f-4f0a-b4c7-a24a953cc4a6"
                }
            ]
        }
    },
    "status": 200
}

```

## Description
This method returns a set of statistics of the server node. It's currently limited to the description of the cluster nodes.

## Resource URL
http://localhost:8045/_stat

## Parameters
None.

## Response Fields
<table>
<tr>
  <td valign="top"><b>nodes</b></td>
  <td>A collection of all the nodes inside the cluster.</td>
</tr>
</table>

### Node Fields
                    "channelsPositions": {"0": 0, "1": 0},
                    "status": "READY",
                    "uuid": "96ac510a-f75f-4f0a-b4c7-a24a953cc4a6"
<table>
<tr>
  <td valign="top"><b>channelsPositions</b></td>
  <td>The current offset of this Node for every DataChannel.</td>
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