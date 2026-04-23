# Member Validation Rules

## Purpose
Defines input validation rules for the `Member` resource.

## Fields

| Field    | Type   | Required | Rules                                      |
|----------|--------|----------|--------------------------------------------|
| name     | string | Yes      | Min 2 chars, max 100 chars                 |
| email    | string | Yes      | Valid email format, unique in system       |
| role     | string | Yes      | One of: `admin`, `editor`, `viewer`        |
| phone    | string | No       | E.164 format if provided                   |

## Error Messages

- `name`: "Name is required and must be between 2 and 100 characters."
- `email`: "A valid, unique email address is required."
- `role`: "Role must be one of: admin, editor, viewer."
- `phone`: "Phone must be in E.164 format (e.g. +1234567890)."

## Notes
- Validation is applied on `POST /members` and `PUT /members/:id`
- Empty strings are treated as missing values
