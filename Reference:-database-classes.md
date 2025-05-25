```mermaid
classDiagram
    direction LR
    project -- public_key
    class project{
        String name
        String id
    }
    class public_key{
        String pem
        int created_at
        String project_id
        String id
    }
```