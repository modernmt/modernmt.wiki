## Quick example

```
$> mmt stop -e MyFirstEngine
Halting engine "MyFirstEngine"...OK
```

## Description
This command stops a running engine.

## Usage
```
mmt stop [-h] [-e ENGINE] [-f]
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
  <td valign="top">The engine to stop. Default: <i>default</i><br><br>Example: <i>MyFirstEngine</i></td>
</tr>
<tr>
  <td valign="top"><b>--forced</b><br><b>-f</b><br><i>optional</i></td>
  <td valign="top">--</td>
  <td valign="top">Forced stop. <br> By default ModernMT will run a graceful shutdown trying to minimize the impact on the operations (i.e. fulfilling all pending translation requests before stopping the system). If this flag is specified the system will be forcefully halted. Default: <i>not forced</i></td>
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
  <td>Unexpected exception: Invalid engine name "MyThirdEngine", engine does not exist.</td>
</tr>
<tr>
  <td valign="top">Engine not running</td>
  <td valign="top">Unexpected exception: ModernMT engine "MyFirstEngine" is not running.</td>
</tr>
<tr>
  <td valign="top">Wrong parameter</td>
  <td valign="top">error: unrecognized arguments: WrongParameter</td>
</tr>
<tr>
  <td valign="top">Wrong value</td>
  <td valign="top">error: unrecognized arguments: WrongValue</td>
</tr>
</table>
