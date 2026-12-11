# Dependency Discovery and Fallbacks

cdxgen builds a BOM from the strongest dependency evidence available for each
ecosystem. There is no single resolver shared by every language: some
ecosystems can recover a dependency graph from a lockfile, some need their
build tool to resolve it, and some source formats provide only package
coordinates or direct dependencies.

For the end-to-end generation stages, see [BOM Generation Pipeline](BOM_PIPELINE.md).
For supported manifests, lockfiles, and ecosystem-specific behavior, see
[Supported Project Types](PROJECT_TYPES.md).

## How dependency evidence becomes a BOM

An explicit project type narrows which ecosystem runs. Otherwise, cdxgen
recognizes supported manifests and lockfiles and dispatches to the matching
generator. Each generator combines the inputs its ecosystem understands;
depending on the format and options, those inputs can include committed
lockfiles, manifests, installed-package metadata, build-tool output, and source
evidence.

```mermaid
flowchart TD
    A[Scan input] --> B[Select project type]
    B --> C[Collect ecosystem evidence]
    C --> D[Parse available manifests and lockfiles]
    D --> E{Would this ecosystem use a resolver?}
    E -->|Yes| F{Is project tooling available and allowed?}
    F -->|Yes| G[Ask the package or build tool]
    G --> H{Did resolution succeed?}
    H -->|Yes| I[Combine available evidence]
    H -->|No| J[Keep available evidence and fallback]
    F -->|No| J
    E -->|No| I
    J --> I
    I --> K[Build components, scopes, and dependency edges]
    K --> L[Merge and deduplicate BOM fragments]
    L --> M{Was --required-only requested?}
    M -->|No| N[Keep all discovered scopes]
    M -->|Yes| O[Filter optional and excluded; rebuild graph]
    N --> P[Post-process and emit BOM]
    O --> P
```

The diagram describes the common shape, not a promise that every ecosystem
uses every source or fallback. A lockfile can pin versions without recording
dependency edges; for example, Gradle lockfiles provide component versions but
not the dependency graph. Check the ecosystem notes in
[Supported Project Types](PROJECT_TYPES.md) before assuming a particular
source is sufficient.

## Dependency scope is classification, not default exclusion

CycloneDX `scope` values describe the relationship of a component to the
project:

| Scope | Meaning in a cdxgen scan |
| --- | --- |
| `required` | Treated as required by the ecosystem-specific resolver. |
| `optional` | Identified as optional by the source or resolver. |
| `excluded` | Identified as outside the delivered application by the resolver, often because it belongs to a build, development, or test configuration. |

Without `--required-only`, cdxgen keeps discovered components across these
scopes. This follows the broad-inventory position: preserve dependencies and
classify them rather than silently dropping non-runtime inventory. Scope
assignment is ecosystem-specific, however; not every package format can
distinguish development, test, and runtime dependencies, and those categories
do not all map to `optional`. For example, Gradle test configurations are
`optional`, while configurations cdxgen does not classify as runtime or test
are `excluded`. See [Advanced Usage: Filtering components](ADVANCED.md#filtering-components)
and the ecosystem-specific notes in [Supported Project Types](PROJECT_TYPES.md).

`--required-only` is an explicit output filter. It removes components scoped
`optional` or `excluded` and rebuilds dependency edges so the remaining graph
refers only to retained components. When evidence generation is enabled, an
optional component observed in source usage can be promoted to `required`
before the filter runs. Evidence of use in test sources does not by itself
turn an `excluded` build or test dependency into a delivered runtime
dependency. These rules are implemented by `filterBom()` and
`applyEvidenceBasedFilter()` in `lib/stages/postgen/postgen.js`.

## What fallback means

Fallback is ecosystem-specific. cdxgen does not fabricate a complete
transitive graph when the preferred resolver is unavailable or fails. It uses
what it can still establish from the project, and the result may have fewer
components, fewer dependency edges, or less precise versions.

For example, when Maven cannot produce a dependency tree, cdxgen falls back to
parsing `pom.xml`; that fallback can include direct dependencies only. A
committed Gradle lockfile can still supply resolved component versions when
Gradle dependency resolution is skipped, but it does not supply edges. Other
ecosystems have their own parsers, tool requirements, and fallback paths;
their details are documented in [Supported Project Types](PROJECT_TYPES.md)
and [Troubleshooting](TROUBLESHOOTING.md).

`--no-install-deps` disables automatic dependency installation. It does not
disable parsing manifests or lockfiles already present in the project. Whether
other package-manager or build-tool commands run depends on the ecosystem and
scan options. A lockfile-based scan is generally the more reproducible choice;
when a deeper resolver is needed, provide the compatible toolchain and
configuration for the project. `--deep` can request additional
ecosystem-specific resolution or analysis, but it cannot guarantee a complete
graph if required evidence is missing.

When a result looks shallow, check the selected project type and files first,
then determine whether the ecosystem needs a tool to resolve the graph. Use
`CDXGEN_DEBUG_MODE=debug` to inspect scan decisions and see
[Troubleshooting](TROUBLESHOOTING.md#symptom-the-required-sdk-or-package-manager-is-missing)
for recovery guidance.

## Source map for contributors

| Concern | Implementation |
| --- | --- |
| Project-type detection and dispatch | `createXBom()` in `lib/cli/index.js` |
| Ecosystem dependency collection and fallbacks | The corresponding generator under `lib/cli/`, such as `createNodejsBom()` in `lib/cli/jsBom.js` or `createJavaBom()` in `lib/cli/jvmBom.js` |
| Component and dependency graph assembly | `buildBomNSData()` in `lib/cli/bomAssembly.js` |
| Once-per-BOM filtering and final shaping | `filterBom()` in `lib/stages/postgen/postgen.js` and the surrounding post-processing stage |

Keep detailed adapter behavior beside its ecosystem entry in
`PROJECT_TYPES.md`. Keep cross-ecosystem rules and pipeline changes here and
in [BOM Generation Pipeline](BOM_PIPELINE.md), rather than generating a
second description from source annotations.

The source already uses JSDoc comments, and `pnpm run gen-types` uses
TypeScript to produce declaration files from those annotations. TypeDoc and a
JSDoc-to-Markdown exporter are not configured in this repository. JSDoc is
useful for function contracts, but hand-maintained Markdown is a better fit
for explaining conditional, ecosystem-specific runtime behavior and its
trade-offs.
