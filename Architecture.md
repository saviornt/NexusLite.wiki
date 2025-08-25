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

---

## Project Structure

The following is the current project structure, subject to change:

```text
NexusLite
├── src\
│   ├── api\
│   ├── bin\
│   ├── cache\
│   ├── cli\
│   ├── collection\
│   ├── crypto\
│   ├── database\
│   ├── document\
│   ├── export\
│   ├── import\
│   ├── query\
│   ├── recovery\
│   ├── utils\
│   └── lib.rs
├── tests\
│   ├── integration_tests\
│   │   ├── _support\
│   │   ├── api\
│   │   ├── cache\
│   │   ├── collection\
│   │   ├── crypto\
│   │   ├── database\
│   │   ├── document\
│   │   ├── export\
│   │   ├── import\
│   │   ├── query\
│   │   ├── recovery\
│   │   ├── utils\
│   │   ├── mod_lib.rs
│   │   └── mod.rs
│   ├── interactive\
│   ├── prop_tests\
│   │   ├── crypto\
│   │   ├── import\
│   │   ├── query\
│   │   ├── utils\
│   │   └── mod.rs
│   ├── all.rs
│   ├── integration_tests.rs
│   ├── interactive_tests.rs
│   └── prop_tests.rs
├── Cargo.lock
├── Cargo.toml
├── Project_Development.md
└── Project_Roadmap.md
```

---