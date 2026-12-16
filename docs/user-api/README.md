# Joplin Server User API

This document describes the existing user-management routes in `packages/server/src/routes/api/users.ts`. It is an API reference for the current implementation, not a new parallel user service.

## Base path and authentication

- Base path: `/api`
- Authenticate using the Joplin Server session in the `x-api-auth` request header.
- User-management operations are protected by the existing UserModel ACL checks. A valid session alone does not grant administrator privileges.
- The public-key lookup route is the exception: `GET /api/users/:email/public_key` is explicitly registered as public.

Use the server's configured URL as the origin; this repository does not define a single deployment hostname.

## Endpoints

| Method | Path | Purpose | Access |
| --- | --- | --- | --- |
| GET | `/api/users` | List users | Admin only |
| POST | `/api/users` | Create a user | Admin only |
| GET | `/api/users/:id` | Retrieve one user | Admin, or that user |
| PATCH | `/api/users/:id` | Update a user | Admin; a user may update their own permitted fields |
| DELETE | `/api/users/:id` | Delete a user | Admin only; cannot delete the current user |
| GET | `/api/users/:email/public_key` | Retrieve a user's public key when available | Public |

### List users

```http
GET /api/users
x-api-auth: <session-id>
```

Returns:

```json
{
  "items": [],
  "has_more": false
}
```

The current route returns all users and does not implement pagination.

### Create a user

```http
POST /api/users
Content-Type: application/json
x-api-auth: <admin-session-id>

{
  "email": "person@example.com",
  "full_name": "Example Person"
}
```

The route checks the existing create-user ACL, maps the request through `UserModel.fromApiInput`, assigns a generated temporary password, and sets `must_set_password = 1` and `email_confirmed = 0` before saving. The password is not returned by the API output mapper.

### Get a user

```http
GET /api/users/<user-id>
x-api-auth: <session-id>
```

Returns the public API representation, currently including available values among `id`, `email`, `full_name`, `account_type`, `created_time`, and `updated_time`. Password hashes and internal authentication fields are not included by the output mapper.

### Update a user

```http
PATCH /api/users/<user-id>
Content-Type: application/json
x-api-auth: <session-id>

{
  "full_name": "Updated Name"
}
```

The route uses the existing `fromApiInput` allow-list and ACL policy. Non-admin users may only update their own permitted profile fields (`full_name`, `email`, and `password`). Admin-only fields remain protected by the model's authorization checks.

### Delete a user

```http
DELETE /api/users/<user-id>
x-api-auth: <admin-session-id>
```

Only administrators may delete users, and the current administrator cannot delete their own account through this route.

### Public-key lookup

```http
GET /api/users/<url-encoded-email>/public_key
```

The route looks up the account by email and returns an empty response when the user or public/private key pair is unavailable. The email is used as the route's `:id` parameter.

## Error handling

The routes use Joplin Server's shared error handling and model validation. Expect standard HTTP error responses for missing users, invalid input, forbidden operations, and other failures. Do not bypass the existing model or ACL layer when adding user-management behavior.

## Existing implementation and tests

- Routes: `packages/server/src/routes/api/users.ts`
- User model, input allow-list, output mapping, validation, and ACL: `packages/server/src/models/UserModel.ts`
- Route tests: `packages/server/src/routes/api/users.test.ts`

The existing route tests cover create, read, update, delete, list, password-hash exclusion, and authorization boundaries. Extend these tests when changing the contract.