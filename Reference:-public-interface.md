The following can be imported after `pip install realerikrani-project`.

```py
from realerikrani.project import *  # Or specific item from below
```

## Project
The central class. Things people work on. Has a name and an ID.

## PublicKey
The class for associating a PEM-format public key with a project to verify the signatures of authorisation tokens that protected endpoints  require.


## register_project
The function that takes in Flask app as an argument and returns it back with "/projects" and "/keys" blueprints, custom error handling and datetime-to-isoformat JSON fields converter.

## bearer_extractor
...

## payload_converter
...

## project_repo
...

## project_service
...

## ProjectError
...

## ProjectNotFoundError
...

## ProjectTokenError
...

## ProjectTokenKeyIdInvalidError
...

## ProjectTokenKeyIdNotFoundError
...

## PublicKeyNotFoundError
...