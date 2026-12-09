# AGENTS.md Templates

A curated collection of scalable `AGENTS.md` templates for AI coding agents and LLM-assisted development workflows.

## Why Scale `AGENTS.md` by Project Size?

Keeping `AGENTS.md` concise and tailored to your project's complexity prevents context window bloat while maintaining strict adherence to architectural boundaries and verification gates.

* **Token Efficiency:** Every line in a root `AGENTS.md` is loaded into the agent's context on every session. Keep it lean.
* **Progressive Disclosure:** For larger codebases, keep the root file focused on global invariants and delegate package-specific rules or specialized workflows to nested `AGENTS.md` files, `docs/`, or on-demand `SKILL.md` files.

---

## Repository Structure

```text
agent-templates/
├── README.md
├── small/
│   └── AGENTS.md          # Single-file setup for scripts, CLIs, and prototypes
├── medium/
│   └── AGENTS.md          # Layered architecture & approval boundaries for apps
└── large/
    ├── AGENTS.md          # Root "constitution" & navigation for monorepos
    └── subpackage/
        └── AGENTS.md      # Local conventions for individual packages/services
```

---

## Choosing the Right Template

| Dimension | Small (`small/`) | Medium (`medium/`) | Large (`large/`) |
| :--- | :--- | :--- | :--- |
| **Target Projects** | Personal tools, CLIs, single-package libraries, prototypes | Full-stack web apps, multi-module services, small team repos | Monorepos, multi-service systems, strict compliance/CI environments |
| **Placement** | Root `AGENTS.md` only | Root `AGENTS.md` + optional directory-level overrides | Lightweight root `AGENTS.md` + nested `AGENTS.md` & `skills/` |
| **Primary Focus** | Build/test commands & basic separation of concerns | Layer boundaries, error handling, & confirmation gates | Global invariants, blast-radius checks, escalation, & routing |
| **Target Length** | ~25–40 lines | ~40–80 lines | ~30–50 lines (root) + modular sub-files |

---

## Quick Setup

### 1. Copy the template into your project

Clone this repository or fetch the template directly into the root of your target project:

```bash
# Small project
cp /path/to/agent-templates/small/AGENTS.md ./AGENTS.md

# Medium project
cp /path/to/agent-templates/medium/AGENTS.md ./AGENTS.md

# Large project (monorepo)
cp /path/to/agent-templates/large/AGENTS.md ./AGENTS.md
```

### 2. Customize placeholders

Open `./AGENTS.md` and replace the bracketed placeholders (`[...]`) with your project's actual stack, directory layout, and verification commands (build, test, lint, type-check).

### 3. (Optional) Symlink for tool-specific filenames

If your coding agent expects a tool-specific filename (e.g., `CLAUDE.md`), symlink it to `AGENTS.md` so you maintain a single source of truth:

```bash
ln -s AGENTS.md CLAUDE.md
```

---

## Best Practices for Maintenance

1. **Enforce Commands, Not Prose:** Give the agent exact CLI commands to verify its own work rather than vague instructions to "make sure tests pass."
2. **Keep Domain Terms Accurate:** Write instructions in English for maximum token efficiency and instruction-following reliability, but keep domain-specific terminology intact if your codebase or business logic relies on specific terms.
3. **Prune Regularly:** Whenever you add a new rule to `AGENTS.md`, check if an older rule has become obsolete or can be enforced automatically via a linter or CI check instead.