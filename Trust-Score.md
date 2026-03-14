# Trust Score System

DUDA uses a 4-axis trust measurement. **95 points required to execute any code change.**

## Why 95, Not 100?

100 would block operations where minor ambiguities exist but core isolation is sound. 95 allows those edge cases while still blocking genuinely risky operations. The remaining 5 points account for inherent uncertainty in static analysis.

## 4 Axes

### Map Trust (x0.20)

How reliable is the DUDA_MAP?

| Item | Points |
|------|--------|
| Boundary file checksum match | 40 |
| File count unchanged | 20 |
| User approval completed | 30 |
| Zero ambiguous tags | 10 |

### Analysis Trust (x0.35)

How thoroughly was the code analyzed?

| Item | Points |
|------|--------|
| Import tagging completion rate | 40 (rate x 40) |
| No dynamic logic | 20 (0 if dynamic + manual review) |
| DB isolation conditions verified | 25 |
| UPPER-ONLY handling plan confirmed | 15 |

### Boundary Trust (x0.30) — NO COMPROMISE

Is the isolation boundary intact? **Must be 100 points.**

| Item | Points |
|------|--------|
| Isolation policy physically exists | 40 |
| Destination contamination-free | 40 |
| No transplant-deny list conflicts | 20 |

### Intent Trust (x0.15) — Must be 100

Is the operation clearly defined?

| Item | Points |
|------|--------|
| Source specified | 30 |
| Destination specified | 30 |
| Scope confirmed | 20 |
| User explicitly confirmed | 20 |

## Verdicts

| Score | Verdict | Action |
|-------|---------|--------|
| 95-100 | ✅ Permitted | Execute strategy |
| 85-94 | 🟡 Conditional | List shortfalls, fix, re-check |
| 70-84 | 🟠 Hold | User judgment required |
| <70 | 🔴 Denied | Show resolution path |

## Resolution Path

When denied, DUDA shows exactly what's missing and how to fix it:

```
Overall trust: 71pts (threshold: 95pts)
Shortfall items:
  Analysis trust 58pts ← 3 dynamic imports unverified
  Boundary trust 60pts ← destination contamination detected
Resolution order:
  1. Run AUDIT → boundary trust expected +40pts
  2. Manually verify 3 dynamic imports → analysis trust expected +20pts
  Expected after: 91pts → re-measure to proceed
```
