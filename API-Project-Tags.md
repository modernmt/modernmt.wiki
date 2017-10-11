***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick example
```bash
curl -X GET http://localhost:8045/tags-projection \
     -d "source=en" \ 
     -d "target=it" \
     -d "text=<br>This is <b>a</b> test<br>." \
     -d "translation=Questo è un test." \
     | python -mjson.tool

{
    "data": {
        "translation": "<br>Questo \u00e8 <b>un</b> test<br>."
    },
    "status": 200
}
```

## Description
This method takes as input a source sentence and its translation and gives as output the translation with the tags projected from the source sentence.

## Resource URL
http://localhost:8045/tags-projection

## Parameters
<table>
<tr>
  <td valign="top"><b>source</b></td>
  <td>The language tag of the source language. (RFC-3066)
      <br><br>Example: <i>en</i></td>
</tr>
<tr>
  <td valign="top"><b>target</b></td>
  <td>The language tag of the target language. (RFC-3066)
      <br><br>Example: <i>it</i></td>
</tr>

<tr>
  <td valign="top"><b>text</b></td>
  <td>The source sentence.
      <br><br>Example: <i>&lt;br&gt;This is &lt;b&gt;a&lt;/b&gt; test&lt;br&gt;.</i></td>
</tr>
<tr>
  <td valign="top"><b>translation</b></td>
  <td>The raw translation without XML tags.
      <br><br>Example: <i>Questo è un test.</i></td>
</tr>
<tr>
  <td valign="top"><b>symmetrization</b><br><i>optional</i></td>
  <td>Possible values are `intersect`, `union`, `grow_diagonal_final_and` (default option) and `grow_diagonal`.
      <br><br>Example: <i>union</i></td>
</tr>
</table>

## Response Fields
<table>
<tr>
  <td valign="top"><b>translation</b></td>
  <td>The translation with the XML tags projected from the source sentence.</td>
</tr>
</table>