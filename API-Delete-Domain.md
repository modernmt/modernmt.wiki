***
**DEPRECATED:** please notice that this API has been deprecated starting from MMT v2.0. Documentation of the new API will be available shortly.
***

## Quick example
```bash
curl -X DELETE http://localhost:8045/domains/1 | python -mjson.tool

{
    "status": 200
}
```

## Description
This method deletes the specified domain.
**Note:** the current implementation of ModernMT is unable to delete also the domain corpus from the translation models, so unfortunately this API cannot reduce the size of them.

## Resource URL
http://localhost:8045/domains/:id

## Parameters
None. The id of the domain is specified directly in the URL.

## Response Fields
None.