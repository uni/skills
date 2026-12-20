---
name: source-code-memory
description: Automatic filesystem-structure memory of the current project, stored through the @uniu/memory-graph-mcp MCP server. Maps every folder and file, their classes, components, services, methods, functions, interfaces and types, and their dependencies on other project files, third-party libraries and language core. Use it automatically, without being asked, at the start of any task that needs project file structure, components, services or dependencies, before any file search, and at the very end of a task (after changes are done and tested) to save any change to that structure. Never use it for decisions, conventions or code style.
---

# Source Code Memory

The memory graph is an index of the project's filesystem. It records what exists on disk and how the pieces depend on each other. It never records decisions, conventions, code style, rationale, preferences or any other information that is not a structural fact in the files.

## Scope

Store and answer only:

- folders and files, and where they sit in the tree
- classes (with constructors), components, services
- methods, functions, interfaces and types
- dependencies on other project files, third-party libraries and language core

If a question is about decisions, conventions or code style, do not answer it from the graph and do not write such facts to it.

## Source of truth

The filesystem comes first. The graph is a cache of it.

- Before relying on a graph entry, confirm it on disk with `glob` or `read`.
- When the graph and the disk disagree, the disk wins. Correct the graph to match.
- Never report a file or folder as existing only because the graph says so.

## When to use it

**At the start of a task**, before any file search (`glob`, `grep`, `find`) and before answering questions about structure, components, services or dependencies:

1. `search_nodes` or `open_nodes` for the names involved.
2. Verify those paths on disk.
3. If an entry is missing or stale, read the relevant folders and files and record them (see Update procedure). For mapping a whole project, the user runs the `source-code-memory-scan` skill instead.

**At the very end of a task**, after all changes are made and tested: if the task added, removed, renamed or moved files or folders, or changed components, services or dependencies, update the graph. If nothing structural changed, do nothing.

## What to skip

- `.git` folder content and any folder content starting with `.` in name. Just skip folder content scanning and add folder entity with observations: []
- `node_modules` and other dependency folders
- `dist`, `bin` and other compilation output folders
- anything matched by the project's `.gitignore`

Scan everything else within the scope, including hidden files that are not ignored.

## Entity model

Every folder and every file is an entity. Names are the basename exactly as on disk. Files keep their extension.

### Folder entities

- `name`: folder basename, for example `auth` (qualified per Naming rules on collision)
- `entityType`: the folder type from "Entity types" below.
- `observations`: the basenames of every direct child file and every direct child folder, one name per observation, nothing else. Example: `["session.ts", "tokens.ts", "providers"]`. An empty folder has `[]`.

The workspace root is a folder entity too, with `entityType` `project_root`. Its observations are its top-level files and folders.

### Entity types

Every folder and every file has a specific type. Types are derived from the disk on every scan, never copied from the graph. `<scope>` below is `project` or `subproject`.

**Scopes.** The workspace root starts the `project` scope. Each subproject root starts a `subproject` scope that covers its whole subtree, until a deeper subproject root starts its own.

**Subproject roots.** A folder other than the workspace root that directly contains a project manifest (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle` or `build.gradle.kts`, `composer.json`, or the equivalent for its language) is a subproject root.

**Folder types.** The first matching rule wins:

1. Scope root (workspace root or subproject root) → `project_root` or `subproject_root`.
2. Named `test`, `tests` or `__tests__` → test type (see Test types).
3. Named `unit`, `integration` or `e2e` inside a test folder → `<scope>_unit_tests`, `<scope>_integration_tests` or `<scope>_e2e_tests`.
4. Direct child of a scope root with a name from the table below → that type.
5. Direct child of a scope root with any other name → `<scope>_<name>`.
6. Any other folder → the type of its parent folder.

| Type | Direct child of a scope root named |
|---|---|
| `<scope>_source` | `src` |
| `<scope>_docs` | `docs`, `doc`, `documentation`|
| `<scope>_configs` | `config`, `configs`, `configuration`, `deploy`, `deployment`, `infra`, `docker`, `db`, `database`, `prisma`, `migrations` |

`<name>` in rule 5 is the basename in lowercase, with leading dots removed and every run of other non-alphanumeric characters replaced by `_`. For example `public` → `subproject_public`, `.idea` → `project_idea`.

**Test types.** A test folder takes the kind shared by all test files directly inside it:

- `*.spec.*` or `*.test.*` → unit
- `*.int-spec.*` or `*.integration.*` → integration
- `*.e2e-spec.*` or `*.e2e.*` → e2e

If all test files share one kind, the type is `<scope>_<kind>_tests`. If the kinds are mixed, or there are no test files, the type is `<scope>_tests`.

**File types.** The first matching rule wins:

1. Name matches `*.config.*`, `*.json`, `*.yml`, `*.yaml`, `*.toml`, `*.env`, `*.env.*`, `*.lock`, `Dockerfile`, or starts with `.` → `<scope>_configs`.
2. Test file pattern from Test types → `<scope>_<kind>_tests`.
3. Inside a folder that is not a scope root → the type of that folder.
4. `*.md` → `<scope>_docs`.
5. Anything else in a scope root → `<scope>_<name>`, where `<name>` is the basename without extension, normalized as above. For example `scan-memory.cjs` in the project root → `project_scan_memory`.

### File entities

- `name`: file basename with extension, for example `session.ts` (qualified per Naming rules on collision)
- `entityType`: the file type from "Entity types" below.
- `observations`: only the items below that the file actually contains. Each observation is one fact.

| Item | Observation format | Example |
|---|---|---|
| Class | `class <Name>` | `class SessionStore` |
| Class constructor | `constructor(<arg>: <type>, ...)` | `constructor(ttl: number)` |
| Component or Controller| `Component` or `Controller`| `Component` |
| Service or Injectable| `Service` or `Injectable`| `Service` |
| Method | `[<visibility>] <method> (<arg>: <type>, ...): <return type>` | `[private] get (key: string): Session \| undefined` |
| Function | `func <name>(<arg>: <type>, ...): <return type>` | `func parseConfig(path: string): Config` |
| Interface | `interface <Name>` | `interface Session` |
| Type | `type <Name>` | `type SessionId` |
| Exported constant or variable | `const <NAME>` or `var <name>` | `const MAX_TTL` |

Rules for the table:

- Visibility is the language's own modifier: `public`, `private`, `protected`, `internal`, `package`, and so on. If the language has none, omit the bracket.
- Argument and return types are the declared types, written as declared.
- A callable with no arguments writes empty parentheses, for example `clear [public] ()`.
- A callable with no output (no return value, or a return declared as `void`) omits the return part entirely.
- An argument with no declared type is written as its name only.
- Never write placeholder words for missing input or output, such as `untyped`, `undefined`, `any`, `unknown`, `void`, `none` or `null`.
- Include every function and method the file declares, private ones too.
- Record only constants and variables that other files can access (exported or otherwise publicly visible). Skip all others.
- Do not list imports in observations. Imports are stored as relations (see below).

## Relation types

Relations store only `from`, `to` and `relationType`. The use cases below are guidance for when to create and read each type. They are not stored on the relation.

| Relation type | From → To | Use case |
|---|---|---|
| `file_in_folder` | file → folder | Find the folder that holds a file, or list a folder's files. |
| `folder_in_folder` | child folder → parent folder | Walk up the tree. |
| `file_depends_on_file` | importing file → `export` entity of the imported item | Before editing a file, see what it relies on. |
| `file_depends_on_lib` | file → `lib` entity of the imported item | Find which files use a library item, for example before upgrading or removing it. |
| `file_depends_on_core` | file → `core` entity of the imported module | Find files that rely on a built-in module, for example before a runtime migration. |

Structural relations:

- Every file has exactly one `file_in_folder` relation, to its containing folder.
- Every folder except the project root has exactly one `folder_in_folder` relation, to its parent folder.

Dependency relations:

- Each imported item of a project file gives one `file_depends_on_file` relation, to that item's `export` entity.
- Each named, default or namespace import from a third-party package gives one `file_depends_on_lib` relation, to that item's `lib` entity.
- Each built-in module import gives one `file_depends_on_core` relation, to that module's `core` entity.

Dependents are not stored as relations. Each dependency entity lists its dependents in its observations, so "which files use X" is read from X's observations.

### Dependency entities

Dependency entities are the endpoints of the dependency relations. They are not folders or files, so they have no `file_in_folder` relation.

- `export`: an item exported by a project file. `name`: the imported file's stored name, then `_`, then the item. Example: `session.ts_SessionStore`.
- `lib`: an item of a third-party package. `name`: the import specifier without a leading `@`, then `_`, then the item. Example: `@angular/core_Component`.
- `core`: a built-in module of the language or runtime. `name`: the language or runtime, then `_`, then the module without a `node:` prefix. Example: `node-core/fs`, `node-core/fs/promises`.

Item rules for `export` and `lib`:

- Named import → the imported name, for example `Component`.
- Default import → `default`.
- Namespace import (`* as x`), side-effect import (`import 'x'`) or whole-module import → `*`.

A `core` entity covers the whole module, so it has no item.

`entityType` is `export`, `lib` or `core`. `observations` lists the names of the files that depend on the entity, one name per observation, no duplicates. Example for `angular/core_Component`: `["app.component.ts", "login-form.component.ts"]`. A dependency entity with no dependents is deleted.

Create dependency entities before the relations that point at them.

## Naming rules

- Default name: the basename (`auth.ts`, `auth`). Names must be unique across the whole graph.
- Before creating an entity, check the graph for a collision. A candidate name collides when:
  - an existing entity has the same name for a different path, or
  - the candidate equals a path segment of an existing qualified name (for example `auth` against `api/src/app/features/auth`), or
  - an existing short name is a segment of the candidate's qualified name.
- On collision, qualify both entries: the existing entry and the new one. Strive to shorten qualified names: use the basename prefixed by just one parent directory name, for example `20261120120000_my_name/migration.sql` for `/migrations/20261120120000_my_name/migration.sql`.
- Only when that shortened name still collides (per the collision checks above), prepend more ancestor directory names until it is unique. Use the full path relative to the workspace root, with `/` separators, for example `api/src/app/features/auth/auth.service.ts`, only when no shorter suffix is unique.
- Renaming the existing entry means: create the qualified entity with its observations, recreate its relations on the new name, then `delete_entities` the short name. Update the parent folder's observations to the new name.
- A folder's observations list each child by its stored name (short or qualified).
- Dependency entities are never qualified. An `export` name uses the imported file's stored name, so it is qualified when that file is.
- Never overwrite an entry that belongs to another path. Never guess which one to keep.
- Report every qualified name in the final answer, with the full paths it was created for and the shortened qualified name used.

## Update procedure

Use this whenever files, folders or dependencies change.

1. **Collect.** Use `open_nodes` on the affected names. Note which exist and which are new.
2. **Create new entries** in this order, using batched calls: folders (top-down), then files, then dependency entities, then relations.
3. **Structural relations.** Create `file_in_folder` and `folder_in_folder` for each new entry.
4. **Observations.**
   - Folder: make the observations exactly match the names on disk. Use `delete_observations` for names that are gone and `add_observations` for new ones. If the `entityType` does not match "Entity types", retype it: `open_nodes` to capture its observations and relations, `delete_entities`, recreate it with the new type, then recreate every relation that pointed at it. `delete_entities` also removes its children's relations to it.
   - File: make the observations match the items in the file now. Use `delete_observations` and `add_observations` for the differences.
   - Dependency entity: make the observations match its dependents, the files that have a `file_depends_on_*` relation to it. Use `delete_observations` and `add_observations` for the differences.
5. **Dependencies.** For each changed import, add or remove the relation and update the observations of its endpoint in the same step. Use `delete_relations` with the exact stored `relationType`. If an endpoint has no dependents left, `delete_entities` it.
6. **Removed entries.** For a removed file, use `open_nodes` first to note its `file_depends_on_*` endpoints and its `export` entities. Then `delete_entities` on the removed names. This also removes their relations. Remove the file's name from the observations of each endpoint, and delete any endpoint left with no observations. Delete the file's `export` entities, and treat each file that imported them as changed (step 5). Then remove the name from the parent folder's observations.
7. **Renamed or moved entries.** Treat as removal plus creation. Moving a folder means recreating every entry inside it, because each relation depends on the old names. A renamed file also gets new `export` names, so its importers are changed files (step 5).
8. **Verify.** Run `open_nodes` on the changed names. Check that every dependency entity's observations match its dependents and none is empty. Check that every entity and relation type is one defined in this skill. Check the disk again for anything that was skipped or failed, and report it.

Creation calls return `skipped` for names that already exist. Those are not errors, but if a skipped name should have been new, it is a naming collision (see above).

## Storage

The graph lives in one JSONL file for this project:

```
<path>/.claude/memory/source-code-memory.jsonl
```

Create the `.agents\memory` folder if it does not exist. Use this exact path for every run, so the same graph is read and written by both skills and across sessions. Requires Node.js 24 or later.

### Replace the `<absolute_path>` placeholder

On the first run, if this file still contains the `<absolute_path>` placeholder, replace every occurrence of it in this file with the real absolute path of the workspace root (for example `C:\Users\me\project` or `/home/me/project`), using forward slashes on non-Windows systems. This makes the storage path, command-line examples and client configuration concrete.

- Replace only the placeholder text, never the surrounding `/source-code-memory.jsonl` or `\\source-code-memory.jsonl` parts.
- Inside JSON strings, keep the doubled backslashes on Windows.
- If the `<absolute_path>` placeholder is absent, this step is already done: skip it and change nothing.

Optional limits `--max-entities`, `--max-relations` and `--max-file-bytes` can refuse writes. If a write is refused, remove stale entries before retrying.

## Running the server over stdio

stdio is the default transport. The MCP client starts the server as a child process and talks to it over stdin/stdout, so nothing has to be started by hand.

### Run it from the command line

Use this to check that the server starts and to test it with the MCP Inspector:

```powershell
npx -y @uniu/memory-graph-mcp --memory-file-path "<absolute_path>/source-code-memory.jsonl"
```

On Windows, `npx` is a batch script, so launch it through `cmd /c` when a program (rather than a shell) is starting it:

```powershell
cmd /c npx -y @uniu/memory-graph-mcp --memory-file-path "<absolute_path>/source-code-memory.jsonl"
```

### Client configuration

Add this to the MCP client's configuration (for example `mcpServers` in `opencode.json` or the client's MCP settings file):

```json
{
   "mcp": {
      "memory": {
         "type": "local",
         "command": [
            "npx",
            "-y",
            "@uniu/memory-graph-mcp",
            "--memory-file-path",
            "<absolute_path>\\source-code-memory.jsonl"
         ]
      }
   }
}
```

Backslashes must be doubled inside JSON strings. The client starts the server itself, so the command above is only needed for manual checks. Avoid running a second copy against the same file.

### Verify

After the client connects, call `read_graph` with `observationLimit: 0`. An empty graph returns no entities or relations and no error. If the call fails with a file error, check that the `.agents\memory` folder exists.

## Troubleshooting

- **Relation creation fails**: one endpoint does not exist. Create the entity first.
- **Relation delete reports 0**: `relationType` does not match exactly. Read the stored type with `open_nodes`.
- **Entity skipped on create**: the name already exists. Check whether it is the same path or a collision.
- **Graph shows a file that is not on disk**: remove it with `delete_entities` and update its parent folder.
