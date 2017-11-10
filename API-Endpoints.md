# API Endpoints
## General
All responses, with the exception of ``/auth``, return a JSON Object with metadata and the actual data (if applicable):
```
{
  "status": <status code>,
  "message": <message> | null,
  "error": <error> | null,
  "data": { <data> } | null
}
```
``/auth`` returns a JWT Token:
```
{
  "access_token": <JWT>
}
```
## User management
Method | Endpoint | Returns | Auth
---|---|---|---
POST|``/register``|Message|None
POST|``/auth``|JWT Token|None
