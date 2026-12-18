# bobmem

**bobmem — the memory management — allocators and garbage collectors category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/mimalloc | microsoft/mimalloc | a959ed113802407dfc01bc6a53a5a60fc6ec6f54 |
| libs/jemalloc | jemalloc/jemalloc | 51963efdc7232252ffb98a7f3c8ee22d44da76df |
| libs/tcmalloc | google/tcmalloc | ce325e7d168611262e38b499c3a4c4f6e1a83635 |
| libs/bdwgc | ivmai/bdwgc | 380dc2a333abe10ba2b2d8f5e89d6b541f6a93fa |

bdwgc (the Boehm-Demers-Weiser GC, ivmai/bdwgc) is staged here as an upstream reference like the rest — Robert also runs his own bdwgc project chat; this pin is the family reference, not that project.
