# DocuGest · Functional System Analysis

This repository contains the functional modeling and data flow analysis for DocuGest, a document management system designed to centralize corporate files, manage version control, and audit queries.

## Repository Contents

The project brings together editable diagram source files, documentation, and visualization tools:

- **Data Flow Diagrams (DFD):** Hierarchical system modeling in `.drawio` / `.xml` format, structured from the context diagram down to process decomposition.
- **Black-Box Diagram:** High-level representation of the system's global inputs and outputs.
- **External Schemas:** Partial entity-relationship views associated with each subsystem and data store.
- **Interactive Viewer:** Self-contained HTML web application (`dfd_zoom_interactivo.html`) that allows navigating through diagram detail levels via zoom.
- **Project Report:** Technical document (`Practica2_DDSI.docx`) specifying data flows, data stores, and project tracking.

## Overall Model Architecture

The analysis is structured top-down across three levels of abstraction:

1. **Level 0 (Context Diagram):** Illustrates the interaction between the system as a central unit and the three main external entities (Administration, Personnel System, and User).
2. **Level 1 (Subsystems):** Breaks down functionality into five core processes connected through five shared data stores:
   - Identity and access management
   - Repository and version control
   - Review and approval
   - Organization, categories, and search
   - Auditing and statistics
3. **Level 2 (Subprocesses):** Details the internal operations of each module based on the defined functional requirements.

## How to View and Edit the Files

- **Editing diagrams:** The `.xml` and `.drawio` files can be opened and modified directly using the desktop app or the web version of [diagrams.net](https://app.diagrams.net/).
