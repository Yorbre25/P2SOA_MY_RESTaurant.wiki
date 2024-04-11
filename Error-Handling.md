# Types of Errors

The API categorizes errors into the following types, each associated with a specific HTTP status code:

- **400 Bad Request:** This error occurs when the request is malformed or missing required fields. It indicates that the client should modify the request before retrying.
  
- **405 Method Not Allowed:** This error is returned when a request is made using an HTTP method other than POST, which is the only supported method for this API.

Each error response includes a JSON object with a `msg` field providing a concise description of the issue.

## Error Response Format

All error responses follow a standard JSON structure to provide consistent and actionable feedback. The format is as follows:

```json
{
    "msg": "Description of the error"
}
```

# Handling Errors as a Client
When consuming the API, it's important for clients to check the HTTP status code of each response. 
* In case of a 400 Bad Request error, clients are advised to review the request payload to ensure all required fields are present and correctly formatted. 
* For 405 Method Not Allowed errors, the client should confirm that the HTTP method is set to POST.