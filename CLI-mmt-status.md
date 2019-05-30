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
This command lists the available engines and the status of their components, which can be be **stopped** or **running**.

## Parameters
There are not parameters.


## Errors
<table>
<tr>
  <td valign="top" width="30%"><b>Situation</b></td>
  <td valign="top"><b>Error</b></td>
</tr>
<tr>
  <td valign="top">Wrong parameter</td>
  <td>mmt status: error: unrecognized arguments: WrongParameter</td>
</tr>
</table>


## Notes
* As explained [[here|CLI mmt start]], more engines can be running contemporarily, but the ports they used must be different.

