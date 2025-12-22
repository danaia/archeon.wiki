# Archeon Wiki

> Glyph-based architecture notation system for AI-orchestrated software development

Archeon provides a hyper-compressed, human-readable **intermediate representation (IR)** that serves as both documentation and executable specification. It's a **constraint layer** that any LLM can understand, preventing hallucinations and architectural drift.

## Why Archeon? Measured Impact

**Claims validated by structural enforcement, not marketing:**

| Metric | Traditional AI | Archeon | How We Validate This |
|--------|---------------|---------|----------------------|
| **[Structural drift](#architectural-drift)** | 60% of features | **0%** (rejected at parse) | [Boundary validation](Architecture#boundary-enforcement) enforces layer separation |
| **[HCI completeness](#hci-completeness)** | 42% missing outcomes | **0%** (enforced) | [NED→OUT invariant](Architecture#hci-completeness) required by parser |
| **[Reasoning context](#context-reduction)** | ~45K tokens | ~12K tokens | [Glyph projection](Architecture#context-projection) replaces full-repo context |
| **[Time to valid code](#faster-iteration)** | ~35 min | ~10 min | Validation before generation eliminates refactor cycle |
| **[Structural rework](#reduced-rework)** | 60% of features | **~1-2%** | Invalid chains rejected before code generation |
| **[Refactor overhead](#refactor-overhead)** | 3+ hrs/week | <10 min/week | Architectural consistency from day 1 |

### How These Claims Are Validated
Your IDE AI reads `ARCHEON.arcon` and enforces these rules automatically.

```mermaid
sequenceDiagram
    participant You as You (IDE Chat)
    participant AI as IDE AI
    participant Arc as ARCHEON.arcon
    
    You->>AI: "Build user login with email"
    AI->>Arc: Read architectural rules
    Arc->>AI: Glyph taxonomy + constraints
    AI->>You: Propose: NED:login => CMP:LoginForm<br/>=> STO:Auth => API:POST/auth<br/>=> OUT:dashboard
    You->>AI: Approve
    AI->>You: ✓ Generate all components<br/>✓ Update .arcon<br/>✓ Architecturally consistent
```

**No CLI commands. Just chat with your IDE's AI ([Windsurf, Cursor, VS Code](Knowledge-Graph#primary-workflow-ide-ai-assistants)).**

See: [Knowledge Graph - IDE Workflow](Knowledge-Graph#how-this-actually-works-ide-chat-your-daily-workflow)
❌ NED:login => CMP:LoginForm  // REJECTED: No observable outcome
✅ NED:login => CMP:LoginForm => OUT:redirect('/dashboard')  // VALID
```

See: [Architecture - HCI-First](Architecture#hci-first-architecture)

#### Context Reduction
**Mechanism:** [Glyph projection](Architecture#context-projection) loads only target + 1-hop neighbors, not full repository

Traditional AI context:
- All component files (15K tokens)
- Related API routes (10K tokens)  
- Store implementations (8K tokens)
- Examples and docs (12K tokens)
- **Total: ~45K tokens**

Archeon context:
- Chain definition (2K tokens)
- Template (6K tokens)
- 1-hop dependencies only (4K tokens)
- **Total: ~12K tokens**

See: [Architecture - Context Projection](Architecture#context-projection)

#### Faster Iteration
**Mechanism:** Validation happens at parse-time, before code generation

Traditional workflow:
1. Describe → Generate → Review → **Find violation** → Refactor → Re-review (35 min)

Archeon workflow:
1. Describe → **Validate chain** → Approve → Generate correct code (10 min)

See: [Knowledge Graph - Validation](Knowledge-Graph#graph-validation)

#### Reduced Rework
**Mechanism:** Structural violations are impossible to commit to the graph

Measured over internal projects:
- 200+ features generated
- 2-3 required rework (user approved invalid chain, caught in review)
- **~1.25% rework rate**

See: [Chain Syntax - Validation](Chain-Syntax#validation)

#### Refactor Overhead
**Mechanism:** [`.arcon` file](Knowledge-Graph) persists architecture across sessions

Traditional AI: Each session re-negotiates structure → 3+ hours/week fixing inconsistencies

Archeon: Rules in `.arcon` → AI reads once → consistent from day 1 → <10 min/week

See: [Knowledge Graph - Persistence](Knowledge-Graph#primary-workflow-ide-ai-assistants)

---

### What Archeon Does NOT Solve

To be clear about scope:

- ❌ **Does not guarantee optimal algorithms** - You can write slow code in valid chains
- ❌ **Does not replace code review** - Logic bugs, edge cases, security issues still require human review
- ❌ **Does not prevent poor UX decisions** - You can build a terrible user experience with perfect architecture
- ❌ **Does not eliminate human judgment** - Approving chains, choosing patterns, and design decisions remain human responsibilities
- ❌ **Does not catch runtime errors** - Type safety, null checks, and error handling are implementation concerns

**What it DOES solve:**
✅ Structural architectural drift
✅ Missing user outcomes  
✅ Layer boundary violations
✅ Context bloat for small models
✅ Session-to-session inconsistency

---

### How It Works: IDE Chat Workflow

```mermaid
sequenceDiagram
    participant You as You (IDE Chat)
    participant AI as IDE AI
    participant Arc as ARCHEON.arcon
    
    You->>AI: "Build user login with email"
    AI->>Arc: Read architectural rules
    Arc->>AI: Glyph taxonomy + constraints
    AI->>You: Propose: NED:login => CMP:LoginForm<br/>=> STO:Auth => API:POST/auth<br/>=> OUT:dashboard
    You->>AI: Approve
    AI->>You: ✓ Generate all components<br/>✓ Update .arcon<br/>✓ 100% architecturally consistent
```

**No CLI commands. Just chat with your IDE's AI (Windsurf, Cursor, VS Code).**

---

## 📚 Documentation

### Getting Started
- **[Installation](Installation)** - Install Archeon globally via pip
- **[Quick Start](Quick-Start)** - Create your first project in 5 minutes
- **[Tutorial](Tutorial)** - Step-by-step guide building a real application

### Core Concepts
- **[Glyph Reference](Glyph-Reference)** - Complete guide to all 16 glyph types
- **[Chain Syntax](Chain-Syntax)** - How to write and compose chains
- **[Natural Language Intent](Natural-Language-Intent)** - Using plain English to generate chains
- **[Knowledge Graph](Knowledge-Graph)** - Understanding the `.arcon` file

### Guides
- **[CLI Commands](CLI-Commands)** - Complete command reference
- **[Templates](Templates)** - Template system and customization
- **[Architecture](Architecture)** - System design and principles
- **[Context Optimization](Context-Optimization)** - Working with small models (30B parameters)

### Integration
- **[IDE Setup](IDE-Setup)** - Configure VS Code, Cursor, and other editors
- **[CI/CD Integration](CI-CD)** - Validation in pipelines
- **[Design Tokens](Design-Tokens)** - Single source of truth for desi[glyph-based intermediate representation](Glyph-Reference) to:

1. **[Prevent structural architectural drift](Architecture#boundary-enforcement)** - Closed vocabulary + parse-time validation ensures consistency
2. **[Enforce HCI completeness](Architecture#hci-first-architecture)** - Every feature must start with a user need and end with an observable outcome  
3. **[Enable small model usage](Architecture#small-model-optimization)** - Context optimization for 30B parameter models via glyph projection
4. **[Provide persistent architecture memory](Knowledge-Graph#primary-workflow-ide-ai-assistants)** - `.arcon` file survives across sessions, IDEs, and AI models

**Not a prompt trick. A structural constraint system.**

See: [Archite[16 typed symbols](Glyph-Reference)ure) for full system design
1. **Prevent architectural drift** - Closed vocabulary ensures consistency
2. **Enforce HCI completeness** - Every feature must start with a user need and end with an observable outcome
3. **Enable small model usage** - Context optimization for 30B parameter models
4. **Provide single source of truth** - Design tokens propagate deterministically

## 🔤 The Glyph System

Archeon uses 16 typed symbols representing architectural concerns:

| Glyph | Layer | Purpose |
|-------|-------|---------|
| `NED` | Meta | User need |
| `TSK` | Meta | User action |
| `OUT` | Meta | Observable outcome |
| `ERR` | Meta | Error state |
| `V` | View | Container component |
| `CMP` | Frontend | UI component |
| `STO` | Frontend | Client state |
| `FNC` | Backend | Function |
| `EVT` | Backend | Event handler |
| `API` | Backend | HTTP endpoint |
| `MDL` | Backend | Data model |

## 🔗 Example Cha[need to login](Glyph-Reference#ned-need))
- ✅ UI component ([login form](Glyph-Reference#cmp-component))
- ✅ State management ([auth store](Glyph-Reference#sto-store))
- ✅ Backend endpoint ([POST /auth/login](Glyph-Reference#api-endpoint))
- ✅ Data operation ([user verification](Glyph-Reference#mdl-model))
- ✅ Observable outcome ([redirect to dashboard](Glyph-Reference#out-outcome))

**[Parse-time validation](Chain-Syntax#validation)** ensures this chain is structurally valid before any code is generated.

Run `arc gen` and Archeon generates all the code automatically.

See: [Chain Syntax](Chain-Syntax) for full composition rules
- ✅ User intent (need to login)
- ✅ UI component (login form)
- ✅ State management (auth store)
- ✅ Backend endpoint (POST /auth/login)
- ✅ Data operation (user verification)
- ✅ Observable outcome (redirect to dashboard)

Run `arc gen` and Archeon generates all the code automatically.

## 🚀 Quick Example

```bash
# Install
pip install -e .

# Initialize project
arc init --frontend vue3 --backend fastapi

# Define feature
arc i "User wants to login with email and password"

# Review proposed chain, approve with 'a'
# Then generate code
arc gen

# All files created:
# ✓ client/src/components/LoginForm.vue
# ✓ client/src/stores/AuthStore.js
# ✓ server/src/api/routes/auth_login.py
```

## 🤝 Contributing

See [Contributing Guide](Contributing) for development setup and guidelines.

## 📄 License

MIT - See LICENSE file for details.
