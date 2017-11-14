## Quick example
```bash
curl -X GET http://localhost:8045/translate \
     -d "source=en" \
     -d "target=it" \
     -d "q=This is an <b>example</b>" \
     -d "context=Mr President" \
     | python -mjson.tool

{
    "data": {
        "contextVector": {
            "entries": [
                {"memory": {"id": 1, "name": "europarl"}, "score": 0.20658109},
                {"memory": {"id": 2, "name": "ibm"}, "score": 0.0017772929}
            ]
        },
        "decodingTime": 54,
        "sourceWordCount": 4,
        "targetWordCount": 5,
        "translation": "Si tratta di un <b>esempio</b>"
    },
    "status": 200
}


```

## Description
This method returns the translation of the provided text. The text is XML encoded and *can contain XML Tags*. Since one ModernMT Engine may supports multiple language pairs and directions, you need to specify the source and target languages.

## Resource URL
http://localhost:8045/translate

## Parameters
<table>
<tr>
  <td valign="top"><b>source</b></td>
  <td>The language tag of the source language <br><br>Example: <i>en</i></td>
</tr>
<tr>
  <td valign="top"><b>target</b></td>
  <td>The language tag of the target language <br><br>Example: <i>it</i></td>
</tr>
<tr>
  <td valign="top"><b>q</b></td>
  <td>The text to translate in XML format (XML tags accepted, text must be XML-encoded)
      <br><br>Example: <i>This is an &lt;b&gt;example&lt;/b&gt;</i></td>
</tr>
<tr>
  <td valign="top"><b>context</b><br><i>optional</i></td>
  <td>The context text to use to translate the sentence.
      <br><br>Example: <i>Mr President</i></td>
</tr>
<tr>
  <td valign="top"><b>context_limit</b><br><i>optional</i></td>
  <td>The maximum number of domains in the Context Vector used for the translation. Default is 10.
      <br><br>Example: <i>3</i></td>
</tr>
<tr>
  <td valign="top"><b>context_vector</b><br><i>optional</i></td>
  <td>The context vector to use in the translation, as a series of comma-separated key-value pairs `id1:score1,id2:score2,..`.
      <br><br>Example: <i>1:0.34,3:0.045</i></td>
</tr>
<tr>
  <td valign="top"><b>nbest</b><br><i>optional</i></td>
  <td>If greater than zero, a list of the top n-best translations is returned. Default is 0.
      <br><br>Example: <i>10</i></td>
</tr>
<tr>
  <td valign="top"><b>verbose</b><br><i>optional</i></td>
  <td>If <code>true</code>, the response will be more detailed. Default is <code>false</code>.</td>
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
  <td valign="top"><b>targetWordCount</b></td>
  <td>Translation word count.</td>
</tr>
</table>