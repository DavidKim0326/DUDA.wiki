# Frequently Asked Questions

## General

### What if I don't have Python?

DUDA includes a complete Manual Mode in SKILL.md with grep-based analysis commands. Python scripts automate the process but aren't required.

### Does DUDA work with any framework?

Yes. DUDA analyzes import paths and file structure, not framework-specific APIs. It works with Next.js, React, Vue, Angular, Express, NestJS, and any TypeScript/JavaScript project.

### Can I use DUDA in a greenfield project?

Yes! Run `duda init` at project start to establish the isolation map early. This prevents contamination from the beginning.

### How is DUDA different from ESLint import rules?

ESLint checks individual import statements against static rules. DUDA maps the entire project topology, understands isolation layers, and blocks operations that would create cross-layer contamination — even when individual imports look fine in isolation.

## Modes

### When should I use SCAN vs SCOPE?

- **SCAN**: You know the exact file and want to check if it's safe to import
- **SCOPE**: You know the feature name but not which files are involved

### Does SCOPE replace SCAN?

No. SCOPE discovers files; SCAN analyzes them in detail. They're complementary. You can even pipe SCOPE results into SCAN:

```bash
duda scope "auth" --files-only | xargs -I {} duda scan {}
```

### When does TRANSPLANT auto-activate?

When DUDA detects migration keywords in your prompt:
- "use X in Y", "copy from", "bring over", "migrate", "port", "apply X to Y"

It always confirms before proceeding.

## Trust Score

### Can I lower the 95-point threshold?

Not recommended. The threshold exists to prevent isolation breaches. If you're consistently scoring below 95, it likely means there are genuine issues to resolve.

### What does "Boundary Trust must be 100" mean?

Boundary Trust has zero tolerance. If the isolation policy doesn't exist, or the destination is already contaminated, or the operation conflicts with the deny list — DUDA will not proceed regardless of other scores.

## Memory & Learning

### How does the learning system work?

Every DUDA operation is recorded. After 3+ identical patterns, DUDA skips full analysis and applies the cached strategy directly. After 5+ patterns, processing is near-instant.

### Can I reset the memory?

```bash
rm -rf .duda/memory/
```

This forces DUDA to start fresh on the next run.

### Is memory project-specific?

Yes. The `.duda/` directory is per-project.
