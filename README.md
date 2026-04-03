## Model to Equipment ID Linking

```mermaid
flowchart TD
    A([Start]) --> B[Brand advisor enters Make and Model]
    B --> C[System: Model identification]
    C --> D{Model exists in current masterlist?}

    D -- Yes --> E[Brand advisor assigns Equipment ID]
    E --> F[System checks ownership of Equipment ID]
    F --> G{User is owner?}

    G -- Yes --> H[System auto-validates link between Model and Equipment ID]
    H --> I([End])

    G -- No --> J[Add item to owner's backlog]
    J --> K[Trigger Validation process]
    K --> L([End])

    D -- No --> M[Add model reference to Data Steward backlog]
    M --> N[Trigger Create New Make Schema process]
    N --> O[Inform user]
    O --> P([End])
```