# Changelog

## v2.1.1 (2026-03-14)

### Improved
- **SKILL.md tuned to skill-creator standards** (718 → 359 lines)
  - Description 35줄 → 10줄 압축 + pushy 트리거
  - 4축 Trust Score → `references/trust-scoring.md` 분리
  - Memory System → `references/memory.md` 분리
  - Why 설명 전면 추가 (95점 근거, 가중치 이유 등)
  - Progressive Disclosure: 4개 reference 파일 3-tier 로딩

### Fixed
- README 버전 배지 2.1.0 → 2.1.1
- Project Structure에 누락된 reference 파일 3개 추가

## v2.1.0 (2026-03-14)

### New: SCOPE Mode
- Feature-centric isolation analysis
- `duda scope "feature description"` discovers all related files
- Keyword extraction + synonym expansion
- Import chain expansion (configurable depth)
- Relevance scoring with configurable threshold
- Layer grouping via DUDA_MAP
- Cross-layer dependency detection
- Risk assessment (LOW/MEDIUM/HIGH/CRITICAL)
- Result caching for instant re-analysis
- JSON and files-only output modes

### Improved
- Help section rewritten with comprehensive guide
- Problem/solution comparison tables
- Situation-based command reference

## v2.0.0 (2026-03-14)

### New: ACT Mode
- Automated fix generation after AUDIT/TRANSPLANT
- Diff preview before applying
- Evaluator-Optimizer loop (max 3 iterations)
- Progressive automation: SHOW → SUGGEST → APPLY → AUTO

### New: GUARD Mode
- CI/pre-commit isolation gate
- Exit code 0 (pass) / 1 (breach)
- GitHub Actions template

## v1.0.1 (2026-03-14)

- Python 3.8/3.9 compatibility fix
- Plugin Marketplace restructuring

## v1.0.0 (2026-03-14)

- Initial release with 4 modes: INIT, SCAN, TRANSPLANT, AUDIT
- 4 isolation types (A/B/C/D)
- 4-axis trust score with 95-point gate
- Recursive learning memory
- 16 eval test cases
