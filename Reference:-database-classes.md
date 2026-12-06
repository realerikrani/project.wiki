See the [SQL schema](https://github.com/realerikrani/project/blob/main/src/realerikrani/project/db.py).

The `project` table stores a `created_at_us` integer timestamp, measured in
microseconds since the Unix epoch. Project listings use it, with the project
ID as a tie-breaker, to paginate in newest-first order.

The `group_project` table associates projects with groups. Its composite
primary key is `(group_id, project_id)`, and its foreign key to `project`
cascades when a project is deleted. Group IDs are identifiers supplied by the
trusted-system integration; this API does not store group metadata.

> **Existing databases:** the application does not add `created_at_us` to an
> already-created project table. Migrate existing databases before upgrading;
> follow the migration instructions in the
> [project README](https://github.com/realerikrani/project#migrating-an-existing-database-from-version-1-to-2-project-app).

```mermaid
classDiagram
    direction LR
    project -- public_key
    class project{
        String name
        String id
        int created_at_us
    }
    class public_key{
        String pem
        int created_at
        String project_id
        String id
    }
    project -- group_project
    class group_project{
        String group_id
        String project_id
    }
```