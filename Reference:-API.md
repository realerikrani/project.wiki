* OpenAPI spec: <https://github.com/realerikrani/project/blob/main/docs/openapi.yaml>
* OpenAPI spec rendered in Swagger UI: <https://realerikrani.github.io/project>

## Trusted-system endpoints

These endpoints are registered only when the Flask application uses
`register_project_with_trusted_system_endpoints`. Each request requires an
`Authorization: Bearer <JWT>` header. The JWT must use RS256, have issuer
`system`, and include a `kid` header that exactly matches one entry in
`$CREDENTIALS_DIRECTORY/system-keyring`. The receiver verifies it with the PEM
file mapped by that key ID.

The keyring is a JSON object such as:

```json
{
  "trusted-system-2026": "/run/credentials/trusted-system-2026-public.pem"
}
```

Every keyring entry is trusted. Missing, malformed, or unknown `kid` values are
rejected; the receiver does not fall back to another key. Relative PEM paths are
resolved from the keyring file's directory and may not escape it; absolute
paths are allowed. The ring is loaded at application startup.

Trusted-system JWTs are separate from project management JWTs. Project JWTs
use project key IDs, while trusted-system JWTs use system keyring IDs.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/system/projects` | Read a page of projects in a group. |
| `POST` | `/system/projects/{project_id}/groups/{group_id}` | Add a project to a group. |
| `DELETE` | `/system/projects/{project_id}/groups/{group_id}` | Remove a project from a group. |

### Read projects

`GET /system/projects` requires a UUID `group_id` query parameter. Provide
exactly one pagination parameter:

- `page_size` to request the first page.
- `page_token` using the opaque `next_page_token` returned by the previous
  response.

The `200` response contains `projects` and `next_page_token`. The token is
`null` when there are no more results. Each project includes its UUID `id`,
`name`, and `created_at_us` creation timestamp (microseconds since the Unix
epoch). Missing or invalid pagination parameters return `400`; invalid or
missing trusted-system authentication returns `401`.

### Change group membership

The `POST` and `DELETE` paths take UUIDs for both the project and group.
Successful calls return `200` with an empty JSON object. The group is
identified by the supplied UUID; this API does not provide group creation or
group metadata endpoints.

See the [trusted-system endpoint setup guide](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-enable-trusted-system-endpoints)
for key setup and request examples.