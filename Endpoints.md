
<details>
  <summary>List endpoints</summary>
  <markdown>
#### Request

    GET /endpoints HTTP/1.1
    Accept: application/vnd.api+json

#### Expected response

    HTTP/1.1 200 OK
    Content-Type: application/vnd.api+json

    ```
{
  "data": [
    {
      "type": "endpoints",
      "id": 2,
      "attributes": {
        "verb": "GET",
        "path": "/hello",
        "response": {
          "code": 200,
          "headers": {},
          "body": "\"{ \"message\": \"test, world\" }\""
        }
      }
    }
  ]
}
```
  </markdown>
</details>

<details>
  <summary>Create endpoint</summary>
  <markdown>
#### Request

    POST /endpoints HTTP/1.1
    Content-Type: application/vnd.api+json
    Accept: application/vnd.api+json

    ```
{
    "data": {
        "type": "endpoints",
        "attributes": {
            "path": "/hello",
            "verb": "get",
            "response": {
                "code": 200, 
                "headers": {},
                "body": "\"{ \"message\": \"test, world\" }\"" 
                
            } 
            
        }
    } 
    
}
```
 
#### Expected response

    HTTP/1.1 201 Created
    Location: http://example.com/greeting
    Content-Type: application/vnd.api+json

    ```
{
  "type": "endpoints",
  "id": 1,
  "attributes": {
    "verb": "GET",
    "path": "/hello",
    "response": {
      "code": 200,
      "headers": {},
      "body": "\"{ \"message\": \"test, world\" }\""
    }
  }
}
```
  </markdown>
</details>

<details>
  <summary>Update endpoint</summary>
  <markdown>
#### Request

    PATCH /endpoints/1 HTTP/1.1
    Content-Type: application/vnd.api+json
    Accept: application/vnd.api+json

    ```
{
    "data": {
        "type": "endpoints",
        "id":1,
        "attributes": {
            "path": "/hello",
            "verb": "get",
            "response": {
                "code": 200, 
                "headers": {},
                "body": "\"{ \"message\": \"test, world\" }\"" 
                
            } 
            
        }
    } 
    
}
```
#### Expected response

    HTTP/1.1 200 OK
    Content-Type: application/vnd.api+json

    ```
{
  "type": "endpoints",
  "id": 1,
  "attributes": {
    "verb": "GET",
    "path": "/hello",
    "response": {
      "code": 200,
      "headers": {},
      "body": "\"{ \"message\": \"test, world\" }\""
    }
  }
}
```
  </markdown>
</details>

<details>
  <summary>Delete endpoint</summary>
  <markdown>
#### Request

    DELETE /endpoints/1 HTTP/1.1
    Accept: application/vnd.api+json

#### Expected response

    HTTP/1.1 204 No Content
  </markdown>
</details>

<details>
  <summary>Error response</summary>
  <markdown>
In case client makes unexpected response or server encountered an internal problem, Echo should provide proper error response.

#### Request

    DELETE /endpoints/1234567890 HTTP/1.1
    Accept: application/vnd.api+json

#### Expected response

    HTTP/1.1 404 Not found
    Content-Type: application/vnd.api+json

    {
        "errors": [
            {
                "code": "not_found",
                "detail": "Requested Endpoint with ID `1` does not exist"
            }
        ]
    }
  </markdown>
</details>
