##Quick example
```
$> mmt status
[Engine: "default"]
    REST API:   stopped
    Cluster:    stopped
    Datastream: stopped
    Database:   stopped
[Engine: "MyFirstEngine"]
    REST API:   running - 8045/translate
    Cluster:    running - port 5016
    Datastream: running - localhost:9092
    Database:   running - localhost:9042
[Engine: "MySecondEngine"]
    REST API:   running - 18045/translate
    Cluster:    running - port 15016
    Datastream: running - localhost:19092
    Database:   running - localhost:19042
```

## Description
This command monitors the status of all available engines and of their components, which can be either **stopped** or **running**.

## Usage
```
mmt status [-h] [-e ENGINE]
```

## Optional Parameters
<table>
<tr>
  <td valign="top" width="15%"><b>Name</b></td>
  <td valign="top" width="15%"><b>Value Type</b></td>
  <td valign="top"><b>Description</b></td>
</tr>
<tr>
  <td valign="top"><b>--engine</b><br><b>-e</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">The engine to monitor. If no engine is specified all available engines are monitored. Default: <i>not specified</i><br><br>Example: <i>MyFirstEngine</i></td>
</tr>
<tr>
  <td valign="top"><b>--help</b><br><b>-h</b><br><i>optional</i></td>
  <td valign="top">--</td>
  <td valign="top">Show help message and exit.</td>
</tr>
</table>

## Errors
<table>
<tr>
  <td valign="top" width="30%"><b>Situation</b></td>
  <td valign="top"><b>Error</b></td>
</tr>
<tr>
  <td valign="top">Engine not existing</td>
  <td valign="top">ERROR Unexpected exception: Invalid engine name "WrongEngine", engine does not exist.</td>
</tr>
<tr>
  <td valign="top">Wrong parameter</td>
  <td valign="top">error: unrecognized arguments: WrongParameter</td>
</tr>
</table>


## Notes
* As explained [[here|CLI mmt start]], more engines can be running contemporarily, but the ports they used must be different.

