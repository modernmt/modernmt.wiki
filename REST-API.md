# API Documentation

ModernMT comes with built in REST API that allows the user to control every single feature of MMT via a simple and powerful interface.

### Quick links
* [Translation API](#translation-api) reference
* [Context API](#context-api) reference
* [Tag Projection API](#tag-projection-api) reference
* [Domain API](#domain-api) reference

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

## Error Codes
In an error response you can always find `error.message` that contains a text that explains the error and `error.type` that is the id of the error.

The ModernMT API uses the HTTP status codes to identify which type of error has occurred. The `status` field in the response is always the same as the HTTP status code, it is reported twice just for convenience.

* **Status `2xx`**: `OK` - The API returned successfully.
* **Status `4xx`**: `CLIENT ERROR` - The API has detected a problem with the request made by the caller (a missing parameter or an nonexistent API).
* **Status `5xx`**: `SERVER ERROR` -  The API has failed unexpectedly for an internal server error.

## Translation API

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
* `context_array`: a JSON Array containing the exact context to be used (format is the same of the output of the `Context API`)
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

## Context API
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
