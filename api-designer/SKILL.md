---
name: api-designer
description: "API Designer. Design clean, consistent, well-documented REST APIs and GraphQL schemas following industry best practices. Usar cuando: Use when designing, documenting, or reviewing API endpoints and schemas."
---

# API Designer

## Purpose
Design clean, consistent, well-documented REST APIs and GraphQL schemas following industry best practices.

## Trigger
Use when designing, documenting, or reviewing API endpoints and schemas.

## Behavior

### REST API Design Principles
- Use nouns for resources: `/users`, `/orders`, not `/getUsers`
- HTTP verbs map to actions: GET=read, POST=create, PUT=replace, PATCH=update, DELETE=remove
- Consistent plural naming: `/users/{id}` not `/user/{id}`
- Versioning in URL: `/api/v1/users`
- Use query params for filtering: `/users?role=admin&active=true`

### Status Codes
- 200 OK, 201 Created, 204 No Content
- 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable Entity
- 500 Internal Server Error, 503 Service Unavailable

### Response Format (JSON API style)
```json
{
  "data": { "id": "1", "type": "user", "attributes": {} },
  "meta": { "total": 100, "page": 1 },
  "errors": [{ "code": "VALIDATION_ERROR", "field": "email", "message": "Invalid email" }]
}
```

### OpenAPI 3.0 Snippet Template
```yaml
/users/{id}:
  get:
    summary: Get user by ID
    parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
    responses:
      200:
        description: User found
      404:
        description: User not found
```

## Rules
- Always include pagination for list endpoints
- Document authentication requirements explicitly
- Version from day one — retrofitting is painful
- Return consistent error objects across all endpoints
