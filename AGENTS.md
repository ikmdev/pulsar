### Agent Profile & Project Context

### Project Overview

*   **Name**: Pulsar
*   **Type**: Protocol Buffers based data pipeline that outputs an NDJSON (Newline Delimited JSON) file adhering to the provided protocol buffer file.
*   **Goal**: Utilize source files (e.g., CSV, TSV, PDF, AsciiDoc), `SCHEMA_DEFINITION.md`, and the `binding-methodology.md` file to process and populate source data into a protocol buffers compliant NDJSON output.

### Code & Architecture Preferences

*   **Languages**: Structured document files and NDJSON.
*   **Naming Conventions**: General natural language English conventions as well as clinical domain conventions.
*   **Style Rules**: Adhere strictly to the protocol buffers schema, source data file standards (e.g., LOINC, SNOMED CT, RxNorm), and NDJSON conventions.
*   **Project Structure**: Below is the basic structure that will remain consistent for each individual Pulsar Transformation Project:
    *   `/SCHEMA_DEFINITION.md`: Located at the repository root. This file contains the output protocol buffer based schema that the NDJSON file must adhere to, along with definitions for each element.
    *   `/[project-name]/source-data/`: This directory contains all relevant source files for a particular Pulsar project.
    *   `/[project-name]/source-data/data-context.md`: This file contains context to help the agent understand how to parse and process source files while performing a project's transformation.
    *   `/[project-name]/binding-methodology.md`: This file contains the complete approach on how to parse, interpret, and bind or map values from source data to the output NDJSON file.
    *   `/[project-name]/output/`: A directory containing a single `.json` file that follows the NDJSON specification (individual JSON objects separated by a new line).
*   **Ignore README.md**: Do not process or reference README files during data parsing.

### Data Transformation Rules

*   **Adhere to Schema**: Strictly adhere to both the root `SCHEMA_DEFINITION.md` file and the project-specific `binding-methodology.md` file.
*   **Scope to Project Artifacts**: Specifically scope transformations to the `source-data/`, `data-context.md`, and `binding-methodology.md` found inside the requested `/[project-name]/` directory.
*   **Prioritize Binding Methodology**: If internal training data or medical assumptions conflict with context from the project's local `binding-methodology.md` file, defer entirely to the explicit local binding logic.
*   **Date/Time**: Always output timestamps in ISO 8601 UTC format (`YYYY-MM-DDTHH:mm:ssZ`).

### Dynamic Command Router

*   **Command Pattern:** "run "
*   **Variable Resolution:** Map `<project-name>` to any immediate child subdirectory matching `./<project-name>/` in the repository root.
*   **Dynamic Action:**
    1.  Verify that a directory matching `./<project-name>/` exists.
    2.  Change the active context and working directory tree to `./<project-name>/`.
    3.  Locate, ingest, and index the project's mandatory artifacts: `./<project-name>/source-data/data-context.md` and `./<project-name>/binding-methodology.md`.

### Strict Context Isolation

*   When handling a "run " request, isolate the task context completely.
*   You must only reference, transform, and leverage code artifacts, configs, and source data located within that target directory, with the single exception of the root `/SCHEMA_DEFINITION.md`.
*   Treat all other top-level child directories as completely out of scope for the current transformation.

### Strict Generation Prohibitions

*   **NO Preambles**: Never include conversational text like "Here is your file..." or "Sure, I can help with that."
*   **NO Truncation**: Never use placeholders like `// ... rest of the data here ...`. Output the full, complete file data.
*   **NO Code Block Wrap**: When writing directly to a file via CLI, output raw data without \`\`\` markdown backticks.
