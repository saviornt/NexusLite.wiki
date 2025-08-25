## Database Architecture

```mermaid
flowchart TD
    A[User Data <br> <i>JSON Formatted</i>] --> C[Cache <br> <i>cache.rs</i>]
  B[Imported Data <br> <i>import module</i>] --> C
    C --> D[WASP <br> <i>wasp.rs</i>]
  D --> E[Document <br> <i>document module</i>] --> H[Exported Data <br> <i>export module</i>]
    E --> F[Collection <br> <i>collection.rs</i>] --> H
  F --> G[Database <br> <i>database module</i>] --> H
```