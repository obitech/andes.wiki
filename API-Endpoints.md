# General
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

# User management
Method | Endpoint | Usage | Returns | Auth
---|---|---|---|---
POST|/register|Registers new user|Message|None
POST|/auth|Authenticates user|JWT Token|None

# Services
Method | Endpoint | Usage | Returns | Auth
---|---|---|---|---
POST|/service/create|Create new service|Service|JWT
PUT|/service/create|Create or update service|Service|JWT
GET|/services|Get list of services|List of services|JWT
GET|/service/{id}|Get service by ID|Service|JWT
DELETE|/service/{id}|Delete service by ID|Service|JWT

# Stacks
Method | Endpoint | Usage | Returns | Auth
---|---|---|---|---
POST|/stack/create|Create new stack|Stack|JWT
PUT|/stack/create|Create or update stack|Stack|JWT
GET|/stacks|Get list of stacks|List of stacks|JWT
GET|/stack/{id}|Get stack by ID|Stack|JWT
DELETE|/stack/{id}|Delete stack by ID|Stack|JWT

# Networks
Method | Endpoint | Usage | Returns | Auth
---|---|---|---|---
POST|/network/create|Create new network|Network|JWT
PUT|/network/create|Create or update network|Network|JWT
GET|/networks|Get list of networks|List of networks|JWT
GET|/network/{id}|Get network by ID|Network|JWT
DELETE|/network/{id}|Delete network by ID|Network|JWT