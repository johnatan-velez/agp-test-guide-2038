# agp-test-guide-2038

Multi-module Maven test repository for [GUIDE-2038](https://sonatype.atlassian.net/browse/GUIDE-2038) — _Maven property-aware dependency updates: fix systemic failures for BOM/property-managed versions_.

## Purpose

Exercises the 4 failure scenarios that GUIDE-2038 fixed. Run AGP against this repo to verify property-aware updates work correctly.

---

## Scenario Map

| Scenario | Module | What it tests |
|---|---|---|
| **A** | `core-module`, `web-module` | Property (`aws-sdk.version`, `jackson.version`) lives in **parent POM**; child modules reference it via `${property}`. AGP must route the update to the parent, not the child. Also tests cross-module dedup (two modules share `jackson.version`). |
| **B** | `ai-module` | Dependencies sourced from **non-standard repositories** (Spring Milestone for `spring-ai`, non-Central OTEL). AGP must handle cases where the recommended version isn't resolvable from Maven Central. |
| **C** | `web-module` | Spring Boot starters are **BOM-managed** via `spring-boot-dependencies` imported in the parent's `<dependencyManagement>`. No explicit version appears in the child. AGP must walk the BOM chain and update `spring-boot.version`, not fail on versionless starters. |
| **D** | `core-module` | Guava at `20.0` (2016). The **upgrade path spans many major versions**. AGP must handle this gracefully — update or skip, but never crash. |

---

## Module Structure

```
agp-test-guide-2038/          ← parent POM (all properties + BOM imports live here)
├── core-module/              ← Scenarios A + D
│   └── pom.xml               AWS SDK (BOM+property), Jackson (property), Guava (old version)
├── web-module/               ← Scenarios B (cross-module) + C
│   └── pom.xml               Spring Boot starters (BOM-managed), Jackson (property, cross-module)
└── ai-module/                ← Scenario B
    └── pom.xml               Spring AI (milestone repo), OpenTelemetry (property)
```

---

## How to Test

### Prerequisites

1. Build AGP locally:
   ```bash
   cd /path/to/seaworthy/agentic-patches-ts
   bun install && bun run build
   ```

2. Configure `~/.sonatype_guide.yaml` with your API token.

### Run AGP identify (inspect versionSourceMeta)

```bash
cd /path/to/agp-test-guide-2038
agp identify -f json | jq '.projects[].dependencies[] | {name, version, versionSourceMeta}'
```

**Expected**: Each dependency shows a `versionSourceMeta` with `type` set to one of:
- `"property"` — version comes from a `${property}` in a POM
- `"bom-managed"` — version is managed by an imported BOM
- `"literal"` — version is written directly in the POM

### Run full pipeline (dry-run)

```bash
agp run . --dry-run --verbose
```

**Expected**:
- **Scenario A**: `aws-sdk.version` and `jackson.version` updates are routed to `./pom.xml` (not child POMs). Jackson update is deduplicated (core-module + web-module share the property → one Maven call).
- **Scenario B**: `spring-ai.version` and `opentelemetry.version` are either updated (if the recommended version resolves) or skipped gracefully. No crash.
- **Scenario C**: Spring Boot starters are identified as BOM-managed. `spring-boot.version` in `./pom.xml` is updated, not the individual starters.
- **Scenario D**: Guava update either succeeds or is skipped. No crash.

### Verify no regressions

Confirm that after `agp run`, all updated versions compile:
```bash
mvn compile -q
```
