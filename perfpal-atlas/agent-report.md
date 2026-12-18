# Perfpal Agent Report

> contract 1 · schema 1.9 · perfpal 0.6.0 · scan root: `/var/tmp/opencode/strata-src`
> 83 files · 1761 functions · 1598 findings · languages: js, python, rust

## How to use this report

- Every row is an **optimization candidate**, not a defect verdict; confirm it with a profiler.
- Cost is **static cost units**, a heuristic; it is never a duration.
- Rank key: production code first, then severity (hot > warn > info), then confidence (HIGH > MEDIUM > LOW), then containing-function static cost descending, then finding_id ascending.
- Machine contract: `agent-actions.json` holds all 1596 actions and the top 100 of 1761 profile rows.

## Data quality

- parse: 83 ok / 0 partial / 0 failed
- unresolved includes: 64 of 287 · structural call edges: 1269 (0 HIGH / 0 MEDIUM / 1269 LOW)
- demotions: 35 non-production files · 7 startup functions · 1493 no-loop functions (counted, never dropped)
- cost scale: 1761 v2 / 0 v1 functions
- resolver tier(s): syntactic
- functions with unknown trip counts: 255 — their cost estimate is incomplete
- component-level findings excluded from actions: 2 (see `report.md` §5, visual evidence)
- caps: top 25 actions and 25 profile rows here; all actions + top 100 profile rows in `agent-actions.json`

## Start here — ranked actions

showing top 25 of 1596 actions

### 1. PERF-RS-ALLOC-001 · `Language/vlang/src/backend/mod.rs:262` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `supports_frames_beyond_the_direct_offset_range` (`Language/vlang/src/backend/mod.rs:257`) · 1208 static cost units (v2) · 134× median · top 1%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-backend-mod-rs-262-9` · `PERF-RS-ALLOC-001:Language/vlang/src/backend/mod.rs:262:9`

### 2. PERF-RS-ALLOC-001 · `Language/vasm/src/asm.rs:635` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `layout_pass` (`Language/vasm/src/asm.rs:627`) · 141 static cost units (v2) · 16× median · top 1%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 2 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=2`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vasm-src-asm-rs-635-9` · `PERF-RS-ALLOC-001:Language/vasm/src/asm.rs:635:9`

### 3. PERF-RS-ALLOC-001 · `Language/vlang/src/backend/emit.rs:375` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `emit_op` (`Language/vlang/src/backend/emit.rs:233`) · 131 static cost units (v2) · 15× median · top 1%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-backend-emit-rs-375-13` · `PERF-RS-ALLOC-001:Language/vlang/src/backend/emit.rs:375:13`

### 4. PERF-RS-ALLOC-001 · `Language/vasm/src/asm.rs:406` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `parse_directive` (`Language/vasm/src/asm.rs:364`) · 129 static cost units (v2) · 14× median · top 1%
- why: loop performs 2 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=2 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vasm-src-asm-rs-406-13` · `PERF-RS-ALLOC-001:Language/vasm/src/asm.rs:406:13`

### 5. PERF-RS-ALLOC-001 · `Language/vasm/src/asm.rs:1610` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `encode_directive` (`Language/vasm/src/asm.rs:1524`) · 128 static cost units (v2) · 14× median · top 2%
- why: loop performs 3 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=3 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vasm-src-asm-rs-1610-13` · `PERF-RS-ALLOC-001:Language/vasm/src/asm.rs:1610:13`

### 6. PERF-RS-ALLOC-001 · `Showcase/vshow/src/compile.rs:203` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `compile_and_run_with_budget` (`Showcase/vshow/src/compile.rs:123`) · 128 static cost units (v2) · 14× median · top 2%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Showcase-vshow-src-compile-rs-203-5` · `PERF-RS-ALLOC-001:Showcase/vshow/src/compile.rs:203:5`

### 7. PERF-RS-ALLOC-001 · `Language/vlang/src/sema/resolve.rs:111` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `collect_symbols` (`Language/vlang/src/sema/resolve.rs:81`) · 99 static cost units (v2) · 11× median · top 2%
- why: loop performs 2 per-iteration allocation(s) (format) at loop depth 3 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=2 · callee=format · callees=format · loop_depth=3`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-sema-resolve-rs-111-25` · `PERF-RS-ALLOC-001:Language/vlang/src/sema/resolve.rs:111:25`

### 8. PERF-RS-ALLOC-001 · `Language/vlang/src/sema/resolve.rs:130` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `collect_symbols` (`Language/vlang/src/sema/resolve.rs:81`) · 99 static cost units (v2) · 11× median · top 2%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 3 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=3`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-sema-resolve-rs-130-25` · `PERF-RS-ALLOC-001:Language/vlang/src/sema/resolve.rs:130:25`

### 9. PERF-RS-ALLOC-001 · `Language/vlang/src/sema/check.rs:1596` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `struct_lit_expr` (`Language/vlang/src/sema/check.rs:1581`) · 67 static cost units (v2) · 7.4× median · top 4%
- why: loop performs 2 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=2 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-sema-check-rs-1596-9` · `PERF-RS-ALLOC-001:Language/vlang/src/sema/check.rs:1596:9`

### 10. PERF-RS-ALLOC-001 · `Language/vlang/src/sema/check.rs:1622` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `struct_lit_expr` (`Language/vlang/src/sema/check.rs:1581`) · 67 static cost units (v2) · 7.4× median · top 4%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-sema-check-rs-1622-9` · `PERF-RS-ALLOC-001:Language/vlang/src/sema/check.rs:1622:9`

### 11. PERF-RS-ALLOC-001 · `Language/vlang/src/dump.rs:101` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `item` (`Language/vlang/src/dump.rs:83`) · 62 static cost units (v2) · 6.9× median · top 4%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-dump-rs-101-17` · `PERF-RS-ALLOC-001:Language/vlang/src/dump.rs:101:17`

### 12. PERF-RS-ALLOC-001 · `Language/vasm/src/asm.rs:145` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `expand_source` (`Language/vasm/src/asm.rs:136`) · 60 static cost units (v2) · 6.7× median · top 5%
- why: loop performs 3 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=3 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vasm-src-asm-rs-145-5` · `PERF-RS-ALLOC-001:Language/vasm/src/asm.rs:145:5`

### 13. PERF-RS-ALLOC-001 · `Language/vlang/src/sema/resolve.rs:153` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `check_fn_attrs` (`Language/vlang/src/sema/resolve.rs:148`) · 59 static cost units (v2) · 6.6× median · top 5%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-sema-resolve-rs-153-9` · `PERF-RS-ALLOC-001:Language/vlang/src/sema/resolve.rs:153:9`

### 14. PERF-RS-ALLOC-001 · `Language/vlang/src/dump.rs:56` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `dump` (`Language/vlang/src/dump.rs:15`) · 57 static cost units (v2) · 6.3× median · top 5%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-dump-rs-56-5` · `PERF-RS-ALLOC-001:Language/vlang/src/dump.rs:56:5`

### 15. PERF-RS-ALLOC-001 · `Language/vlang/src/lib.rs:180` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `load_file` (`Language/vlang/src/lib.rs:164`) · 46 static cost units (v2) · 5.1× median · top 8%
- why: loop performs 4 per-iteration allocation(s) (collect, format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=4 · callee=collect · callees=collect, format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-lib-rs-180-9` · `PERF-RS-ALLOC-001:Language/vlang/src/lib.rs:180:9`

### 16. PERF-RS-ALLOC-001 · `Language/vlang/src/backend/ir.rs:1449` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `fill_struct` (`Language/vlang/src/backend/ir.rs:1442`) · 44 static cost units (v2) · 4.9× median · top 8%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-backend-ir-rs-1449-9` · `PERF-RS-ALLOC-001:Language/vlang/src/backend/ir.rs:1449:9`

### 17. PERF-RS-ALLOC-001 · `Language/vlang/src/sema/resolve.rs:247` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `resolve_struct_fields` (`Language/vlang/src/sema/resolve.rs:245`) · 41 static cost units (v2) · 4.6× median · top 9%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-sema-resolve-rs-247-9` · `PERF-RS-ALLOC-001:Language/vlang/src/sema/resolve.rs:247:9`

### 18. PERF-RS-ALLOC-001 · `Language/vlang/src/spark/check.rs:173` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `check_signature` (`Language/vlang/src/spark/check.rs:154`) · 39 static cost units (v2) · 4.3× median · top 10%
- why: loop performs 2 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=2 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-spark-check-rs-173-9` · `PERF-RS-ALLOC-001:Language/vlang/src/spark/check.rs:173:9`

### 19. PERF-RS-ALLOC-001 · `Language/vlang/src/sema/check.rs:217` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `check_fn_body` (`Language/vlang/src/sema/check.rs:202`) · 38 static cost units (v2) · 4.2× median · top 10%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-sema-check-rs-217-9` · `PERF-RS-ALLOC-001:Language/vlang/src/sema/check.rs:217:9`

### 20. PERF-RS-ALLOC-001 · `Language/vlang/src/backend/ir.rs:718` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `collect_statics` (`Language/vlang/src/backend/ir.rs:712`) · 31 static cost units (v2) · 3.4× median · top 14%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-backend-ir-rs-718-9` · `PERF-RS-ALLOC-001:Language/vlang/src/backend/ir.rs:718:9`

### 21. PERF-RS-ALLOC-001 · `Language/vasm/src/disasm.rs:235` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `disassemble_image` (`Language/vasm/src/disasm.rs:232`) · 29 static cost units (v2) · 3.2× median · top 16%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vasm-src-disasm-rs-235-5` · `PERF-RS-ALLOC-001:Language/vasm/src/disasm.rs:235:5`

### 22. PERF-RS-ALLOC-001 · `Language/vasm/src/disasm.rs:254` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `disassemble_image` (`Language/vasm/src/disasm.rs:232`) · 29 static cost units (v2) · 3.2× median · top 16%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vasm-src-disasm-rs-254-5` · `PERF-RS-ALLOC-001:Language/vasm/src/disasm.rs:254:5`

### 23. PERF-RS-ALLOC-001 · `Language/vlang/src/backend/emit.rs:633` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `emit_bytes` (`Language/vlang/src/backend/emit.rs:629`) · 25 static cost units (v2) · 2.8× median · top 19%
- why: loop performs 2 per-iteration allocation(s) (collect, to_string) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=2 · callee=collect · callees=collect, to_string · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-backend-emit-rs-633-5` · `PERF-RS-ALLOC-001:Language/vlang/src/backend/emit.rs:633:5`

### 24. PERF-RS-ALLOC-001 · `Language/vlang/src/parser.rs:1503` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `lvalue_shapes` (`Language/vlang/src/parser.rs:1501`) · 25 static cost units (v2) · 2.8× median · top 20%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Language-vlang-src-parser-rs-1503-9` · `PERF-RS-ALLOC-001:Language/vlang/src/parser.rs:1503:9`

### 25. PERF-RS-ALLOC-001 · `Showcase/vshow/src/lib.rs:205` · hot/HIGH · production
- what: Heap allocation inside loop (Rust)
- function: `format_trace` (`Showcase/vshow/src/lib.rs:203`) · 18 static cost units (v2) · 2.0× median · top 30%
- why: loop performs 1 per-iteration allocation(s) (format) at loop depth 1 — allocator churn dominates runtime; hoisting the allocation or reusing a buffer is a candidate optimization
- evidence: `alloc_count=1 · callee=format · callees=format · loop_depth=1`
- fix: Hoist construction out of the loop, reuse one buffer, or reserve capacity once before the loop.
- anchor: `findings-detail.html#finding-PERF-RS-ALLOC-001-Showcase-vshow-src-lib-rs-205-9` · `PERF-RS-ALLOC-001:Showcase/vshow/src/lib.rs:205:9`

showing the top 25 of 1596 actions; the complete list is `agent-actions.json`.

## Action index by rule

| rule | title | actions | hot | warn | info | top rank |
|---|---|---:|---:|---:|---:|---:|
| PERF-JS-ALLOC-001 | Loop-invariant object/array literal inside loop | 2 | 0 | 0 | 2 | 850 |
| PERF-JS-ASYNC-001 | ˋawaitˋ inside a loop | 5 | 0 | 5 | 0 | 133 |
| PERF-JS-ASYNC-002 | Synchronous blocking call inside ˋasyncˋ function | 12 | 0 | 12 | 0 | 795 |
| PERF-JS-LOOP-001 | Nested loop depth ≥ 2 | 3 | 0 | 0 | 3 | 233 |
| PERF-JS-LOOP-002 | Synchronous blocking I/O inside loop | 2 | 0 | 2 | 0 | 833 |
| PERF-JS-LOOP-007 | Linear membership scan inside loop | 4 | 0 | 4 | 0 | 806 |
| PERF-PY-ALLOC-003 | Superlinear list accumulation in loop | 18 | 0 | 18 | 0 | 142 |
| PERF-PY-CALL-001 | Direct recursion | 1 | 0 | 0 | 1 | 848 |
| PERF-PY-CALL-002 | High cyclomatic complexity | 4 | 0 | 0 | 4 | 841 |
| PERF-PY-LOOP-001 | Deep loop nesting | 1 | 0 | 0 | 1 | 843 |
| PERF-PY-LOOP-009 | ˋtryˋ/ˋexceptˋ inside a loop | 2 | 0 | 0 | 2 | 851 |
| PERF-PY-MEM-002 | Container copy inside loop | 4 | 0 | 0 | 4 | 852 |
| PERF-RS-ALLOC-001 | Heap allocation inside loop (Rust) | 53 | 53 | 0 | 0 | 1 |
| PERF-RS-ARCH-001 | Module-graph cycle (Rust) | 2 | 0 | 2 | 0 | 132 |
| PERF-RS-ARCH-003 | Cross-module call coupling (Rust) | 1210 | 0 | 0 | 1210 | 238 |
| PERF-RS-CALL-001 | Direct recursion (Rust) | 76 | 0 | 0 | 76 | 159 |
| PERF-RS-CALL-002 | High cyclomatic complexity (Rust) | 65 | 0 | 65 | 0 | 44 |
| PERF-RS-LOOP-001 | Deeply nested loops (Rust) | 7 | 0 | 7 | 0 | 51 |
| PERF-RS-LOOP-002 | Expensive setup or I/O call inside loop (Rust) | 40 | 30 | 10 | 0 | 29 |
| PERF-RS-LOOP-004 | Variable-divisor division in innermost loop (Rust) | 5 | 0 | 0 | 5 | 234 |
| PERF-RS-LOOP-006 | Indirect call in innermost loop (Rust) | 4 | 0 | 0 | 4 | 878 |
| PERF-RS-LOOP-007 | Linear membership scan nested in loop (Rust) | 2 | 0 | 0 | 2 | 250 |
| PERF-RS-LOOP-008 | Member-chain dereference in innermost loop (Rust) | 1 | 0 | 0 | 1 | 235 |
| PERF-RS-MEM-002 | Block copy/clone in loop (Rust) | 17 | 0 | 17 | 0 | 135 |
| PERF-RS-STR-002 | Length query recomputed in loop (Rust) | 34 | 0 | 34 | 0 | 48 |
| PERF-RS-STR-003 | Unbounded unsafe memory operation (Rust) | 12 | 0 | 12 | 0 | 86 |
| PERF-RS-TYPE-001 | Large struct passed by value (Rust) | 3 | 0 | 3 | 0 | 156 |
| PERF-RS-TYPE-002 | Struct field ordering (padding candidate, Rust) | 7 | 0 | 0 | 7 | 718 |

## Profile queue

showing top 25 of 1761 functions

1. `supports_frames_beyond_the_direct_offset_range` — `Language/vlang/src/backend/mod.rs` — 1208 static cost units (v2) · 134× median · top 1% · production
2. `diagnostic_cap_is_enforced` — `Language/vlang/src/parser.rs` — 506 static cost units (v2) · 56× median · top 1% · production
3. `<anonymous>` — `Showcase/web/app.js` — 154 static cost units (v2) · 17× median · top 1% · production · unknown-trip ×5 — estimate incomplete
4. `assemble_named` — `Language/vasm/src/asm.rs` — 153 static cost units (v2) · 17× median · top 1% · production · unknown-trip ×6 — estimate incomplete
5. `allocate` — `Language/vlang/src/backend/regalloc.rs` — 146 static cost units (v2) · 16× median · top 1% · production · unknown-trip ×9 — estimate incomplete
6. `layout_pass` — `Language/vasm/src/asm.rs` — 141 static cost units (v2) · 16× median · top 1% · production · unknown-trip ×2 — estimate incomplete
7. `tokenize` — `Language/vasm/src/lex.rs` — 139 static cost units (v2) · 15× median · top 1% · production · unknown-trip ×3 — estimate incomplete
8. `liveness` — `Language/vlang/src/backend/regalloc.rs` — 136 static cost units (v2) · 15× median · top 1% · production · unknown-trip ×9 — estimate incomplete
9. `emit_op` — `Language/vlang/src/backend/emit.rs` — 131 static cost units (v2) · 15× median · top 1% · production · unknown-trip ×4 — estimate incomplete
10. `parse_directive` — `Language/vasm/src/asm.rs` — 129 static cost units (v2) · 14× median · top 1% · production · unknown-trip ×3 — estimate incomplete
11. `map` — `Cpu/src/bus.rs` — 128 static cost units (v2) · 14× median · top 2% · production · unknown-trip ×1 — estimate incomplete
12. `encode_directive` — `Language/vasm/src/asm.rs` — 128 static cost units (v2) · 14× median · top 2% · production · unknown-trip ×2 — estimate incomplete
13. `compile_and_run_with_budget` — `Showcase/vshow/src/compile.rs` — 128 static cost units (v2) · 14× median · top 2% · production · unknown-trip ×4 — estimate incomplete
14. `fold` — `Language/vlang/src/sema/consts.rs` — 103 static cost units (v2) · 11× median · top 2% · production · unknown-trip ×1 — estimate incomplete
15. `collect_symbols` — `Language/vlang/src/sema/resolve.rs` — 99 static cost units (v2) · 11× median · top 2% · production · unknown-trip ×4 — estimate incomplete
16. `parse_postfix` — `Language/vlang/src/parser.rs` — 92 static cost units (v2) · 10× median · top 2% · production · unknown-trip ×2 — estimate incomplete
17. `layout_struct` — `Language/vlang/src/sema/resolve.rs` — 88 static cost units (v2) · 9.8× median · top 3% · production · unknown-trip ×1 — estimate incomplete
18. `stmt` — `Language/vlang/src/dump.rs` — 87 static cost units (v2) · 9.7× median · top 3% · production · unknown-trip ×5 — estimate incomplete
19. `step_once` — `Vm/src/lib.rs` — 80 static cost units (v2) · 8.9× median · top 3% · production · unknown-trip ×1 — estimate incomplete
20. `parse_fn_item` — `Language/vlang/src/parser.rs` — 71 static cost units (v2) · 7.9× median · top 3% · production · unknown-trip ×1 — estimate incomplete
21. `struct_lit_expr` — `Language/vlang/src/sema/check.rs` — 67 static cost units (v2) · 7.4× median · top 4% · production · unknown-trip ×3 — estimate incomplete
22. `execute` — `Gpu/src/vm.rs` — 63 static cost units (v2) · 7.0× median · top 4% · production · unknown-trip ×2 — estimate incomplete
23. `item` — `Language/vlang/src/dump.rs` — 62 static cost units (v2) · 6.9× median · top 4% · production · unknown-trip ×4 — estimate incomplete
24. `ident` — `Language/vlang/src/lexer.rs` — 62 static cost units (v2) · 6.9× median · top 4% · production · unknown-trip ×1 — estimate incomplete
25. `parse_item` — `Language/vasm/src/asm.rs` — 61 static cost units (v2) · 6.8× median · top 5% · production · unknown-trip ×2 — estimate incomplete

showing the top 25 of 1761 functions; complete human list in `profile-queue.md`, machine rows in `agent-actions.json`.

## What this scan cannot see

- **Syntactic tier only** (`resolver_tier: syntactic`): no macro expansion, no type resolution.
- **Structural call edges** are name-based/semantic and may over/under-approximate; not resolved.
- **Static cost is a heuristic**, not a duration; a high rank is a hypothesis to profile.
- **Partial or failed parses** and unresolved includes reduce coverage; the counts above say by how much.
- **Findings are candidates** for human or agent review, never defect claims.
