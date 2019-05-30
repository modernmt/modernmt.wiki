## Quick example

```
$> mmt start -e MyFirstEngine
Halting engine "MyFirstEngine"...OK
```

## Description
This command starts an engine.

## Parameters
<table>
<tr>
  <td valign="top" width="20%"><b>Name</b></td>
  <td valign="top" width="15%"><b>Value Type</b></td>
  <td><b>Description</b></td>
</tr>
<tr>
  <td valign="top"><b>--engine</b><br><b>-e</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td>The engine to start. Default: <i>default</i><br><br>Example: <i>MyFirstEngine</i></td>
</tr>
<tr>
  <td valign="top"><b>--verbosity</b><br><b>-v</b><br><i>optional</i></td>
  <td valign="top">int</td>
  <td>Log verbosity, with values ranging from 0 (only severe errors) to 3 (finest logging). Default: <i>0</i><br><br>Example: <i>MyFirstEngine</i></td>
</tr>
<tr>
  <td valign="top"><b>----api-port</b><br><b>-a</b><br><i>optional</i></td>
  <td valign="top">int</td>
  <td>The public REST Api port. Default: <i>8045</i><br><br>Example: <i>18045</i></td>
</tr>
<tr>
  <td valign="top"><b>--datastream-port</b><br><i>optional</i></td>
  <td valign="top">int</td>
  <td>The network port used internally by the cluster for communication between Cluster nodes. Default: <i>5016</i><br><br>Example: <i>15016</i></td>
</tr>
<tr>
  <td valign="top"><b>--db-port</b><br><i>optional</i></td>
  <td valign="top">int</td>
  <td>The network port used by the DB, currently implemented with Cassandra. Default: <i>9042</i><br><br>Example: <i>19042</i></td>
</tr>
<tr>
  <td valign="top"><b>--join-leader</b><br><i>optional</i></td>
  <td valign="top">IP address</td>
  <td>use this option to join this node to an existent cluster. The value is the IP of the remote host to connect to. Default: <i>not set</i></td>
</tr>
<tr>
  <td valign="top"><b>--remote-debug</b><br><b>-d</b><br><i>optional</i></td>
  <td valign="top">--</td>
  <td>Setting this option allows Java to connect for remote debug (intended only for development purpose). Default: <i>not set</i></td>
</tr>
<tr>
  <td valign="top"><b>--log-file</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td>Custom location for node log file. Default: <i>not set</i><br><br>Example: <i>/MyPath/myFirstEngine.log</i></td>
</tr>
<tr>
  <td valign="top"><b>--help</b><br><b>-h</b><br><i>optional</i></td>
  <td valign="top">--</td>
  <td>Show help message and exit.</td>
</tr>
</table>

## Errors
<table>
<tr>
  <td valign="top" width="30%"><b>Situation</b></td>
  <td valign="top"><b>Error</b></td>
</tr>
<tr>
  <td valign="top" width="30%">Engine not existing</td>
  <td valign="top">ERROR Unexpected exception: Invalid engine name "ddd", engine does not exist.</td>
</tr>
<tr>
  <td valign="top" width="30%">Engine already running</td>
  <td valign="top">ERROR Unexpected exception: ModernMT engine "default" is already running.</td>
</tr>
<tr>
  <td valign="top">Wrong parameter</td>
  <td>error: unrecognized arguments: WrongParameter</td>
</tr>
<tr>
  <td valign="top">Wrong value</td>
  <td>error: unrecognized arguments: WrongValue</td>
</tr>
</table>
