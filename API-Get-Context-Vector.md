***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick example
```bash
curl -X GET http://localhost:8045/context-vector \
     -d "text=Mr President" \
     | python -mjson.tool

{
    "data": [
        {"domain": {"id": 1, "name": "europarl"}, "score": 0.13375875},
        {"domain": {"id": 2, "name": "ibm"}, "score": 0.008800022}
    ],
    "status": 200
}
```

## Description
This method returns the Context Vector containing the best-matching domains and their scores for the provided content. The score is the *cosine similarity* between the given context, and that domain.

## Resource URL
http://localhost:8045/context-vector

## Parameters
<table>
<tr>
  <td valign="top"><b>limit</b><br><i>optional</i></td>
  <td>The maximum number of elements in the Context Vector, default is 10.
      <br><br>Example: <i>5</i></td>
</tr>
<tr>
  <td valign="top"><b>text</b><br><i>optional</i></td>
  <td>The context text to be analyzed.
      <br><br>Example: <i>Mr President</i></td>
</tr>
<tr>
  <td valign="top"><b>local_file</b><br><i>optional</i></td>
  <td>The absolute path to a local file which content will be analyzed; if specified, text is ignored.
      <br><br>Example: <i>/home/ubuntu/mmt/examples/data/train/europarl.en</i></td>
</tr>
<tr>
  <td valign="top"><b>content</b><br><i>optional</i></td>
  <td>This parameter can be used to upload a large file to be analyzed in order to calculate the Context Vector.
      In order to do that, <code>Content-Type: multipart/form-data`</code> and <code>X-HTTP-Method-Override: GET</code> headers must be specified and a <code>POST</code> request must be used instead of <code>GET</code>. 
  </td>
</tr>
<tr>
  <td valign="top"><b>content_compression</b><br><i>optional</i></td>
  <td>If "content" parameter is used, you can choose to send it compressed in order to reduce the network time for the request. In this case this parameter must have "gzip" value. (The only supported compression type is GZIP).
      <br><br>Example: <i>gzip</i></td>
</tr>
</table>

## Response Fields
<table>
<tr>
  <td valign="top"><b>domain</b></td>
  <td>The domain metadata.</td>
</tr>
<tr>
  <td valign="top"><b>score</b></td>
  <td>The score for the given domain.</td>
</tr>
</table>