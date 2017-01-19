ModernMT comes with built in REST API that allows the user to control every single feature of MMT via a simple and powerful interface.

### Quick links
* [Translation API](#translation-api) reference
* [Context API](#context-api) reference
* [Domain API](#domain-api) reference
* [Tag Projection API](#tag-projection-api) reference

## General Notes
All APIs responses have a common structure that allows the user to quickly understand if the request returned a valid output or if an error occurred. This is the positive response wireframe:
```json
{
    "data": "...request specific data..." ,
    "status": 200
}
```
In case of error, the API will send back a response like the following:
```json
{
    "error": {
        "message": "Missing parameter text",
        "type": "ParameterParsingException"
    },
    "status": 400
}
```

### Error Codes
In an error response you can always find `error.message` that contains a text that explains the error and `error.type` that is the id of the error.

The ModernMT API uses the HTTP status codes to identify which type of error has occurred. The `status` field in the response is always the same as the HTTP status code, it is reported twice just for convenience.

* **Status `2xx`**: `OK` - The API returned successfully.
* **Status `4xx`**: `CLIENT ERROR` - The API has detected a problem with the request made by the caller (a missing parameter or a nonexistent API).
* **Status `5xx`**: `SERVER ERROR` -  The API has failed unexpectedly for an internal server error.

### Input format

MMT support XML input type for translations. XML tags are extracted from the source text, and re-inserted in the translation in the right position, based on the translation alignments.

During the pre-processing:

* XML Tags are identified and extracted from the text.
* Pure text is then de-escaped: XML entities are replaced with the actual literal (e.g. **&amp;lt;** is replaced with char **&lt;**).

The text is then translated by the decoder. During the post-processing step:

* Text is then escaped following the XML conventions. Characters **&quot;**, **&apos;**, **&lt;**, **&gt;** and **&amp;** are escaped in **&amp;quot;**, **&amp;apos;**, **&amp;lt;**, **&amp;gt;** and **&amp;amp;**.
* XML Tags are positioned in the translation based on the alignments. Tag's content is kept untouched.

See the following example:

* **Input**:         ```You&apos;ll see the <div id="example-div">example</div>!```
* **Preprocessed**:  ```You 'll see the example !```
* **Translation**:   ```Vedrai l' esempio !```
* **Postprocessed**: ```Vedrai l&apos;<div id="example-div">esempio</div>!```

# Translation API

## Translate text

### `GET /translate`
The ```Translate``` API returns the translation of the provided text. The text is XML encoded and *can contain XML Tags*. Because each MMT Engine supports only one language pair in one direction, you don't need to specify the source and target languages.

#### Example
* Input:
 * Source sentence - `"This is an <b>example</b>"`
 * Context - `"Mr President"`

* Output:
 * Translation - `"Questo è un <b>esempio</b>"`

### Parameters
* `q`: the text to translate in XML format (XML tags accepted, text must be XML-encoded)
* `context`: the context text to be used to translate the sentence (if *null*, no context will be used)
* `context_weights`: the exact context to be used in a comma-separated key-value pairs `key1:score1,key2:score2,..` (i.e. 1:0.34,7:0.045)
* `nbest`: the number of top best translations (default is 0)

### Response
A JSON object containing the following fields:
* `translation` the translation of the provided sentence
* `decodingTime` the decoding time in millisecods
* `context` the context scores used to translate the sentence
* `nbest` the list of the top N best translations with their scores

### CURL example
```bash
$ curl 'http://localhost:8045/translate?q=This%20is%20an%20%3Cb%3Eexample%3C%2Fb%3E&context=Mr+President' | python -mjson.tool
```
```json
{
    "data": {
        "context": [
            {"domain": {"id": 3,"name": "europarl"},"score": 0.13375875},
            {"domain": {"id": 1,"name": "ibm"},"score": 0.008800022}
        ],
        "decodingTime": 66,
        "translation": "Si tratta di un <b>esempio</b>"
    },
    "status": 200
}
```

# Context API

## Context Guessing

### `GET /context`
The `Context` API returns an array of the top domains matching the provided content. For each domain you obtain the consine similarity between the given context, and that domain.

#### Example
* Input:
 * Text - `"Mr President"`

* Output:
 * Context - `europarl (0.13375875), ibm (0.008800022)`

### Parameters
* `limit`: the max number of returned elements (default is 10)
* `text`: the context text to be analyzed
* `local_file`: the absolute path to a local file to be used as context string; if specified, text is ignored.

### Response
A JSON array with domains and their scores:
* `domain` the domain details (currently name and id)
* `score` is the cosine similarity between the domain and the given text

### CURL example
```bash
$ curl 'http://localhost:8045/context?text=Mr+President' | python -mjson.tool
```
```json
{
    "data": [
        {
            "domain": {"id": 3,"name": "europarl"},
            "score": 0.13375875
        },
        {
            "domain": {"id": 1,"name": "ibm"},
            "score": 0.008800022
        }
    ],
    "status": 200
}
```

# Domain API

## List all domains

### `GET /domains`
Lists all domains in the system.

#### Example
* Input: none

* Output:
 * Domain list - `ibm, microsoft, europarl`

### Parameters
No parameters required.

### Response
A JSON array of domain objects, for each object:
* `id` the numerical id of the domain.
* `name` the name of the domain.

### CURL example
```bash
$ curl 'http://localhost:8045/domains' | python -mjson.tool
```
```json
{
    "data": [
        {"id": 1,"name": "ibm"},
        {"id": 2,"name": "microsoft"},
        {"id": 3,"name": "europarl"}
    ],
    "status": 200
}
```

## Get domain meta-data

### `GET /domains/:id`
Get a domain by its numerical id.

#### Example
* Input:
 * The domain id in the path - `1`

* Output:
 * The domain with id 1 - `id: 1, name: ibm`

### Parameters
The domain id in the URL path

### Response
A JSON domain object:
* `id` the numerical id of the domain.
* `name` the name of the domain.

### CURL example
```bash
$ curl 'http://localhost:8045/domains/1' | python -mjson.tool
```
```json
{
    "data": {
        "id": 1,
        "name": "ibm"
    },
    "status": 200
}
```

## Create a new empty domain

### `POST /domains`
Creates a new domain by providing its content in parallel file or TMX format.

#### Example
* Input:
 * The TMX file and domain name - `tmx: /path/to/user123.tmx, name: "User 123"`

* Output:
 * The domain just created - `id: 10, name: "User 123"`

### Parameters
* `source_local_file`: the path to the source file.
* `target_local_file`: the path to the target file.
* `tmx_local_file`: the path to the TMX file.
* `name`: (optional) the name of the new domain, default is the filename.

### Response
A JSON domain object:
* `id` the numerical id of the domain.
* `name` the name of the domain.

### CURL example
```bash
$ curl -X POST --data "source_local_file=$(pwd)/examples/data/train/europarl.en&target_local_file=$(pwd)/examples/data/train/europarl.it&name=European+Parliament" 'http://localhost:8045/domains' | python -mjson.tool
```
```json
{
    "data": {
        "id": 4,
        "name": "European Parliament"
    },
    "status": 200
}
```

## Add a sentence to a domain (Incremental Learning)

### `PUT /domains/:id`
Add a sentence pair <source, target> to an existing domain.

#### Example
* Input:
 * The sentence pair - `"This is an example"` and `"Questo è un esempio"`
 * The domain id - `1`

* Output:
 * The domain to which the contribution has been added to - `id: 1, name: "ibm"`

### Parameters
The domain `id` is specified in the path.
* `source`: the source phrase.
* `target`: the target phrase.

### Response
A JSON domain object:
* `id` the numerical id of the domain.
* `name` the name of the domain.

### CURL example
```bash
$ curl -X PUT --data 'source=This+is+an-example&target=Questo+è+un+esempio' 'http://localhost:8045/domains/1' | python -mjson.tool
```
```json
{
    "data": {
        "id": 1,
        "name": "ibm"
    },
    "status": 200
}
```

# Tag Projection API

## Guessing the position of the tags

### `GET /tags-projection`
The `Tags Projection API` takes as input a source sentence and its translation and gives as output the translation with the tags projected from the source sentence.

#### Example
* Input:
 * Source sentence - `"<br>hello, <b id="1">first<b id="2"> test<br>."`
 * Translation - `"ciao, primo test."`

* Output:
 * Translation with tags - `"<br>ciao, <b id="1">primo<b id="2"> test<br>."`

### Parameters
* `s`: the XML encoded source sentence.
* `t`: the XML encoded translation.
* `sl`: the source language (RFC-3066).
* `tl`: the target language (RFC-3066).
* `d`: (optional) if equals to 1 then the source and target tokens and their alignments will be added to the json response.
* `symmetrization`: (optional) possible values are `intersect`, `union`, `grow_diagonal_final_and` (default option) and `grow_diagonal`.

### Response
A JSON object representing the translation with the projected tags:
* `translation` is a XML encoded string representing the translation with the tags projected from the source sentence.

### CURL example
```bash
$ curl 'http://localhost:8045/tags-projection?sl=en&tl=it&s=%3Cbr%3Ehello%2C%20%3Cb%20id%3D%221%22%3Efirst%3Cb%20id%3D%222%22%3E%20test%3Cbr%3E.&t=ciao%2C%20primo%20test.' | python -mjson.tool
```
```json
{
    "data": {
        "translation": "<br>ciao, <b id=\"1\">primo<b id=\"2\"> test<br>."
    },
    "status": 200
}
```