***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick example
```bash
curl -X GET http://localhost:8045/translate \
     -d "q=This is an <b>example</b>" \
     -d "context=Mr President" \
     | python -mjson.tool

{
    "data": {
        "contextVector": [
            {"domain": {"id": 1, "name": "europarl"}, "score": 0.13375875},
            {"domain": {"id": 2, "name": "ibm"}, "score": 0.008800022}
        ],
        "decodingTime": 75,
        "sourceWordCount": 4,
        "targetWordCount": 5,
        "translation": "Si tratta di un <b>esempio</b>"
    },
    "status": 200
}
```

## Description
This method returns the translation of the provided text. The text is XML encoded and *can contain XML Tags*. Because each MMT Engine supports only one language pair in one direction, you don't need to specify the source and target languages.

## Resource URL
http://localhost:8045/translate

## Parameters
<table>
<tr>
  <td valign="top"><b>q</b></td>
  <td>The text to translate in XML format (XML tags accepted, text must be XML-encoded)
      <br><br>Example: <i>This is an &lt;b&gt;example&lt;/b&gt;</i></td>
</tr>
<tr>
  <td valign="top"><b>context</b><br><i>optional</i></td>
  <td>The context text to be used to translate the sentence.
      <br><br>Example: <i>Mr President</i></td>
</tr>
<tr>
  <td valign="top"><b>context_limit</b><br><i>optional</i></td>
  <td>The maximum number of domains in the Context Vector used for the translation, default is 10.
      <br><br>Example: <i>3</i></td>
</tr>
<tr>
  <td valign="top"><b>context_vector</b><br><i>optional</i></td>
  <td>The exact Context Vector to be used in a comma-separated key-value pairs `id1:score1,id2:score2,..`.
      <br><br>Example: <i>1:0.34,3:0.045</i></td>
</tr>
<tr>
  <td valign="top"><b>nbest</b><br><i>optional</i></td>
  <td>If major than zero, a list of the top n-best translations is returned. Default is 0.
      <br><br>Example: <i>10</i></td>
</tr>
</table>

## Response Fields
<table>
<tr>
  <td valign="top"><b>translation</b></td>
  <td>The translation of the input sentence.</td>
</tr>
<tr>
  <td valign="top"><b>decodingTime</b></td>
  <td>The decoding time expressed in milliseconds</td>
</tr>
<tr>
  <td valign="top"><b>contextVector</b></td>
  <td>The Context Vector object calculated by analyzing the context text provided. For more details on the object format, please have a look at [[API Get Context Vector|api-get-context-vector]].</td>
</tr>
<tr>
  <td valign="top"><b>sourceWordCount</b></td>
  <td>Source sentence word count.</td>
</tr>
<tr>
  <td valign="top"><b>sourceWordCount</b></td>
  <td>Source sentence word count.</td>
</tr>
<tr>
  <td valign="top"><b>targetWordCount</b></td>
  <td>Translation word count.</td>
</tr>
</table>