
<p align="left">
  <img src="src/resources/IconAssets/PDFocus_Logo1.png" alt="PDFocus logo" width="150"/>
</p>

## PDFocus

PDFocus is a desktop application that enhances how you read by applying the Bionic Reading technique to PDF files. Built with Java and JavaFX, it bolds words to guide your eyes through text more efficiently, helping you read faster and stay focused longer. Using Apache PDFBox for text processing the app allows you to upload and apply bionic reading formatting to PDF documents. The following features offers a seemless experience in your document processing toolkit:

* Import and process standard PDF files
* Convert and format text using Bionic Reading algorithm
* Export enhanced "Bionified" PDF files
* Built in document management for ease of access and manipulation
* Clean navigatable UI to maximize document enhancement environment

## Stack
* Java (core logic)
* JavaFX (UI: FXML/CSS)
* Apache PDFBox (PDF parsing and manipulation)
* Jackson (JSON serialization and deserialization)

### Dependencies
All libraries are included in `lib/`:
- **JavaFX SDK 24.** UI, FXML and CSS.
- **Apache PDFBox 3.0.5.** PDF parsing, rendering and writing.
- **Jackson 2.19.** Reading and writing the JSON settings.

## System Architecture
The application is split into three layers:
1. **UI layer.** Three JavaFX screens, each made of an FXML view and a controller.
2. **Bionic Reading engine.** Uses Apache PDFBox to rebuild the text of a PDF in Bionic Reading format.
3. **Local storage.** A JSON settings file and an output folder on the user's machine.

Everything is ran localy, no network calls are made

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
### On Startup:
`PDFocus_Main` launches the JavaFX application. On first run it creates `%APPDATA%\PDFocus\settings.json` from the default config bundled in `resources/defaultConfig`, with `${user.home}` swapped for the user's real home folder. This file stores the user settings for the application. Then it opens the Upload screen.

### UI layer
Each screen is an FXML file in `resources/FXMLSource`, styled with `PDFocusStyle.css` and backed by a controller class:
 
| Screen | Controller | Responsibility |
|---|---|---|
| Upload | `UploadScene_Contrl` | Selects a PDF by drag-and-drop or the file browser, shows a preview of its first page, starts, cancels or stops generation, and opens the finished file. |
| Documents | `DocumentsScene_Contrl` | Lists the PDFs in the output folder as buttons that open each file, and can open the folder in the file explorer. |
| Settings | `SettingsScene_Contrl` | Lets the user choose the output folder and saves the settings back to `settings.json`. |
 
When the user navigates, a controller loads the next FXML file and swaps it into the current stage. Each controller reads `settings.json` itself, through Jackson and the `PDFocusSettings` model.

## Bionic Reading Pipeline
Generation runs in a JavaFX `Task` on its own thread, so the UI stays responsive and the user can stop a job partway. If the window is closed, the running task is cancelled.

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

- **`BR_Generate_Struct`** manages the whole run. It opens the source PDF and a working copy, then parses each page's content stream and removes every text block (`BT` … `ET`). Images, shapes and layout stay in place. It also checks the page transform (`cm`) to tell whether the document is flipped, and the **Flip Text** option can override that check. Once every page is done, it saves the result as `<name>_BR_v1.pdf`. If that name is taken, it moves on to `_v2`, `_v3` and so on.
- **`BR_Generate_Text`** extends PDFBox's `PDFTextStripper`. For each page it reads the original text from the source PDF, which gives the exact position and font size of every character. It then writes the text onto the copy at those same positions. For each word, the first half of the letters (rounded up) uses Times New Roman Bold and the rest uses regular Times New Roman. Characters other than letters, such as punctuation and math symbols, use XITS Math. All fonts are embedded in the output PDF.

#### Main Interface
<img src="screenshots/main-ui.png" alt="Main Interface" width="600"/>

#### Bionic Reading Generation
<img src="screenshots/document-gen.png" alt="Document Interface" width="600"/>

#### Results
<img src="screenshots/bionified-document.png" alt="Bionified Document" width="600"/>

## Installation
### !Windows 11 Only!
Download the latest .exe from the [releases](https://github.com/GioSMDev/PDFocus/releases) page.

## Known Problems
* PDFs converted from .docx format get flipped when bionic reading is applied: Temp Fix -> check the "Flip Text" box before generating "bionified" document.
* Scanned PDF documents result in inconsistent character mapping, particularly with special math symbols.
* Dark mode not yet implemented (will be by next release)







