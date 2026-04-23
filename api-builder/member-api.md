# Member API Builder

## Purpose
Defines and generates the REST API endpoints for the `Member` resource.

## Endpoints

| Method | Path             | Description              |
|--------|------------------|--------------------------|
| GET    | /members         | List all members         |
| GET    | /members/:id     | Get a member by ID       |
| POST   | /members         | Create a new member      |
| PUT    | /members/:id     | Update a member          |
| DELETE | /members/:id     | Delete a member          |

## Request / Response Schemas

### POST /members — Request Body
```json
{
  "name": "string",
  "email": "string",
  "role": "string"
}
```

### GET /members/:id — Response
```json
{
  "id": "string",
  "name": "string",
  "email": "string",
  "role": "string",
  "createdAt": "ISO8601"
}
```

## Notes
- All endpoints require authentication via Bearer token
- Validation rules are defined in `validator/member-validation.md`
