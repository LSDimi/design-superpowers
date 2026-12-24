# DS Context Loader

> Shared step loaded by ds-producer and ds-consumer workflows. Run this as Step 0 before any workflow logic.

## Purpose

Read and validate `.ds-context.md` from the project root. Extract structured fields for the current workflow. Report missing required fields clearly.

## Procedure

### Step 1: Locate context file

Read `.ds-context.md` from the project root (same directory as `DESIGN.md` or `CLAUDE.md`).

**If missing:** Stop. Tell the user:
> "This workflow requires a `.ds-context.md` file at the project root. Run `/ds-make` to scaffold your DS and create this file, or add it by hand with `ds.name`, `ds.slug` and `ds.maturity` (enterprise workflows also need `governance.cascade` and `figma.libraries`), using the schema in `${CLAUDE_PLUGIN_ROOT}/skills/shared/ds-context-schema.md`."

### Step 2: Parse frontmatter

Extract the YAML frontmatter between `---` delimiters. Parse into structured fields.

### Step 3: Validate required fields

**Always required:**
- `ds.name` — DS name
- `ds.slug` — machine name
- `ds.maturity` — must be one of: `greenfield`, `defined`, `system`, `enterprise`

**Required for L3 (enterprise) workflows:**
- `ds.maturity` or `governance.tier` — at least one must be `enterprise`
- `governance.cascade` — at least 2 stages
- `figma.libraries` — at least 1 library with a role

**If a required field is missing:** Ask the user to provide it. Offer to write it back to `.ds-context.md`. A missing field blocks only the step that needs it; finish the analysis and planning, and say which step was skipped and why.

| Missing field | Blocks |
|---------------|--------|
| `ds.name`, `ds.slug` | Steps that name files, tokens or releases |
| `ds.maturity` and `governance.tier` (neither is `enterprise`) | L3 workflows |
| `governance.cascade` | Publishing |
| `figma.libraries` | Steps that read or write Figma libraries |

### Step 4: Apply defaults for optional fields

| Field | Default |
|-------|---------|
| `tokens.collections` | `["primitive", "semantic", "component"]` |
| `tokens.format` | `"figma-variables"` |
| `governance.versioning` | `"semver"` |
| `governance.lint.tool` | `"none"` |
| `governance.docs.tool` | `"none"` |

### Step 5: Check Figma adapter

Read `figma.adapter`:
- If `pluginos` → use PluginOS tools for any Figma operations in this workflow
- If `figma-mcp` → use classic Figma MCP tools — see `${CLAUDE_PLUGIN_ROOT}/skills/shared/figma-adapter.md` for tool mapping and the three documented exceptions
- If unset → follow the detection flow in `${CLAUDE_PLUGIN_ROOT}/skills/shared/figma-adapter.md`: a connected PluginOS bridge is still used, and the install pitch fires only when PluginOS tools are missing

### Step 6: Return context object

Make the following values available to the workflow:

```
ds.name, ds.slug, ds.version, ds.maturity
figma.adapter, figma.status, figma.libraries[]
tokens.collections, tokens.format, tokens.export_path
governance.tier, governance.cascade[], governance.lint.tool,
governance.lint.command, governance.docs.tool, governance.docs.repo,
governance.versioning
code.framework, code.component_libs, code.token_import
product.name, product.docs_url, product.personas[]
fonts.inventory_path, fonts.figma_inventory_path, fonts.last_scan
```

Plus any free-form prose from the body section as `ds.notes`.

## Usage in workflows

Every ds-producer and ds-consumer workflow begins with:

> **Step 0 — Load context:** Follow `${CLAUDE_PLUGIN_ROOT}/skills/shared/ds-context-loader.md`. Extract `ds.name`, `governance.cascade`, `figma.libraries`, and any other fields this workflow needs. If the file is missing or invalid, stop and guide the user. If a field is missing, block only the step that needs it.

Individual workflows then reference specific context values like `{{ds.name}}`, `{{governance.cascade}}`, `{{governance.lint.command}}` etc. These are not literal template variables — they mean "use the value you loaded in Step 0."
