***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick Example

### Adding a TMX file to an already existing domain

```bash
curl -X PUT -H "Content-Type: multipart/form-data" \
     -F "content=@<absolute_path_to_your_tmx>" \
     -F "content_type=tmx" \
     http://localhost:8045/domains/2/corpus \
     | python -mjson.tool

{
    "data": {
        "begin": 0,
        "dataChannel": 0,
        "domain": 2,
        "end": 2408,
        "id": "00000000-0000-0000-0000-000000000001",
        "progress": 0.0,
        "size": 2409
    },
    "status": 200
}
```


### Adding a single contribution to an already existing domain
```bash
curl -X PUT http://localhost:8045/domains/2/corpus \
     -d "source=Hello Mike!" \
     -d "target=Ciao Mike!" \
     | python -mjson.tool

{
    "data": {
        "begin": 0,
        "dataChannel": 1,
        "domain": 2,
        "end": 0,
        "id": "80000001-0000-0002-0000-000000000000",
        "progress": 0.0,
        "size": 1
    },
    "status": 200
}
```


## Description
This method appends parallel text to a domain corpus. It is possible to append a single translation unit (source/translation pair) or and entire file in TMX format.

Adding more data to a domain can improve the quality of the translation of ModernMT; appending post-edited segments for example is the best way to let MMT learn from corrections made by professional translators and be also able to adapt translation output to the peculiar translator's taste.


### Adding resources to a new domain
First create the new domain sending a request to the [specific REST API](https://github.com/ModernMT/MMT/wiki/API-Create-Domain).

After that, you can add the resource to the new domain with one of the two commands described above, depending on which kind of resource you want to upload (either a TMX file or a single contribution).
Make sure you Use the ID of the newly created domain and make sure you use the suitable command.


## Resource URL
http://localhost:8045/domains/:id/corpus


## Parameters
<table>
<tr>
  <td valign="top"><b>source</b><br><i>optional</i></td>
  <td>The source part of the translation unit. Mandatory if <i>target</i> is specified.
      <br><br>Example: <i>Hello Mike!</i></td>
</tr>
<tr>
  <td valign="top"><b>target</b><br><i>optional</i></td>
  <td>The target part of the translation unit. Mandatory if <i>source</i> is specified.
      <br><br>Example: <i>Ciao Mike!</i></td>
</tr>
<tr>
  <td valign="top"><b>content</b><br><i>optional</i></td>
  <td>This parameter can be used to upload a large file to be imported.
      In order to do that, <code>Content-Type: multipart/form-data`</code> header must be specified. 
  </td>
</tr>
<tr>
  <td valign="top"><b>content_compression</b><br><i>optional</i></td>
  <td>If "content" parameter is used, you can choose to send it compressed in order to reduce the network time for the request. In this case this parameter must have "gzip" value. (The only supported compression type is GZIP).
      <br><br>Example: <i>gzip</i></td>
</tr>
<tr>
  <td valign="top"><b>content_type</b><br><i>optional</i></td>
  <td>Specifies the file type of the uploaded content. Supported types are <code>tmx</code> and <code>inline</code>.
      <br> This parameter is mandatory if <code>content</code> is used.
      <br><br>Example: <i>tmx</i></td>
</tr>
</table>


## Response Fields
The response object is an *ImportJob*, for more details please have a look at the [[API Get Import Job|api-get-import-job]] documentation.