**[to be completed]**

## Quick examples

### Example 1
```
$> mmt translate -s en -t it -e MyFirstEngine "This is just an example."
Questo è solo un esempio.
```

### Example 2
```
$> mmt translate -s en -t it -e MyFirstEngine
dernMT Translate command line
>> No context provided.
....
```
it waits for your input though the shell.


## Description
This command translates a text.

## Usage
```
mmt translate [-h] [-s SOURCE_LANGUAGE] [-t TARGET_LANGUAGE]
                     [--context CONTEXT] [--context-file CONTEXT_FILE]
                     [--context-vector CONTEXT_VECTOR] [-e ENGINE] [--batch]
                     [--xliff]
                     [TEXT]
```
## Positional Parameters
<table>
<tr>
  <td valign="top" width="20%"><b>Name</b></td>
  <td><b>Description</b></td>
</tr>
<tr>
  <td valign="top">TEXT<br><i>optional</i></td>
  <td>The text to be translated. If not given, the text is read from stdin.</td>
</tr>
</table>

## Optional Parameters
<table>
<tr>
  <td valign="top" width="20%"><b>Name</b></td>
  <td valign="top" width="15%"><b>Value Type</b></td>
  <td><b>Description</b></td>
</tr>
<tr>
  <td valign="top"><b>--engine</b><br><b>-e</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td>The engine to translate. Default: <i>default</i><br><br>Example: <i>MyFirstEngine</i></td>
</tr>
<tr>
  <td valign="top"><b>--source</b><br><b>-s</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td>The source language in [[ISO 639-1|https://www.loc.gov/standards/iso639-2/php/English_list.php]] format. Can be omitted if engine is monolingual. <br><br>Example: <i>en</i> or <i>en-UK</i></td>
</tr>
<tr>
  <td valign="top"><b>--target</b><br><b>-t</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td>The target language in [[ISO 639-1|https://www.loc.gov/standards/iso639-2/php/English_list.php]] format. Can be omitted if engine is monolingual. <br><br>Example: <i>it</i> or <i>pt-BR</i></td>
</tr>
<tr>
  <td valign="top"><b>--context</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td>A string to be used as translation context. Default: <i>not set</i><br><br>Example: <i>"This is my contextual text."</i></td>
</tr>
<tr>
  <td valign="top"><b>--context-file</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td>A local file to be used as translation context. Default: <i>not set</i><br><br>Example: <i>MyContextFile.txt</i></td>
</tr>
<tr>
  <td valign="top"><b>--context-vector</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td>The context vector used for adaptation. It must be formatted as a comma-separated sequence of pairs like <i>memory:score</i>. Default: <i>not set</i><br><br>Example: <i>1:1.0,2:0.5,7:1.0</i></td>
</tr>
<tr>
  <td valign="top"><b>--batch</b><br><i>optional</i></td>
  <td valign="top">--</td>
  <td>If set, the whole stdin is read before sending translation requests to MMT. This can be used to execute translation in parallel for a faster translation. Default: <i>not set</i><br><br></td>
</tr>
<tr>
  <td valign="top"><b>--xliff</b><br><i>optional</i></td>
  <td valign="top">--</td>
  <td>If set, the input is a XLIFF file. Default: <i>not set</i><br><br></td>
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
  <td valign="top" width="30%"></td>
  <td valign="top"></td>
</tr>
<tr>
  <td valign="top" width="30%"></td>
  <td valign="top"></td>
</tr>
<tr>
  <td valign="top" width="30%">Engine not running</td>
  <td valign="top">Unexpected exception: ModernMT engine "MyFirstEngine" is not running.</td>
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

