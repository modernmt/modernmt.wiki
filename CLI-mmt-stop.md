## Quick example

```
$> mmt stop -e MyFirstEngine
Halting engine "MyFirstEngine"...OK
```

## Description
This command stops a running engine.

## Parameters
<table>
<tr>
  <td valign="top"><b>--engine</b><br><b>-e</b><br><i>optional</i></td>
  <td>The engine to stop. Default: *default*<br><br>Example: <i>MyFirstEngine</i></td>
</tr>
</table>

## Errors
<table>
<tr>
  <td valign="top">engine does not exist</td>
  <td>Unexpected exception: Invalid engine name "MyThirdEngines", engine does not exist.</td>
</tr>
<tr>
  <td valign="top">engine is not running</td>
  <td>Unexpected exception: ModernMT engine "default" is not running.</td>
</tr>
</table>
