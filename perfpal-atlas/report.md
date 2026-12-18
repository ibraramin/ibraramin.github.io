# Perfpal Report
> schema_version 1\.9 · perfpal 0\.6\.0 · scanned /var/tmp/opencode/strata\-src
> started 2026\-12\-18T20:58:14Z · duration 809 ms · 83 files

## 1. Executive summary
1598 findings: 84 hot, 191 warn, 1323 info. Parse health: 83 ok, 0 partial, 0 failed.

### Where do I look first?

Ranked: production code first, then severity, then confidence, then static cost.

1. **Heap allocation inside loop \(Rust\)** ([`PERF\-RS\-ALLOC\-001:Language/vlang/src/backend/mod\.rs:262:9`](findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-backend-mod-rs-262-9)) — `Language/vlang/src/backend/mod\.rs:262` · function `supports\_frames\_beyond\_the\_direct\_offset\_range` · hot · HIGH · production
   - Cost: `1208 static cost units (v2) · 134× median · top 1%`
   - Why: loop performs 1 per\-iteration allocation\(s\) \(format\) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
2. **Heap allocation inside loop \(Rust\)** ([`PERF\-RS\-ALLOC\-001:Language/vasm/src/asm\.rs:635:9`](findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vasm-src-asm-rs-635-9)) — `Language/vasm/src/asm\.rs:635` · function `layout\_pass` · hot · HIGH · production
   - Cost: `141 static cost units (v2) · 16× median · top 1%`
   - Why: loop performs 1 per\-iteration allocation\(s\) \(format\) at loop depth 2 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
3. **Heap allocation inside loop \(Rust\)** ([`PERF\-RS\-ALLOC\-001:Language/vlang/src/backend/emit\.rs:375:13`](findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-backend-emit-rs-375-13)) — `Language/vlang/src/backend/emit\.rs:375` · function `emit\_op` · hot · HIGH · production
   - Cost: `131 static cost units (v2) · 15× median · top 1%`
   - Why: loop performs 1 per\-iteration allocation\(s\) \(format\) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
4. **Heap allocation inside loop \(Rust\)** ([`PERF\-RS\-ALLOC\-001:Language/vasm/src/asm\.rs:406:13`](findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vasm-src-asm-rs-406-13)) — `Language/vasm/src/asm\.rs:406` · function `parse\_directive` · hot · HIGH · production
   - Cost: `129 static cost units (v2) · 14× median · top 1%`
   - Why: loop performs 2 per\-iteration allocation\(s\) \(format\) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
5. **Heap allocation inside loop \(Rust\)** ([`PERF\-RS\-ALLOC\-001:Language/vasm/src/asm\.rs:1610:13`](findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vasm-src-asm-rs-1610-13)) — `Language/vasm/src/asm\.rs:1610` · function `encode\_directive` · hot · HIGH · production
   - Cost: `128 static cost units (v2) · 14× median · top 2%`
   - Why: loop performs 3 per\-iteration allocation\(s\) \(format\) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization

showing top 5 of 1596 actions

[Complete ranked list](findings-detail.html#ranked-actions) — all 1596 ranked actions (1598 findings, production-first).

35 non-production files demoted · 2 component-level findings not ranked.

### What breaks if I touch it?

- `Language/vlang/src/diag\.rs` — 16 dependents · 19% of scanned files · top 1% · 16× median
- `Language/vlang/src/ast\.rs` — 12 dependents · 14% of scanned files · top 2% · 12× median
- `Language/vlang/src/sema/mod\.rs` — 6 dependents · 7% of scanned files · top 4% · 6.0× median
- `Language/vlang/src/sema/types\.rs` — 6 dependents · 7% of scanned files · top 5% · 6.0× median
- `Language/vasm/src/image\.rs` — 3 dependents · 4% of scanned files · top 6% · 3.0× median

showing top 5 of 47 files with resolved dependents · 35 non-production files demoted

Blast-radius bars: [atlas-q2.html](atlas-q2.html). resolved 223 of 287 include edges.

### Where might time plausibly go?

Bars scale within each block: blue = ranked functions, grey = demoted functions.

- `Language/vlang/src/backend/mod\.rs:257` `supports\_frames\_beyond\_the\_direct\_offset\_range` — 1208 static cost units (v2) · 134× median · top 1% · known trip ×599 — verify it actually runs
- `Language/vlang/src/parser\.rs:1946` `diagnostic\_cap\_is\_enforced` — 506 static cost units (v2) · 56× median · top 1% · known trip ×250 — verify it actually runs
- `Showcase/web/app\.js:676` `\<anonymous\>` — 154 static cost units (v2) · 17× median · top 1% · unknown-trip ×5 — estimate incomplete
- `Language/vasm/src/asm\.rs:1351` `assemble\_named` — 153 static cost units (v2) · 17× median · top 1% · unknown-trip ×6 — estimate incomplete
- `Language/vlang/src/backend/regalloc\.rs:260` `allocate` — 146 static cost units (v2) · 16× median · top 1% · unknown-trip ×9 — estimate incomplete

showing top 5 of 1761 functions

[Complete cost-ranked list (1761 functions)](profile-queue.md).

7 startup functions demoted · 1493 no-loop functions demoted · 35 non-production files demoted.

## 2. Scan provenance & parse health
- Tool: perfpal 0\.6\.0
- Scan root: `/var/tmp/opencode/strata\-src`
- Files scanned: 83

### Parse health summary

| status | files |
|---|---:|
| ok | 83 |
| partial | 0 |
| failed | 0 |

No failed or partially parsed files.

Findings overlapping parse-error regions are flagged (`error_node_overlap`) and confidence-capped — never silently dropped.

### Coverage disclosure

| coverage | files |
|---|---:|
| files without functions | 4 |
| partially parsed source files | 0 |

## 3. Codebase statistics
- Languages: js, python, rust
- Total LOC: 27198 code / 6278 comment / 2725 blank

Top files by code LOC:

| path | loc.code | loc.comment | loc.blank | functions |
|---|---:|---:|---:|---:|
| Language/vlang/src/sema/check\.rs | 2347 | 206 | 191 | 139 |
| Language/vlang/src/parser\.rs | 1619 | 190 | 147 | 117 |
| Language/vasm/src/asm\.rs | 1523 | 127 | 73 | 50 |
| Language/vlang/src/backend/ir\.rs | 1513 | 418 | 107 | 69 |
| Gpu/src/lib\.rs | 1161 | 148 | 138 | 96 |
| Language/vlang/tests/backend\_core\.rs | 989 | 193 | 75 | 36 |
| Language/vlang/src/lexer\.rs | 761 | 38 | 40 | 37 |
| Tools/vrun/tests/smoke\.rs | 739 | 292 | 77 | 28 |
| Showcase/web/app\.js | 706 | 221 | 62 | 44 |
| Showcase/test/screenshot\.py | 660 | 106 | 67 | 10 |

Distribution — cyclomatic\_complexity:

| bucket | count |
|---|---:|
| 01\-04 | 1426 |
| 05\-09 | 193 |
| 10\-14 | 64 |
| 15\-24 | 49 |
| 25\-49 | 23 |
| 50\+ | 6 |

Distribution — max\_loop\_depth:

| bucket | count |
|---|---:|
| 0 | 1493 |
| 1 | 239 |
| 2 | 24 |
| 3 | 5 |
| 4 | 0 |
| 5 | 0 |
| 6\+ | 0 |

## 4. Findings
30 rules: 1598 of 1598 total findings (84 hot, 191 warn, 1323 info).

| rule_id | findings | hot | warn | info | top exemplar |
|---|---:|---:|---:|---:|---|
| `PERF\-RS\-ALLOC\-001` | 53 | 53 | 0 | 0 | Heap allocation inside loop \(Rust\) (`PERF\-RS\-ALLOC\-001:Language/vasm/src/asm\.rs:145:5`) — `Language/vasm/src/asm\.rs:145:5` |
| `PERF\-RS\-LOOP\-002` | 40 | 30 | 10 | 0 | Expensive setup or I/O call inside loop \(Rust\) (`PERF\-RS\-LOOP\-002:Language/vlang/src/backend/emit\.rs:381:25`) — `Language/vlang/src/backend/emit\.rs:381:25` |
| `PERF\-RS\-ARCH\-002` | 1 | 1 | 0 | 0 | Hot component \(Rust\) (`PERF\-RS\-ARCH\-002:Language/vlang/src/token\.rs:180:5`) — `Language/vlang/src/token\.rs:180:5` |
| `PERF\-RS\-CALL\-002` | 65 | 0 | 65 | 0 | High cyclomatic complexity \(Rust\) (`PERF\-RS\-CALL\-002:Cpu/src/machine\.rs:489:5`) — `Cpu/src/machine\.rs:489:5` |
| `PERF\-RS\-STR\-002` | 34 | 0 | 34 | 0 | Length query recomputed in loop \(Rust\) (`PERF\-RS\-STR\-002:Language/vasm/src/asm\.rs:1429:12`) — `Language/vasm/src/asm\.rs:1429:12` |
| `PERF\-PY\-ALLOC\-003` | 18 | 0 | 18 | 0 | Superlinear list accumulation in loop (`PERF\-PY\-ALLOC\-003:OS/font/gen\_font\.py:58:9`) — `OS/font/gen\_font\.py:58:9` |
| `PERF\-RS\-MEM\-002` | 17 | 0 | 17 | 0 | Block copy/clone in loop \(Rust\) (`PERF\-RS\-MEM\-002:Gpu/src/lib\.rs:700:17`) — `Gpu/src/lib\.rs:700:17` |
| `PERF\-JS\-ASYNC\-002` | 12 | 0 | 12 | 0 | Synchronous blocking call inside \`async\` function (`PERF\-JS\-ASYNC\-002:Showcase/test/capture\.mjs:369:28`) — `Showcase/test/capture\.mjs:369:28` |
| `PERF\-RS\-STR\-003` | 12 | 0 | 12 | 0 | Unbounded unsafe memory operation \(Rust\) (`PERF\-RS\-STR\-003:Language/vlang/src/backend/ir\.rs:1088:37`) — `Language/vlang/src/backend/ir\.rs:1088:37` |
| `PERF\-RS\-LOOP\-001` | 7 | 0 | 7 | 0 | Deeply nested loops \(Rust\) (`PERF\-RS\-LOOP\-001:Language/vasm/tests/roundtrip\.rs:91:13`) — `Language/vasm/tests/roundtrip\.rs:91:13` |
| `PERF\-JS\-ASYNC\-001` | 5 | 0 | 5 | 0 | \`await\` inside a loop (`PERF\-JS\-ASYNC\-001:Showcase/web/app\.js:646:5`) — `Showcase/web/app\.js:646:5` |
| `PERF\-JS\-LOOP\-007` | 4 | 0 | 4 | 0 | Linear membership scan inside loop (`PERF\-JS\-LOOP\-007:Showcase/test/capture\.mjs:467:11`) — `Showcase/test/capture\.mjs:467:11` |
| `PERF\-RS\-TYPE\-001` | 3 | 0 | 3 | 0 | Large struct passed by value \(Rust\) (`PERF\-RS\-TYPE\-001:Gpu/src/lib\.rs:1234:5`) — `Gpu/src/lib\.rs:1234:5` |
| `PERF\-JS\-LOOP\-002` | 2 | 0 | 2 | 0 | Synchronous blocking I/O inside loop (`PERF\-JS\-LOOP\-002:Showcase/test/capture\.mjs:157:35`) — `Showcase/test/capture\.mjs:157:35` |
| `PERF\-RS\-ARCH\-001` | 2 | 0 | 2 | 0 | Module hub \(Rust\) (`PERF\-RS\-ARCH\-001:Language/vlang/src/diag\.rs:1:1`) — `Language/vlang/src/diag\.rs:1:1` |
| `PERF\-RS\-ARCH\-003` | 1210 | 0 | 0 | 1210 | Cross\-module call coupling \(Rust\) (`PERF\-RS\-ARCH\-003:Cpu/src/bus\.rs:171:9`) — `Cpu/src/bus\.rs:171:9` |
| `PERF\-RS\-CALL\-001` | 76 | 0 | 0 | 76 | Direct recursion \(Rust\) (`PERF\-RS\-CALL\-001:Cpu/src/bus\.rs:259:21`) — `Cpu/src/bus\.rs:259:21` |
| `PERF\-RS\-TYPE\-002` | 7 | 0 | 0 | 7 | Struct field ordering \(padding candidate, Rust\) (`PERF\-RS\-TYPE\-002:Cpu/src/bus\.rs:243:1`) — `Cpu/src/bus\.rs:243:1` |
| `PERF\-RS\-LOOP\-004` | 5 | 0 | 0 | 5 | Variable\-divisor division in innermost loop \(Rust\) (`PERF\-RS\-LOOP\-004:Gpu/src/vm\.rs:107:28`) — `Gpu/src/vm\.rs:107:28` |
| `PERF\-PY\-CALL\-002` | 4 | 0 | 0 | 4 | High cyclomatic complexity (`PERF\-PY\-CALL\-002:Showcase/test/pacing\-probe\.py:1:1`) — `Showcase/test/pacing\-probe\.py:1:1` |
| `PERF\-PY\-MEM\-002` | 4 | 0 | 0 | 4 | Container copy inside loop (`PERF\-PY\-MEM\-002:Showcase/test/variants\-round1\-shots\.py:100:17`) — `Showcase/test/variants\-round1\-shots\.py:100:17` |
| `PERF\-RS\-LOOP\-006` | 4 | 0 | 0 | 4 | Indirect call in innermost loop \(Rust\) (`PERF\-RS\-LOOP\-006:Tools/vrun/src/runner\.rs:105:17`) — `Tools/vrun/src/runner\.rs:105:17` |
| `PERF\-JS\-LOOP\-001` | 3 | 0 | 0 | 3 | Nested loop depth ≥ 2 (`PERF\-JS\-LOOP\-001:Showcase/test/capture\.mjs:108:5`) — `Showcase/test/capture\.mjs:108:5` |
| `PERF\-JS\-ALLOC\-001` | 2 | 0 | 0 | 2 | Loop\-invariant object/array literal inside loop (`PERF\-JS\-ALLOC\-001:Showcase/test/capture\.mjs:439:45`) — `Showcase/test/capture\.mjs:439:45` |
| `PERF\-PY\-LOOP\-009` | 2 | 0 | 0 | 2 | \`try\`/\`except\` inside a loop (`PERF\-PY\-LOOP\-009:Showcase/test/variants\-round1\-shots\.py:104:17`) — `Showcase/test/variants\-round1\-shots\.py:104:17` |
| `PERF\-RS\-LOOP\-007` | 2 | 0 | 0 | 2 | Linear membership scan nested in loop \(Rust\) (`PERF\-RS\-LOOP\-007:Language/vlang/src/backend/regalloc\.rs:246:16`) — `Language/vlang/src/backend/regalloc\.rs:246:16` |
| `PERF\-PY\-ARCH\-002` | 1 | 0 | 0 | 1 | Hot component (`PERF\-PY\-ARCH\-002:Showcase/test/screenshot\.py:158:1`) — `Showcase/test/screenshot\.py:158:1` |
| `PERF\-PY\-CALL\-001` | 1 | 0 | 0 | 1 | Direct recursion (`PERF\-PY\-CALL\-001:Showcase/test/screenshot\.py:99:14`) — `Showcase/test/screenshot\.py:99:14` |
| `PERF\-PY\-LOOP\-001` | 1 | 0 | 0 | 1 | Deep loop nesting (`PERF\-PY\-LOOP\-001:Showcase/test/variants2\-shots\.py:147:25`) — `Showcase/test/variants2\-shots\.py:147:25` |
| `PERF\-RS\-LOOP\-008` | 1 | 0 | 0 | 1 | Member\-chain dereference in innermost loop \(Rust\) (`PERF\-RS\-LOOP\-008:Language/vlang/src/lexer\.rs:439:30`) — `Language/vlang/src/lexer\.rs:439:30` |

All 1598 of 1598 findings: [findings-detail.html](findings-detail.html) — complete ranked action list and per-finding detail (30 rules).

## 5. Visual evidence (static charts)
Static charts of the same `metrics.json` source — open any figure at full size; each stays a pure function of the scan.

[Dependency graph — internal mod/use, import, import/require dependencies between scanned files.](charts/include-graph.svg)
[File hot-path map — top files by degree with reachable reserve, heat by candidate function cost (v2 where available; v1 fallback); highest-cost shown file outlined (ties → path-asc first).](charts/layer-file.svg)
[Entry-stratified cost map — files stratified by resolved entry reachability, heat by candidate function cost; LOW-confidence call edges excluded.](charts/layer-entry.svg)
[Component coupling — cross-file call edges between components.](charts/component-coupling.svg)
[Hot components — ranking by candidate finding density.](charts/hot-components.svg)
[Workspace map — components as nodes over inter-component call/include edges, heat by candidate finding density.](charts/layer-workspace.svg)
[Component bands — files grouped under capped components, cross-component file edges aggregated as counted bands.](charts/layer-bands.svg)
[Findings map — severity-weighted finding density (hot 3 / warn 2 / info 1 per candidate), dots = severity fill + confidence ring; profile to confirm.](charts/layer-findings.svg)

Component ranking (hottest first — showing top 10 of 20 components):

| component | path prefix | rank | finding density (per KLOC) |
|---|---|---:|---:|
| Cpu/tests | Cpu/tests | 1 | 383.77 |
| Vm/src | Vm/src | 2 | 106.38 |
| Tools/vrun/src | Tools/vrun/src | 3 | 75.22 |
| Language/vlang/src/sema | Language/vlang/src/sema | 4 | 64.62 |
| Language/vlang/src/backend | Language/vlang/src/backend | 5 | 57.59 |
| Showcase/vshow/src | Showcase/vshow/src | 6 | 49.32 |
| Tools/vrun/tests | Tools/vrun/tests | 7 | 40.72 |
| Language/vlang/tests | Language/vlang/tests | 8 | 40.49 |
| Language/vlang/src/spark | Language/vlang/src/spark | 9 | 36.38 |
| Language/vasm/src | Language/vasm/src | 10 | 35.34 |

Component detail pages (one per component above):

[Component Cpu/tests — per-file hot-path map.](charts/component-01-cpu-tests.svg)
[Component Vm/src — per-file hot-path map.](charts/component-02-vm-src.svg)
[Component Tools/vrun/src — per-file hot-path map.](charts/component-03-tools-vrun-src.svg)
[Component Language/vlang/src/sema — per-file hot-path map.](charts/component-04-language-vlang-src-sema.svg)
[Component Language/vlang/src/backend — per-file hot-path map.](charts/component-05-language-vlang-src-backend.svg)
[Component Showcase/vshow/src — per-file hot-path map.](charts/component-06-showcase-vshow-src.svg)
[Component Tools/vrun/tests — per-file hot-path map.](charts/component-07-tools-vrun-tests.svg)
[Component Language/vlang/tests — per-file hot-path map.](charts/component-08-language-vlang-tests.svg)
[Component Language/vlang/src/spark — per-file hot-path map.](charts/component-09-language-vlang-src-spark.svg)
[Component Language/vasm/src — per-file hot-path map.](charts/component-10-language-vasm-src.svg)

[Component detail — per-file hot-path map.](charts/component-11-os-font.svg)
[Component detail — per-file hot-path map.](charts/component-12-language-vasm-tests.svg)
[Component detail — per-file hot-path map.](charts/component-13-language-vlang-src.svg)
[Component detail — per-file hot-path map.](charts/component-14-showcase-test.svg)
[Component detail — per-file hot-path map.](charts/component-15-cpu-src.svg)
[Component detail — per-file hot-path map.](charts/component-16-gpu-src.svg)
[Component detail — per-file hot-path map.](charts/component-17-drivers-src.svg)
[Component detail — per-file hot-path map.](charts/component-18-cpu-tests-common.svg)
[Component detail — per-file hot-path map.](charts/component-19-language-vasm-tests-common.svg)
[Component detail — per-file hot-path map.](charts/component-20-showcase-web.svg)

The dependency graph reflects resolved internal include/module edges between scanned files — Rust `mod`/`use` module paths, Python `import` bindings, and JavaScript/TypeScript `import`/`require` bindings; unresolved internal edges are retained as data, and external (system headers/crates) dependencies are excluded from coupling edges.
Coupling heat weighs each edge at 1 + mean endpoint cost ÷ scan max, with function cost = cyclomatic + cognitive + 2·loop_depth + 3·alloc_sites + call fanout/fanin/depth (+2 recursive, +1 per error_path/alloc_family) — charts remain pure functions of metrics.json.
Machine-readable graph: [graph.dot](charts/graph.dot) — deterministic DOT export of the include/call/component graphs (same source data as the SVGs above).
Standing caveat: cross-file call edges are LOW confidence until a semantic resolver tier exists (ADR-0001).

## Appendix A. Heuristic reference
| rule_id | title | description |
|---|---|---|
| `PERF\-JS\-ALLOC\-001` | Loop\-invariant object/array literal inside loop | Detects an object/array literal constructed inside a loop at depth ≥ 1 behind a mandatory loop\-invariance/escape gate: silent when a referenced name is the nearest loop's induction variable or is mutated inside that loop, and silent when no enclosing loop contains the span\. Mechanism: V8 young\-generation allocation churn that escape analysis rarely elides; fix: hoist the invariant construction\. Accepted FP class: a literal created once for another reason but mutated per iteration\. |
| `PERF\-JS\-ASYNC\-001` | \`await\` inside a loop | Detects an \`await\` at loop depth ≥ 1 inside an \`async\` function — awaiting each item sequentially serialises one microtask round\-trip per iteration; fix: collect the promises and await \`Promise\.all\(items\.map\(\.\.\.\)\)\`\. Accepted FP class: deliberately sequential work \(rate limiting, ordering\)\. Flagship, Warn\. |
| `PERF\-JS\-ASYNC\-002` | Synchronous blocking call inside \`async\` function | Detects a known synchronous Node API \(\`readFileSync\`, \`execSync\`, sync \`crypto\`, …\) called anywhere in an \`async\` function — the blocking call stalls the single event\-loop thread for every concurrent task; fix: use the async equivalent \(\`fs/promises\`, async \`exec\`/\`spawn\`\)\. Async\-function gate mandatory; accepted FP class: a CLI single\-shot path\. Flagship, Warn\. |
| `PERF\-JS\-LOOP\-001` | Nested loop depth ≥ 2 | Detects a loop nested at depth ≥ 2 \(the JS floor is 2, not the C catalog's 3\), at most one finding per function anchored at the earliest such loop\. Mechanism: every extra level multiplies the iteration count, so the body runs superlinearly; fix: flatten the nesting, hoist invariant work, or add an early exit\. Accepted FP class: matrix work where n² is inherent\. Info\. |
| `PERF\-JS\-LOOP\-002` | Synchronous blocking I/O inside loop | Detects a known synchronous Node API \(\`readFileSync\`, \`execSync\`, \`spawnSync\`, sync \`crypto\`, …\) inside a loop — one blocking syscall/serialization per iteration on the single event\-loop thread; fix: batch, use the async API, or make one call outside the loop\. Accepted FP class: a startup\-only loop\. Warn\. |
| `PERF\-JS\-LOOP\-007` | Linear membership scan inside loop | Detects \`indexOf\`/\`includes\`/\`find\`/\`findIndex\`/\`some\`/\`every\`/\`filter\` called inside a loop with a non\-empty receiver root, excluding canonical loops with a known trip count \< 16 — a linear scan per iteration makes the loop O\(n²\); fix: build a \`Set\`/\`Map\` once and do a keyed lookup\. Flagship, Warn\. |
| `PERF\-PY\-ALLOC\-003` | Superlinear list accumulation in loop | Detects non\-in\-place \`acc = acc \+ \[\.\.\.\]\` concatenation of a list\-bound name reassigned inside the loop, and append/extend onto a list\-bound receiver NOT rebuilt inside any enclosing loop \(the accumulator carried across iterations\) — CPython rebuilds and copies the list each pass \(O\(n²\)\)\. Silent when the receiver is reset inside the loop \(the benign CTL\-APPEND\-LOCAL control\)\. Flagship\. |
| `PERF\-PY\-ARCH\-002` | Hot component | Ranks directories by aggregated cyclomatic complexity and reports only the hottest component above a conservative floor\. Info — thresholds are not measured on Python in W0 \(measured in W4\)\. |
| `PERF\-PY\-CALL\-001` | Direct recursion | Detects a function body containing a direct call to its own name; framed as CPython call cost and \`RecursionError\` depth, not C stack cost\. |
| `PERF\-PY\-CALL\-002` | High cyclomatic complexity | Detects branch\-count complexity above threshold \(default ≥ 15\), reported per function\. |
| `PERF\-PY\-LOOP\-001` | Deep loop nesting | Detects loop nesting depth exactly 3 \(one finding per maximal nest entry\) — an O\(n^k\) candidate zone under interpreted iteration\. |
| `PERF\-PY\-LOOP\-009` | \`try\`/\`except\` inside a loop | Detects a \`try\_statement\` whose event metadata reports \`in\_loop\_depth ≥ 1\` \(additive TryEvent stream\) — CPython sets up per\-iteration exception handling\. Honest that the zero\-cost\-\`try\` claim is version\-dependent \(CPython ≥ 3\.11\)\. Info\. |
| `PERF\-PY\-MEM\-002` | Container copy inside loop | Detects \`copy\`/\`deepcopy\` \(module function or \`\.copy\(\)\` method\) inside a loop — a whole new container is materialised per iteration \(\`deepcopy\` also walks the graph with a memo dict\)\. |
| `PERF\-RS\-ALLOC\-001` | Heap allocation inside loop \(Rust\) | Detects Rust allocation sites — qualified constructors \(\`Box::new\`/\`Rc::new\`/\`Arc::new\`/\`Vec::new\`/\`String::new\`/collection \`new\`/\`with\_capacity\`\), methods \(\`to\_vec\`/\`to\_owned\`/\`to\_string\`/\`collect\`/\`with\_capacity\`\), and the \`vec\!\`/\`format\!\` macros — at \`in\_loop\_depth ≥ 1\` AND \`is\_innermost\`; surviving sites are aggregated into ONE finding per innermost enclosing loop \(\`alloc\_count\` plus sorted\-unique short callee tokens capped at 8 with a \`\+N more\` suffix\)\. Literal\-receiver \`"…"\.to\_string\(\)\`/\`"…"\.to\_owned\(\)\` \(including raw/byte\-string prefixes\) are suppressed\. |
| `PERF\-RS\-ARCH\-001` | Module\-graph fan\-out / cycles \(Rust\) | Detects module fan\-out/fan\-in, deep module chains, and cyclic module edges from resolved Rust module edges; unresolved internal \`mod\`/\`use\` edges are retained as graph data but intentionally emit no finding \(their resolver cannot see crate\-root or inline\-module items\)\. |
| `PERF\-RS\-ARCH\-002` | Hot\-component aggregation \(Rust\) | Ranks Rust component directories by aggregated metrics \(complexity sum, alloc\-site density, max loop depth\) — the hottest component only\. |
| `PERF\-RS\-ARCH\-003` | Cross\-module call coupling \(Rust\) | Detects cross\-file/module call edges via name matching — LOW confidence, upgraded to MEDIUM when a semantic resolver fact resolves the definition\. |
| `PERF\-RS\-CALL\-001` | Direct recursion \(Rust\) | Detects a function body containing a direct call to its own name \(presence\-only; recursion depth is post\-MVP\)\. |
| `PERF\-RS\-CALL\-002` | High cyclomatic complexity \(Rust\) | Detects branch\-count complexity above threshold \(default ≥ 15\), reported per function\. |
| `PERF\-RS\-LOOP\-001` | Deeply nested loops \(Rust\) | Detects loop nesting depth ≥ 3 — O\(n^k\) candidate zones and primary input to hotspot maps\. |
| `PERF\-RS\-LOOP\-002` | Expensive setup or I/O call inside loop \(Rust\) | Detects Rust I/O/setup work nested in loops — \`println\!\`/\`print\!\`\-family macros, reader/writer/socket methods \(\`read\_to\_string\`/\`write\_all\`/\`flush\`/\`recv\`/\`send\`\), and \`File\`/\`fs\`/\`Command\`/\`TcpStream\`/\`env\` setup calls; lowered to warn when conditionally guarded\. The message splits hoistable setup from intrinsic streaming transfer \(recv/send/read\_line — batching is the candidate\); evidence carries io\_kind\. |
| `PERF\-RS\-LOOP\-004` | Variable\-divisor division in innermost loop \(Rust\) | Detects / or % with a non\-literal divisor inside the innermost loop body \(literal divisors skipped by design\)\. |
| `PERF\-RS\-LOOP\-006` | Indirect call in innermost loop \(Rust\) | Detects indirect \(function\-pointer/trait\-object\) calls inside innermost loop bodies \(LOW confidence; field\-method/closure dispatch is classified direct and not seen\)\. |
| `PERF\-RS\-LOOP\-007` | Linear membership scan nested in loop \(Rust\) | Detects a comparison against a subscript indexed by an enclosing loop's induction variable — hand\-rolled O\(n²\) membership scan\. |
| `PERF\-RS\-LOOP\-008` | Member\-chain dereference in innermost loop \(Rust\) | Detects field/index access chains of depth ≥ 3 inside innermost loop bodies — pointer/lifetime\-chasing cache\-miss candidates\. |
| `PERF\-RS\-MEM\-002` | Block copy/clone in loop \(Rust\) | REFRAMED for Rust \(no explicit size argument\): detects block\-copy methods \(\`copy\_from\_slice\`/\`copy\_nonoverlapping\`/\`extend\_from\_slice\`\) inside loops — warn in the innermost loop, info otherwise\. \(\`clone\`/\`to\_vec\` were removed by the M1 Precision Gate: borrow\-checker clones and \`Copy\` bit\-copies are not block copies\.\) |
| `PERF\-RS\-STR\-002` | Length query recomputed in loop \(Rust\) | Detects \`len\`/\`is\_empty\`/\`capacity\` recomputed inside a loop where the receiver is not reassigned in the innermost enclosing loop\. |
| `PERF\-RS\-STR\-003` | Unbounded unsafe memory operation \(Rust\) | REFRAMED for Rust \(memory\-safe by default\): detects the unsafe unbounded\-op family \(\`copy\_nonoverlapping\`/\`copy\`/\`from\_raw\_parts\`/\`from\_utf8\_unchecked\`/\`set\_len\`\) anywhere — unchecked\-length surfaces\. |
| `PERF\-RS\-TYPE\-001` | Large struct passed by value \(Rust\) | Detects a bare\-named struct parameter whose LP64 estimate reaches the approximate\-size floor \(LOW confidence — no real type layout\); one finding per function aggregating qualifying parameters\. |
| `PERF\-RS\-TYPE\-002` | Struct field ordering \(padding candidate, Rust\) | Detects struct definitions whose declared\-order aligned layout wastes padding versus the packed member sum beyond the threshold — but default \`repr\(Rust\)\` may reorder fields automatically, so this is a lower\-confidence candidate \(check \`\#\[repr\(C\)\]\`/FFI\)\. |

## Appendix B. How to read this report
**Severity** bands (`hot`, `warn`, `info`) rank expected runtime or architecture impact: review `hot` findings first, schedule `warn`, and treat `info` as context signal feeding aggregation.
**Confidence** tiers (`HIGH`, `MEDIUM`, `LOW`) express the false-positive risk of the detection shape — pure-syntax detections are HIGH, shape heuristics with documented FP classes are MEDIUM, and approximations (size models, cross-file name matching) are LOW. Downgrade flags (`macro_suspect`, `error_node_overlap`) mark findings whose evidence quality is reduced; their confidence is capped at MEDIUM.
Every finding is an **optimization candidate, never a certainty**: a candidate for human review, not a defect claim. Perfpal v1 runs on a purely syntactic tier (`resolver_tier: syntactic`) — no macro expansion, no type resolution.
For programmatic consumption, read `metrics.json` — the source of truth — and validate it against the bundled schema `metrics.schema.v1.9.json` shipped alongside it. Where this report and `metrics.json` ever disagree, `metrics.json` wins.
