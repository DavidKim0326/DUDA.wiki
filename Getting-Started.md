# Getting Started

## Installation

### Plugin Marketplace (Recommended)

```bash
# 1. Add the marketplace
/plugin marketplace add DavidKim0326/DUDA

# 2. Install the plugin
/plugin install duda
```

Hooks are registered automatically via `hooks/hooks.json`.

### Manual Installation

```bash
git clone https://github.com/DavidKim0326/DUDA.git
cp -r DUDA ~/.claude/skills/duda
```

## First Use

```
You: duda init
DUDA: Running topological exploration...
      DUDA_MAP generated
      Files tagged: 234 complete / 5 ambiguous
      Does this structure look correct? (Y / enter corrections)
```

## CLAUDE.md Integration

Add this to your project's `CLAUDE.md` for auto-configuration:

```markdown
## DUDA Context

Isolation type: Type A + Type B

Hierarchy:
  - Platform: Core feature definitions
  - Organization: Org-level customization
  - Tenant: Per-tenant operations

Isolation boundary:
  - Method: RLS + import rules
  - Tenant identifier: org_id
  - Upper-only paths: src/platform/
  - Lower-only paths: src/tenant/
  - Shared paths: packages/

Transplant deny list:
  - Admin config management: Platform-only feature
```

## Requirements

- **Claude Code** v2.1.0+
- **Python 3.8+** (optional - manual mode works without)
- No pip packages required (stdlib only)

## Next Steps

- [[Modes]] - Learn all 7 DUDA modes
- [[Isolation Types]] - Understand your architecture type
- [[Trust Score]] - How the 95-point gate works
