**[to be completed]**


## Quick examples

### Example 1
```

$> mmt evaluate -e MyFirstEngine --path MyTestBenchmark
============== EVALUATION ==============

Testing on 1147 lines:

(1/5) Translating with ModernMT...                               DONE in 2m 41s
(2/5) Translating with Google Translate...                       DONE in 0s
(3/5) Preparing data for scoring...                              DONE in 0s
(4/5) Scoring with Matecat Post-Editing Score...                 DONE in 2s
(5/5) Scoring with BLEU Score...                                 DONE in 0s

=============== RESULTS ================

Matecat Post-Editing Score:
  ModernMT            : 63.7 (Winner)

BLEU Score:
  ModernMT            : 38.9 (Winner)

Translation Speed:
  ModernMT            : 0.14s per sentence

```
It requires that the directory `MyTestBenchmark` contains both source input and reference translations.

## Description
This command evaluates the performance of the engine on a test set; hence, the reference translations must be available.

## Usage
```
mmt evaluate [-h] [-s SOURCE_LANGUAGE] [-t TARGET_LANGUAGE]
                    [--path CORPORA] [-e ENGINE] [--gt-key GT_API_KEY]
                    [--human-eval OUTPUT] [-d] [--context CONTEXT]
                    [--context-file CONTEXT_FILE]
                    [--context-vector CONTEXT_VECTOR]
```


## Optional Parameters
<table>
<tr>
  <td valign="top" width="20%"><b>Name</b></td>
  <td valign="top" width="15%"><b>Value Type</b></td>
  <td valign="top"><b>Description</b></td>
</tr>
<tr>
  <td valign="top"><b>--path</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">The path to the test corpora. Default: <i>the automatically extracted sample</i> (see [[mmt create|CLI mmt create]]<br><br>Example: <i>MyTestBenchmark</i></td>
</tr>
<tr>
  <td valign="top"><b>--engine</b><br><b>-e</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">The engine to use. Default: <i>default</i><br><br>Example: <i>MyFirstEngine</i></td>
</tr>
<tr>
  <td valign="top"><b>--source</b><br><b>-s</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">The source language in [[ISO 639-1|https://www.loc.gov/standards/iso639-2/php/English_list.php]] format. Can be omitted if engine is monolingual. <br><br>Example: <i>en</i> or <i>en-UK</i></td>
</tr>
<tr>
  <td valign="top"><b>--target</b><br><b>-t</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">The target language in [[ISO 639-1|https://www.loc.gov/standards/iso639-2/php/English_list.php]] format. Can be omitted if engine is monolingual. <br><br>Example: <i>it</i> or <i>pt-BR</i></td>
</tr>
<tr>
  <td valign="top"><b>--context</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">A string to be used as translation context. Default: <i>not set</i><br><br>Example: <i>"This is my contextual text."</i></td>
</tr>
<tr>
  <td valign="top"><b>--context-file</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">A local file to be used as translation context. Default: <i>not set</i><br><br>Example: <i>MyContextFile.txt</i></td>
</tr>
<tr>
  <td valign="top"><b>--context-vector</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">The context vector used for adaptation. It must be formatted as a comma-separated sequence of pairs like <i>memory:score</i>. Default: <i>not set</i><br><br>Example: <i>1:1.0,2:0.5,7:1.0</i></td>
</tr>
<tr>
  <td valign="top"><b>--debug</b><br><b>-d</b><br><i>optional</i></td>
  <td valign="top">--</td>
  <td valign="top">If set, prevents temporary files to be removed after execution. Default: <i>not set</i></td>
</tr>
<tr>
  <td valign="top"><b>--human-eval</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">The output folder for the tab-spaced files needed to setup a Human Evaluation benchmark. Default: <i>not set</i></td>
</tr>
<tr>
  <td valign="top"><b>--gt-key</b><br><i>optional</i></td>
  <td valign="top">string</td>
  <td valign="top">A custom Google Translate API Key to use for evaluating GT performance. If not set, a default quota-limited key is used. If set to "none", GT performance is not computed. Default: <i>not set</i></td>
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
  <td valign="top">Wrong parameter</td>
  <td valign="top">error: unrecognized arguments: WrongParameter</td>
</tr>
<tr>
  <td valign="top">Wrong value</td>
  <td valign="top">error: unrecognized arguments: WrongValue</td>
</tr>
</table>


