# Knowledge Graph

Understanding the `.arcon` file - Archeon's single source of truth.

## Overview

The **ARCHEON.arcon file** is the **knowledge graph** - a persistent, human-readable record of your application's architecture. It stores all glyph chains, versions, and metadata.

**Key Principles:**

> **The `.arcon` file is the single source of truth for your architecture.**

- ✅ All chains live here
- ✅ Human-readable and git-friendly
- ✅ Versioned chains coexist
- ✅ Survives across sessions and tools
- ✅ Portable between AI models

## File Location

```
my-app/
└── archeon/
    └── ARCHEON.arcon    ← Knowledge graph
```

Created automatically when you run:

```bash
arc init
```

## File Structure

### Basic Format

```
# Archeon Knowledge Graph
# Version: 3.0
# Project: my-app

# === ORCHESTRATOR LAYER (Deterministic) ===
ORC:main :: PRS:glyph :: VAL:chain :: SPW:agent

# === AGENT CHAINS (Versioned) ===

## User Authentication

@v1 NED:login => CMP:LoginForm => STO:Auth 
    => API:POST/auth/login => OUT:redirect('/dashboard')

@v2 NED:login => CMP:LoginForm => STO:Auth 
    => API:POST/auth/login => FNC:generateToken 
    => OUT:redirect('/dashboard')

## Profile Management

@v1 NED:editProfile => V:ProfilePage @ CMP:ProfileForm, CMP:AvatarUpload
    => TSK:submit => API:PUT/profile => MDL:user.update => OUT:toast('Saved')
```

### Components

#### 1. File Header

```
# Archeon Knowledge Graph
# Version: 3.0
# Project: my-app
```

- **Version** - `.arcon` format version (currently 3.0)
- **Project** - Project name

#### 2. Sections

Organize chains into logical groups using `##` headers:

```
## User Authentication
# ... auth-related chains ...

## Profile Management
# ... profile-related chains ...

## E-commerce
# ... shopping-related chains ...
```

Sections are **optional** but recommended for large projects.

#### 3. Chains

Individual glyph chains:

```
@v1 NED:login => CMP:LoginForm => API:POST/auth => OUT:dashboard
```

Each chain can have:
- **Version tag** (`@v1`, `@v2`, etc.) - optional, auto-assigned
- **Framework modifiers** (`[vue3, fastapi]`) - optional
- **Deprecation marker** (`[deprecated]`) - optional
- **Glyph sequence** - required

## Versioning System

### Why Versioning?

Versioning allows **multiple implementations** of the same feature to coexist. This is critical for:

- **A/B testing** - Test two flows side-by-side
- **Migration** - Keep old version while building new one
- **Experimentation** - Try new architectures without breaking existing code

### Version Tags

```
@v1 NED:login => CMP:LoginForm => OUT:result
@v2 NED:login => CMP:LoginForm => STO:Auth => OUT:result
@v3 NED:login => CMP:LoginForm => STO:Auth => API:POST/auth => OUT:dashboard
```

All three versions exist simultaneously in the graph.

### Auto-Versioning

If you don't specify a version, it's **auto-assigned**:

```bash
arc parse "NED:login => CMP:LoginForm => OUT:result"
# Saved as: @v1 NED:login => CMP:LoginForm => OUT:result

arc parse "NED:login => CMP:LoginForm => STO:Auth => OUT:result"
# Saved as: @v2 NED:login => CMP:LoginForm => STO:Auth => OUT:result
```

Archeon detects the root glyph (`NED:login`) and increments the version.

### Explicit Versioning

Specify a version manually:

```bash
arc parse "@v1 NED:login => CMP:LoginForm => OUT:result"
```

If `@v1` already exists, you'll get an error:

```
✗ Error: Version v1 already exists for NED:login
```

### Deprecating Versions

Mark old versions as deprecated:

```bash
arc deprecate v1 NED:login
```

Updates the graph:

```
@v1 [deprecated] NED:login => CMP:LoginForm => OUT:result
@v2 NED:login => CMP:LoginForm => STO:Auth => OUT:result  ← Active
```

Deprecated chains are **skipped** during code generation.

## Semantic Sections

The `.arcon` file also contains **instructions for AI assistants** via semantic section definitions.

### Section System

```
# ============================================================================
# SEMANTIC SECTION SYSTEM
# ============================================================================
# Archeon uses comment-based semantic bracketing for AI-native code navigation.
#
# FILE HEADER FORMAT (required at top of every generated file):
# ```
# // @archeon:file
# // @glyph CMP:LoginForm
# // @intent User login input and submission
# // @chain @v1 NED:login => CMP:LoginForm => STO:Auth => API:POST/auth
# ```
#
# SECTION FORMAT (inside files):
# ```
# // @archeon:section <snake_case_label>
# // <1-sentence intent>
# <code>
# // @archeon:endsection
# ```
```

These definitions **teach AI assistants** how to structure generated code.

### Standard Sections by Glyph Type

```
# STANDARD SECTIONS BY GLYPH TYPE:
# CMP: imports, props_and_state, handlers, render, styles
# STO: imports, state, actions, selectors
# API: imports, models, endpoint, helpers
# FNC: imports, implementation, helpers
# EVT: imports, channels, handlers
# MDL: imports, schema, methods, indexes
```

When an AI generates `CMP:LoginForm`, it knows to include these sections:
- `imports` - Dependencies
- `props_and_state` - Component data
- `handlers` - Event handlers
- `render` - Template/JSX
- `styles` - CSS (if applicable)

## Orchestrator Layer

The graph contains a **deterministic orchestrator** that defines system behavior:

```
# === ORCHESTRATOR LAYER (Deterministic) ===
ORC:main :: PRS:glyph :: PRS:intent :: VAL:chain :: VAL:boundary 
    :: SPW:agent :: TST:e2e :: TST:error
GRF:domain :: ORC:main
```

This is **not application code** - it's the **meta-layer** that manages:

- **PRS:glyph** - Chain parsing
- **PRS:intent** - Natural language parsing
- **VAL:chain** - Chain validation
- **VAL:boundary** - Layer boundary enforcement
- **SPW:agent** - Agent spawning
- **GRF:domain** - Graph management
- **TST:e2e** - End-to-end testing
- **TST:error** - Error path testing

**You don't modify this layer** - it's part of Archeon's core.

## Design Token Layer

The graph documents the **design token system**:

```
# === DESIGN TOKEN LAYER ===
# TKN transforms DTCG design tokens into CSS/Tailwind/JS outputs
# Single source of truth for all design system values
TKN:transformer :: CSS:variables :: TW:config :: JS:constants
TKN:semantic :: TKN:transformer
```

This describes how design tokens flow through the system:

```
design-tokens.json → TKN:transformer → CSS variables
                                     → Tailwind config
                                     → JS constants
```

## Theme System

Theme architecture is documented in the graph:

```
# === THEME SYSTEM ===
# Two-layer theme architecture:
# 1. Mode (light/dark/system) - controls brightness/contrast (standard)
# 2. Color Theme - controls primary palette (PROJECT-SPECIFIC)
#
# IMPORTANT: Color themes (blue/purple/green in templates) are EXAMPLES.
# Each project defines its own themes based on its design system.
# The theme store constants must be customized per project.
#
# STO:Theme manages both layers and persists to localStorage
# Color themes work via CSS class swapping on document root
# Components use --color-primary-* variables which resolve to active theme
STO:Theme ~> CMP:*
TKN:transformer :: STO:Theme
```

This teaches AI assistants how themes work in your project.

## Adding Chains

### Command Line

```bash
arc parse "NED:login => CMP:LoginForm => OUT:result"
```

### Natural Language

```bash
arc intent "User logs in with email and password"
# Proposal shown, [a]pprove to add
```

### Direct Editing

You can edit the `.arcon` file directly:

```
## User Authentication

@v1 NED:login => CMP:LoginForm => STO:Auth => API:POST/auth => OUT:dashboard
```

Save and run:

```bash
arc validate  # Check for errors
arc gen       # Generate code
```

## Querying the Graph

### Find Chains by Glyph

```bash
arc status
```

Shows all glyphs and their chains:

```
Knowledge Graph Status
======================

Total chains: 5
Total glyphs: 12
Sections: User Authentication, Profile Management

Glyphs by type:
  NED: 3
  CMP: 4
  STO: 2
  API: 2
  OUT: 3
```

### Python API

```python
from archeon.orchestrator.GRF_graph import KnowledgeGraph

# Load graph
graph = KnowledgeGraph()
graph.load("archeon/ARCHEON.arcon")

# Find chains containing a glyph
chains = graph.find_chains_by_glyph("CMP:LoginForm")

for chain in chains:
    print(f"Version: {chain.ast.version}")
    print(f"Chain: {chain.ast.raw}")
    print(f"Section: {chain.section}")
    print()
```

Output:

```
Version: v1
Chain: @v1 NED:login => CMP:LoginForm => STO:Auth => API:POST/auth => OUT:dashboard
Section: User Authentication

Version: v2
Chain: @v2 NED:login => CMP:LoginForm => STO:Auth => FNC:generateToken => OUT:dashboard
Section: User Authentication
```

### Find Dependencies

```python
# Find upstream glyphs (what depends on this)
deps = graph.find_dependencies("API:POST/auth")

# Find downstream glyphs (what this depends on)
dependents = graph.find_dependents("STO:Auth")
```

### Check for Duplicates

```python
# Find all versions of a feature
versions = graph.find_chains_by_glyph("NED:login")
print(f"Found {len(versions)} versions of login")
```

## Graph Validation

### Automatic Validation

```bash
arc validate
```

Checks for:

- ✅ **Syntax errors** - Invalid glyph notation
- ✅ **HCI completeness** - Missing `NED` or `OUT`
- ✅ **Boundary violations** - Frontend calling backend directly
- ✅ **Duplicate versions** - Same version tag used twice
- ✅ **Orphaned glyphs** - Glyphs with no connections
- ✅ **Cyclical dependencies** - Cycles in `=>` edges (not allowed)

Example output:

```
Validating knowledge graph...

✓ All chains have valid syntax
✓ All chains start with NED
✓ All chains end with OUT or ERR
✓ No boundary violations detected

Warnings:
  ⚠ Chain @v1 NED:upload has no error paths
  
Summary: 5 chains, 0 errors, 1 warning
```

### Validation Rules

#### 1. HCI Completeness

Every chain must:

```
Start with NED  AND  (End with OUT OR End with ERR)
```

❌ **Invalid:**
```
NED:login => CMP:LoginForm  # No outcome
```

✅ **Valid:**
```
NED:login => CMP:LoginForm => OUT:result
```

#### 2. Boundary Enforcement

Frontend glyphs cannot call backend glyphs directly:

❌ **Invalid:**
```
CMP:LoginForm => MDL:user  # Component calling model directly
```

✅ **Valid:**
```
CMP:LoginForm => API:POST/auth => MDL:user  # Through API
```

#### 3. No Cycles in Structural Edges

`=>` edges cannot form cycles:

❌ **Invalid:**
```
CMP:A => CMP:B => CMP:A  # Cycle
```

✅ **Valid:**
```
CMP:A ~> CMP:B ~> CMP:A  # Reactive edge, cycles OK
```

## Exporting the Graph

### Visualization

```bash
arc export graph.png
```

Generates a visual diagram:

```
     NED:login
         ↓
    CMP:LoginForm
         ↓
      STO:Auth
         ↓
  API:POST/auth
         ↓
    OUT:dashboard
```

### JSON Export

```bash
arc export --format json graph.json
```

```json
{
  "chains": [
    {
      "version": "v1",
      "root": "NED:login",
      "nodes": [
        {"type": "NED", "name": "login"},
        {"type": "CMP", "name": "LoginForm"},
        {"type": "STO", "name": "Auth"},
        {"type": "API", "name": "POST/auth"},
        {"type": "OUT", "name": "dashboard"}
      ],
      "edges": [
        {"from": "NED:login", "to": "CMP:LoginForm", "type": "=>"},
        {"from": "CMP:LoginForm", "to": "STO:Auth", "type": "=>"},
        {"from": "STO:Auth", "to": "API:POST/auth", "type": "=>"},
        {"from": "API:POST/auth", "to": "OUT:dashboard", "type": "=>"}
      ]
    }
  ]
}
```

### DOT Format (Graphviz)

```bash
arc export --format dot graph.dot
```

```dot
digraph G {
  "NED:login" -> "CMP:LoginForm";
  "CMP:LoginForm" -> "STO:Auth";
  "STO:Auth" -> "API:POST/auth";
  "API:POST/auth" -> "OUT:dashboard";
}
```

Render with:

```bash
dot -Tpng graph.dot -o graph.png
```

## Best Practices

### Organize with Sections

✅ **Good:**

```
## User Authentication
@v1 NED:login => ...
@v1 NED:register => ...
@v1 NED:logout => ...

## Profile Management
@v1 NED:viewProfile => ...
@v1 NED:editProfile => ...
```

❌ **Bad:**

```
@v1 NED:login => ...
@v1 NED:editProfile => ...
@v1 NED:register => ...
@v1 NED:viewProfile => ...
```

### Use Semantic Versioning

```
@v1 - Initial implementation
@v2 - Added authentication
@v3 - Added token refresh
```

Not:

```
@v1 - Initial
@v17 - ???
@v42 - ???
```

### Document Intent

Add comments to clarify complex chains:

```
## User Authentication

# Basic email/password login with JWT
@v1 NED:login => CMP:LoginForm => API:POST/auth => OUT:dashboard

# OAuth2 flow with Google
@v2 NED:login => CMP:OAuthButton => API:GET/auth/google => OUT:dashboard

# Magic link (passwordless)
@v3 NED:login => CMP:EmailForm => API:POST/auth/magic => OUT:checkEmail
```

### Version Critical Paths First

Ensure core user journeys have stable versions:

```
## Critical Paths (v1 = production)

@v1 NED:login => ...
@v1 NED:checkout => ...
@v1 NED:payment => ...

## Experimental Features (higher versions)

@v2 NED:socialShare => ...
@v3 NED:aiRecommendations => ...
```

### Keep Deprecated Versions Temporarily

Don't immediately delete deprecated versions:

```
@v1 [deprecated] NED:login => CMP:OldLoginForm => OUT:result
@v2 NED:login => CMP:LoginForm => STO:Auth => OUT:dashboard
```

Helps with:
- **Rollback** - Quick revert if v2 has issues
- **Migration** - Reference old implementation
- **Debugging** - Compare v1 vs v2 behavior

Remove after confirming v2 is stable:

```bash
arc remove v1 NED:login
```

## Merge Conflicts

Since `.arcon` is a text file, it's **git-friendly**:

```bash
git merge feature-branch
```

If there's a conflict:

```
<<<<<<< HEAD
@v2 NED:login => CMP:LoginForm => STO:Auth => OUT:dashboard
=======
@v2 NED:login => CMP:LoginForm => API:POST/auth => OUT:dashboard
>>>>>>> feature-branch
```

Resolve by:

1. **Increment version** - Keep both as separate versions
2. **Choose one** - Pick the better implementation
3. **Combine** - Merge the chains manually

Example resolution (keep both):

```
@v2 NED:login => CMP:LoginForm => STO:Auth => OUT:dashboard
@v3 NED:login => CMP:LoginForm => API:POST/auth => OUT:dashboard
```

## Troubleshooting

### Graph Won't Load

**Problem:** `arc validate` fails with parse errors.

**Solution:** Check for syntax errors in `.arcon`:

```bash
arc validate --verbose
```

Look for:
- Missing `=>` operators
- Typos in glyph names
- Unclosed brackets

### Duplicate Glyphs

**Problem:** Same glyph defined in multiple chains with same version.

**Solution:** Increment version or deprecate old one:

```bash
arc deprecate v1 NED:login
arc parse "@v2 NED:login => ..."
```

### Can't Find Chain

**Problem:** `arc status` doesn't show a chain you added.

**Solution:**

1. Check if chain is in `.arcon` file
2. Ensure chain syntax is valid
3. Re-run `arc validate`

### Graph Too Large

**Problem:** `.arcon` file has 1000+ chains, hard to navigate.

**Solution:**

1. **Split by domain** - Create `auth.arcon`, `ecommerce.arcon`, etc.
2. **Archive old versions** - Move deprecated chains to `archived.arcon`
3. **Use sections** - Organize with `##` headers

## Advanced: Multiple Graphs

You can maintain multiple `.arcon` files:

```
my-app/
├── archeon/
│   ├── ARCHEON.arcon          # Main graph
│   ├── auth.arcon             # Auth subsystem
│   ├── ecommerce.arcon        # E-commerce subsystem
│   └── admin.arcon            # Admin subsystem
```

Load specific graph:

```bash
export ARCHEON_FILE=archeon/auth.arcon
arc validate
```

Or:

```bash
arc validate --graph archeon/auth.arcon
```

## Next Steps

- 📖 [Natural Language Intent](Natural-Language-Intent) - Generate chains from plain English
- 🔗 [Chain Syntax](Chain-Syntax) - Master chain composition
- 💻 [CLI Commands](CLI-Commands) - Full command reference
- 🏗️ [Architecture](Architecture) - System design and principles
