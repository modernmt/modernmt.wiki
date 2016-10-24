# API Documentation

ModernMT comes with built in REST API that allows the user to control every single feature of MMT via a simple and powerful interface.

### Quick links
* [Translation API](#translation-api) reference
* [Context API]() reference
* [Tag Projection API]() reference
* [Domain API]() reference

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

### `/translate`