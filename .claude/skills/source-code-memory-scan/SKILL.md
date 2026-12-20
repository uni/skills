---
name: source-code-memory-scan
description: Manually invoked scan of the whole project or one exact folder that creates or updates the filesystem memory graph used by the source-code-memory skill. Use only when the user explicitly invokes this skill or asks to scan or map the project or a folder into memory. Never trigger it automatically.
---

# Source Code Memory Scan

Scans the project filesystem and creates or updates the entries that the `source-code-memory` skill maintains. Follow that skill's entity model, relation types, naming rules and update procedure exactly. This skill only adds the scan scope and the order of work.

## Input

- **Scope**: either the whole project (the workspace root), or one folder given as a path. The folder must exist and be inside the workspace root. If it is not, stop and say so.

If the user gives no scope, ask which one they want before scanning.

## What to skip

- `.git` folder content and any folder content starting with `.` in name. Just skip folder content scanning and add folder entity with observations: []
- `node_modules` and other dependency folders
- `dist`, `bin` and other compilation output folders
- anything matched by the project's `.gitignore`

Scan everything else within the scope, including hidden files that are not ignored.

## Procedure

### 1. Enumerate

Use `glob` to list every folder and file within the scope, applying the skip list. Record each path relative to the workspace root.

Then find the subproject roots (see `source-code-memory`, "Entity types") by checking each folder for a project manifest. For a folder scan, check the folder's ancestors on disk, up to the workspace root, to find its scope. Record each entry's scope and `entityType`.

### 2. Load existing memory

Use `read_graph` to load the current graph. Keep only the entries that belong to the scope:

- for a whole-project scan, all folder and file entries
- for a folder scan, entries whose paths are inside that folder, plus the scoped folder's own entry

### 3. Plan the diff

Compare the disk listing with the stored entries:

- **new**: on disk, not in the graph
- **changed**: in both, with different observations, relations or `entityType`
- **removed**: in the graph, not on disk

Apply the naming and collision rules from `source-code-memory` before creating any name, including renaming an existing short-named entry to its qualified name. Keep qualified names as short as possible: use just one parent directory name plus the basename when that is unique, adding more ancestor directories only when needed. Do not overwrite a name that belongs to another path.

### 4. Create and update folders

Top-down, so a parent exists before its children:

- Create new folder entities, with their `entityType` from "Entity types" in `source-code-memory`, and observations listing their direct child names. Include the workspace root as `project_root` when it is new.
- Update the observations of changed folders so they exactly match the names on disk.
- Retype folders whose `entityType` does not match "Entity types", using the retype steps in `source-code-memory`.
- Create `folder_in_folder` relations for new folders. For a folder scan, the scoped folder's parent folder is not rescanned. Only add or remove the scoped folder's own name in that parent's observations, if the scoped folder is new or removed.

### 5. Read and record files

For each new or changed file:

1. Read the whole file.
2. Record its observations: classes with constructors, components, services, methods with visibility, functions, interfaces, types, and exported constants and variables. Methods, functions and constructors use the input and output rules in `source-code-memory`. Imports are not observations.
3. Collect its imports and re-exports, and classify each imported item:
   - item of another project file → `export` entity
   - item of a third-party package listed in the dependency manifest of the file's subproject (or the project root) → `lib` entity
   - built-in module of the language or runtime → `core` entity

   Entity names and observations follow `source-code-memory`, "Dependency entities". If an imported project file is outside the scope and not in the graph, do not create its `export` entity. Report it as unresolved.
4. Create the file entity with its `entityType` from "Entity types" in `source-code-memory`, and its `file_in_folder` relation to its folder.

Use batched `create_entities` and `create_relations` calls. Create dependency entities before the relations that point at them.

### 6. Dependency relations

For each file in scope, make its dependency relations match its current imports, using the relation types defined in `source-code-memory`: `file_depends_on_file`, `file_depends_on_lib` and `file_depends_on_core`.

- Create missing `export`, `lib` and `core` entities.
- Add the file's name to the observations of each endpoint it imports, and remove it from the observations of endpoints it no longer imports.
- Remove relations for imports that no longer exist with `delete_relations`, using the stored `relationType`.
- Remove any relation whose type is not defined in `source-code-memory`.
- Delete every dependency entity whose observations are empty.

### 7. Remove stale entries

For each removed entry, call `delete_entities`. This also removes its relations. Then remove its name from the parent folder's observations.

For a removed file, first note its dependency endpoints, delete the file's `export` entities, and remove the file's name from the observations of every endpoint it imported. Delete endpoints left with empty observations.

### 8. Verify

- Run `open_nodes` on a sample of new and changed entries, and check that they match the disk.
- Check that every file has exactly one `file_in_folder` relation and every non-root folder has exactly one `folder_in_folder` relation.
- Check that every folder's and file's `entityType` matches "Entity types" in `source-code-memory`.
- Check that every dependency entity's observations match its dependents and none is empty.

## Report

Finish with a short summary:

- scope scanned
- subproject roots found, with their paths
- counts of created, updated, and deleted entries, and counts per `entityType`
- test folders typed `<scope>_tests` because their test files mixed kinds or were missing
- relations created and removed
- collisions found, with both full paths for each, and the qualified names now used
- unresolved imports, with the file that contains each one

Do not add decisions, conventions or code style to the summary or to the graph.
