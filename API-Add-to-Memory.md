## Quick Example

### Adding a TMX file to an already existing domain

```bash

curl -X POST -H "Content-Type: multipart/form-data" \
     -F "content=@<absolute_path_to_your_tmx>" \
     -F "content_type=TMX" \
     http://localhost:8045/memories/2/corpus \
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


### Adding a single contribution to an already existing memory
```bash
curl -X POST http://localhost:8045/memories/2/corpus \
     -d "source=en" \
     -d "target=it" \
     -d "sentence=Hello Mike!" \
     -d "translation=Ciao Mike!" \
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
This method appends parallel text to a memory corpus.   
It is possible to append a single translation unit (source/translation pair), or an entire TMX file, or a pair of parallel files.

Adding more data to a memory can improve the quality of the translation of ModernMT; appending post-edited segments for example is the best way to let MMT learn from corrections made by professional translators and be also able to adapt translation output to the translator's taste.


### Adding resources to a new memory
First create a new memory by sending a request to the [corresponding REST API](https://github.com/ModernMT/MMT/wiki/API-Create-Memory).

After that, you can add your resource to the new memory with one of the two commands described above, depending on which kind of resource you want to upload (either a TMX file, or a pair of parallel files, or a single contribution).
Make sure you use the ID of the newly created memory and make sure you use the suitable command.


## Resource URL
http://localhost:8045/memories/:id/corpus


## Parameters
<table>
<tr>
  <td valign="top"><b>source</b><br><i>optional</i></td>
  <td>The source language of the resource to add, in the form of a language tag. Mandatory if the resource is a single contribution of a pair of parallel files.
      <br><br>Example: <i>en</i></td>
</tr>
  <td valign="top"><b>target</b><br><i>optional</i></td>
  <td>The target language of the resource to add, in the form of a language tag. Mandatory if the resource to add is a single contribution of a pair of parallel files.
      <br><br>Example: <i>it</i></td>
</tr>

<tr>
  <td valign="top"><b>sentence</b><br><i>optional</i></td>
  <td>The source part of a translation unit. Mandatory if the resource to add is a single contribution.
      <br><br>Example: <i>Hello Mike!</i></td>
</tr>
<tr>
  <td valign="top"><b>translation</b><br><i>optional</i></td>
  <td>The target part of a translation unit. Mandatory if the resource to add is a single contribution.
</tr>
<tr>
  <td valign="top"><b>content</b><br><i>optional</i></td>
  <td>This parameter represents a file to import into a memory.
      Mandatory if the resource to add is a TMX.
      To import a file, the <code>Content-Type: multipart/form-data`</code> header must be specified. 
  </td>
</tr>
<tr>
  <td valign="top"><b>source_content</b><br><i>optional</i></td>
  <td>This parameter represents the source of a pair of parallel files to import into a memory.
      Mandatory if the resource to add is a pair of parallel files.
      To import parallel files, the <code>Content-Type: multipart/form-data`</code> header must be specified. 
  </td>
</tr>
  <td valign="top"><b>target_content</b><br><i>optional</i></td>
  <td>This parameter represents the target of a pair of parallel files to import into a memory.
      Mandatory if the resource to add is a pair of parallel files.
      To import parallel files, the <code>Content-Type: multipart/form-data`</code> header must be specified. 
  </td>
</tr>




<tr>
  <td valign="top"><b>local_file</b><br><i>optional</i></td>
  <td>If the file to import already is in the machine of your MMT engine, use this parameter to pass its filepath instead of using `content`.
  </td>
</tr>
<tr>
  <td valign="top"><b>source_local_file</b><br><i>optional</i></td>
  <td>If the source of the parallel files couple to import already is in the machine of your MMT engine, use this parameter to pass its filepath in this parameter instead of using `source_content`.
</tr>
<tr>
  <td valign="top"><b>target_local_file</b><br><i>optional</i></td>
  <td>If the target of the parallel files couple to import already is in the machine of your MMT engine, use this parameter to pass its filepath in this parameter instead of using `source_content`.
</tr>
<tr>
  <td valign="top"><b>content_type</b><br><i>optional</i></td>
  <td>Specifies the type of the uploaded resource if it consists in files. Supported types are <code>TMX</code> and <code>PARALLEL</code>.
      Mandatory if the resource you want to import is a file or a pair of parallel files. <br> 
      This parameter is mandatory if <code>content</code> or <code>local_file</code> is used, 
      if <code>source_content</code> and <code>target_content</code> are used, 
      or if <code>source_local_file</code> and <code>target_local_file</code> are used.
      <br><br>Example: <i>tmx</i></td>
</tr>
<tr>
  <td valign="top"><b>compression</b><br><i>optional</i></td>
  <td>If you are sending files or specifying local files that make use of compression techniques, you need to specify the compression type. So far the only supported compression type is GZIP.
      <br><br>Example: <i>gzip</i></td>
</tr>
</table>


## Response Fields
The response object is an *ImportJob*, for more details please have a look at the [[API Get Import Job|api-get-import-job]] documentation.