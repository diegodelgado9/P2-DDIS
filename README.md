# DocuGest · System Functional Analysis

This repository contains the functional modeling and data flow analysis of **DocuGest**, a document management system designed to centralize corporate files, manage document versions, and audit user access and queries.

## Repository Contents

The project includes both the editable source files for the diagrams and the accompanying technical documentation:

- **Data Flow Diagrams (DFDs):** Hierarchical system modeling in `.drawio` / `.xml` format, structured from the context diagram down to individual process decompositions.
- **Black Box Diagram:** High-level representation of the system's overall inputs and outputs.
- **External Schemas:** Partial views of entities and relationships associated with each subsystem and data store.
- **Project Report:** Technical documentation (`Practica2_DDSI.docx`) covering data flows, data stores, and project progress tracking.

## Overall Model Architecture

The analysis follows a top-down approach and is structured into three levels of abstraction:

1. **Level 0 (Context Diagram):** Illustrates the interaction between the system as a central entity and its three main external actors: Administration, HR System, and User.

2. **Level 1 (Subsystems):** Breaks down the system's functionality into five main processes connected through the two primary data stores (`A1 Employees` and `A2 Documents`), which are further decomposed into five data stores (`A1`–`A5`) at the next level:
   - Identity and Access Management
   - Document Repository and Version Control
   - Review and Approval
   - Organization, Categories, and Search
   - Auditing and Statistics

3. **Level 2 (Subprocesses):** Provides a detailed breakdown of each module's internal operations based on the defined functional requirements.

## Viewing and Editing Files

- **Diagram Editing:** `.xml` and `.drawio` files can be opened and edited directly using the desktop application or the web version of [diagrams.net](https://app.diagrams.net/).
