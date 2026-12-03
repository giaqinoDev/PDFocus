### System overview

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
flowchart TB
    User(["User"])
    Main["PDFocus_Main<br/>app startup"]

    subgraph UI["JavaFX screens"]
        direction LR
        Upload["Upload<br/>screen"]
        Docs["Documents<br/>screen"]
        Settings["Settings<br/>screen"]
    end

    Task["Background task<br/>(own thread)"]
    Engine["Bionic Reading engine<br/>(Apache PDFBox)"]
    Out[("Output folder")]
    Cfg[("settings.json<br/>in AppData")]
    OS["OS PDF viewer /<br/>file explorer"]

    User --> UI
    Main --> Upload
    Main -->|first run| Cfg
    UI <-->|Jackson| Cfg
    Upload -->|Generate| Task
    Task --> Engine
    Engine -->|save PDF| Out
    Docs -->|list PDFs| Out
    Upload -->|open result| OS
    Docs -->|open folder| OS
```

### Bionic Reading pipeline

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
flowchart TB
    A[/"Source PDF"/]
    B["Load source + working copy<br/>(BR_Generate_Struct)"]
    C["Strip all text<br/>from the copy"]
    D["For each page<br/>(BR_Generate_Text)"]
    E["Read each character's<br/>position and size"]
    F["Bold the first half<br/>of every word"]
    G["Write text back with<br/>embedded Times fonts"]
    H[("Save bionified PDF<br/>to output folder")]

    A --> B --> C --> D --> E --> F --> G
    G -->|next page| D
    G -->|done| H
```
