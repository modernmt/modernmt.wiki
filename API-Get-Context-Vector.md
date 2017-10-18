## Quick example
```bash
curl -X GET http://localhost:8045/context-vector \
     -d "source=en" \
     -d "targets=it,es" \
     -d "text=Mr President" \
     | python -mjson.tool

{
    "data": {
        "source": "en",
        "vectors": {
            "it": [
                {"memory": {"id": 1, "name": "europarl"}, "score": 0.20658109},
                {"memory": {"id": 2, "name": "ibm"}, "score": 0.0017772929}
            ],
            "es": [
                {"memory": {"id": 1, "name": "europarl"}, "score": 0.12429296},
                {"memory": {"id": 2, "name": "ibm"}, "score": 0.0059240579}
            ]
        }
    },
    "status": 200
}

```

## Description
This method returns the Context Vector containing the best-matching memories and their scores for the provided content. The score is the *cosine similarity* between the given context, and that memory.

## Resource URL
http://localhost:8045/context-vector

## Parameters
<table>
<tr>
  <td valign="top"><b>source</b></td>
  <td>The language tag of the source language <br><br>Example: <i>en</i></td>
</tr>
<tr>
  <td valign="top"><b>targets</b></td>
  <td>The target languages, as a series of comma-separated language tags <br><br>Example: <i>it,es</i></td>
</tr>
<tr>
  <td valign="top"><b>text</b><br><i>optional</i></td>
  <td>The context text to be analyzed.
      <br><br>Example: <i>Mr President</i></td>
</tr>
<tr>
  <td valign="top"><b>local_file</b><br><i>optional</i></td>
  <td>This parameter can be used to calculate the Context Vector of a local file. If it is used, the `text` parameter is ignored.
      <br><br>Example: <i>/home/ubuntu/mmt/examples/data/train/europarl.en</i></td>
</tr>
<tr>
  <td valign="top"><b>content</b><br><i>optional</i></td>
  <td>This parameter can be used to upload and calculate the Context Vector of a large file.
      In order to do that, <code>Content-Type: multipart/form-data`</code> and <code>X-HTTP-Method-Override: GET</code> headers must be specified and a <code>POST</code> request must be used instead of <code>GET</code>. 
  </td>
</tr>
<tr>
  <td valign="top"><b>limit</b><br><i>optional</i></td>
  <td>The maximum number of elements in the Context Vector, default is 10.
      <br><br>Example: <i>5</i></td>
</tr>
<tr>
  <td valign="top"><b>compression</b><br><i>optional</i></td>
  <td>While using "content" or "local_file" parameters, if the content file is compressed you need to specify the compression type. So far only GZIP compression is supported.
      <br><br>Example: <i>gzip</i></td>
</tr>
</table>

## Response Fields
<table>
<tr>
  <td valign="top"><b>source</b></td>
  <td>The source language</td>
</tr>
<tr>
  <td valign="top"><b>vectors</b></td>
  <td>An object containing, for each supported target language, the corresponding Context Vector</td>
</tr>
</table>