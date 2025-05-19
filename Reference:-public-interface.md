The following can be imported after `pip install realerikrani-project`.

```py
from realerikrani.project import *  # Or specific item from below
```

## Project
The central class. Things people work on. Has a name and an ID.

## PublicKey
The class for associating a PEM-format public key with a project to verify the signatures of authorization tokens that protected endpoints  require.


## register_project
`register_project(app: Flask) -> Flask`
The function that takes in Flask app as an argument and returns it back with "/projects" and "/keys" blueprints, custom error handling and datetime-to-isoformat JSON fields converter.

## bearer_extractor
Contains two functions:

- `protect() -> PublicKey`

  Call this function to protect an endpoint. Uses `get_bearer`, fetches the public key corresponding to the private signing key, then decodes the token while verifying the signature, finally returns the used public key. The RS256 asymmetric algorithm is used.
- `get_bearer() -> str`

  Extracts the authorization header's bearer token value from `request.headers`

## payload_converter

- `to_page_size(data: dict) -> int | None`

  Extracts `"page_size"` integer value from the data.
- `to_page_size_and_data(data: dict) -> tuple[int, list[tuple[str, Any]]] | None`

  Returns a tuple of 1) `"page_size"` value as int and 2) a list of key-value tuples found after base64-decoding the `"page_token"` value.

## project_service

- `read_keys(project_id: UUID, page_size: int, data: list[tuple[str, Any]]) -> tuple[list[PublicKey], list[tuple[str, Any]] | None]`
  
  Returns list of keys and next page's token data if there exists a next page
- `read_key_by_token(token: str) -> PublicKey`

  - Raises `ProjectTokenKeyIdInvalidError`: token had an invalid "kid"
  - Raises `ProjectTokenError`: token could not be decoded
  - Raises `ProjectTokenKeyIdNotFoundError`: token "kid" did not exist
  - Raises `PublicKeyNotFoundError`: token's key was not in the db
- `create_key(project_id: UUID, pem: str) -> PublicKey`

  - Raises `PublicKeyDuplicateError`: If PEM is already used.
  - Raises `PublicKeyInvalidError` for invalid key.
  - Raises `ProjectNotFoundError` for missing project.
- `create_project_with_key(name: str, pem: str) -> tuple[Project, PublicKey]`

  - Raises `ProjectNameError`: If name is invalid.
  - Raises `PublicKeyInvalidError`: If PEM is invalid.
  - Raises `PublicKeyDuplicateError`: If PEM is already used.
- `validate_public_key(pem_data: str) -> None`

  Raises `PublicKeyInvalidError` for invalid key.

## project_repo

- `read_project(id: UUID) -> Project`

  Raises `ProjectNotFoundError` for missing project
- `delete_project(id: UUID) -> Project`

  Raises `ProjectNotFoundError` for missing project
- `create_project_with_key(name: str, pem: str) -> tuple[Project, PublicKey]`

  - Raises `ProjectNameError`: If name is invalid.
  - Raises `PublicKeyDuplicateError`: If PEM is already used.
- `create_key(project_id: UUID, pem: str) -> PublicKey`

  - Raises `PublicKeyDuplicateError`: If PEM is already used.
  - Raises `ProjectNotFoundError` for missing project.
- `read_key(id: UUID) -> PublicKey`

  Raises `PublicKeyNotFoundError` for empty row
- `read_first_keys(project_id: UUID, size: int) -> list[PublicKey]`
- `read_next_keys(project_id: UUID, size: int, last_time: datetime) -> list[PublicKey]`
- `delete_key(id: UUID, project_id: UUID) -> PublicKey`

  Raises `PublicKeyNotFoundError` for missing key
- `to_project(row: sqlite3.Row | None) -> Project`

  Raises `ProjectNotFoundError` for empty row
- `to_public_key(row: sqlite3.Row | None) -> PublicKey`

  Raises `PublicKeyNotFoundError` for empty row

## ProjectError
General parent error class for other more specific errors.

## ProjectNotFoundError
Project was not found.

## PublicKeyNotFoundError
Public key was not found

## ProjectTokenError
Raised when decoding a private key JWT resulted in jwt.InvalidTokenError.

## ProjectTokenKeyIdInvalidError
Raised when "kid", public key ID, from private key JWT is found to be invalid UUID.

## ProjectTokenKeyIdNotFoundError
Raised when "kid", public key ID, is not found from private key JWT.

