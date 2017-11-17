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
Send it along as a header with every following request:
``
Authorization: JWT <JWT>
``
```

# User management
Method | Endpoint | Usage | Data | Auth
---|---|---|---|---
POST|/register|Registers new user|null|None
POST|/auth|Authenticates user|JWT Token|None

# Services
Method | Endpoint | Usage | Data | Auth
---|---|---|---|---
POST|/services/create|Create new service|Service|JWT
PUT|/services/create|Create or update service|Service|JWT
GET|/services|Get list of services|List of services|JWT
GET|/services/{id}|Get service by ID|Service|JWT
DELETE|/services/{id}|Delete service by ID|Service|JWT

# Stacks
Method | Endpoint | Usage | Data | Auth
---|---|---|---|---
POST|/stacks/create|Create new stack|Stack|JWT
PUT|/stacks/create|Create or update stack|Stack|JWT
GET|/stacks|Get list of stacks|List of stacks|JWT
GET|/stacks/{id}|Get stack by ID|Stack|JWT
DELETE|/stacks/{id}|Delete stack by ID|Stack|JWT

# Networks
Method | Endpoint | Usage | Data | Auth
---|---|---|---|---
POST|/networks/create|Create new network|Network|JWT
PUT|/networks/create|Create or update network|Network|JWT
GET|/networks|Get list of networks|List of networks|JWT
GET|/networks/{id}|Get network by ID|Network|JWT
DELETE|/networks/{id}|Delete network by ID|Network|JWT