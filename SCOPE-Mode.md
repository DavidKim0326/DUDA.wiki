# SCOPE Mode — Feature-Centric Analysis

> *Added in v2.1.0*

## The Problem

Developers think in **features**, not file paths. When you want to check the "permission system" for isolation issues, you don't know all 15 files across 4 directories that are involved.

```
Without SCOPE:
  "Which files handle permissions? src/auth? src/middleware/rbac?
   The admin components? Let me run duda scan on each one..."

With SCOPE:
  duda scope "permissions"
  → 15 files found, grouped by layer, 3 cross-layer violations detected
```

## Usage

```bash
duda scope "account permission management"
duda scope "billing and payment"
duda scope "tenant onboarding flow"
```

## Options

| Flag | Default | Description |
|------|---------|-------------|
| `--depth <n>` | 1 | Import chain expansion depth |
| `--min-score <f>` | 0.3 | Minimum relevance score (0.0~1.0) |
| `--max-files <n>` | 20 | Maximum files to display |
| `--no-map` | false | Skip DUDA_MAP (faster, no layers) |
| `--files-only` | false | Output paths only (for piping) |
| `--json` | false | JSON output |
| `--no-cache` | false | Force fresh analysis |

## How It Works

```
"account permission management"
  │
  ▼ Keyword Extraction
  {permission, role, rbac, auth, grant, access, account, user}
  │
  ▼ File Search (grep filenames + contents)
  18 candidate files
  │
  ▼ Import Chain Expansion (depth=1)
  22 files (4 added via imports)
  │
  ▼ Relevance Scoring (threshold=0.3)
  15 files above threshold
  │
  ▼ Layer Tagging (DUDA_MAP)
  PLATFORM: 3 | SHARED: 5 | TENANT: 4 | UNMAPPED: 3
  │
  ▼ Cross-Layer Analysis
  3 violations: TENANT → PLATFORM imports
  │
  ▼ Risk Assessment
  HIGH — 3 cross-layer violations detected
```

## Example Output

```
🔍 DUDA SCOPE — "account permission management"

Keywords: permission, role, rbac, auth, grant, access, account, user
Discovered: 15 files across 4 directories

[PLATFORM] 3 files
  src/platform/roles/superAdmin.ts        (0.95)
  src/platform/roles/definitions.ts       (0.88)
  src/platform/stores/roleStore.ts        (0.72)

[SHARED] 5 files
  src/shared/types/permission.ts          (0.98)
  src/shared/utils/rbac.ts                (0.91)
  src/shared/middleware/auth.ts           (0.85)

[TENANT] 4 files
  src/tenant/admin/roleManager.tsx        (0.89)
  src/tenant/hooks/useRole.ts             (0.82)

⚠️ Cross-Layer: 3 violations (TENANT → PLATFORM)

Risk Level: HIGH
Recommended: duda audit → duda fix
```

## Piping to Other Commands

```bash
# Scan each discovered file in detail
duda scope "auth" --files-only | xargs -I {} duda scan {}
```

## Comparison with Other Modes

| | SCAN | AUDIT | SCOPE |
|--|------|-------|-------|
| Input | File path | Symptom | Feature name |
| Path knowledge needed | Yes | Partial | No |
| File discovery | None | Traces from symptom | Auto by keyword |
| Output | Single file | Root cause + fix | Feature-wide map |
| Best for | "Is this safe?" | "Why is data leaking?" | "Show the big picture" |
