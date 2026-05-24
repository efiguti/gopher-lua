# gopher-lua performance research — handoff

> **Read this first if you're picking up performance work on this fork.**
> Self-contained context dump from the session that produced the
> existing patches. Future you (or future LLM) should be able to
> start from here with no other input.

## 1. What this fork is for

The fork at `github.com/efiguti/gopher-lua` (local clone:
`/home/efraim/adk2/forks/gopher-lua`) exists because a downstream
project — `luatools` — needs to run **thousands of Lua function
calls per second** with Go↔Lua marshaling on the hot path. Upstream
`yuin/gopher-lua v1.1.2` is correct but has several allocation-heavy
patterns that bottleneck that workload.

The fork is **not a hostile fork**. Goal: keep semantics
identical, keep API additive, ship patches that could plausibly
be upstreamed. The default branch `master` mirrors upstream
verbatim.

### Remotes

```
origin   git@github.com:efiguti/gopher-lua.git    # the fork
upstream https://github.com/yuin/gopher-lua.git   # canonical
```

### Branches (as of this writeup)

- `master` — mirrors `upstream/master`. No fork-specific commits.
- `fix-setlist-extended-form` — carries all 4 patches below.
  Name is now misleading (it has more than the SETLIST fix); kept
  for continuity since downstream `luatools` pins to it.
- `perf-research` (this branch) — base for new performance work,
  branched from `fix-setlist-extended-form` so the existing patches
  are in play.

### Downstream consumer

`luatools` (separate Go module). Its `go.mod` has:

```
require github.com/yuin/gopher-lua v1.1.2
replace github.com/yuin/gopher-lua => github.com/efiguti/gopher-lua v0.0.0-<ts>-<hash>
```

So all `import "github.com/yuin/gopher-lua"` in luatools resolves
to this fork via the replace. Any commit pushed to a branch that
luatools' pseudo-version pins to becomes live there as soon as
they `go get` the new commit.

**Critical:** if you change exported API, luatools won't compile.
Specifically: luatools uses `L.LNumber2I`, `lua.Options.NumberPoolSize`,
and depends on `(*LState).where()` not panicking on out-of-range
debug info. See patches below.

## 2. Patches currently applied

### Patch 0 — `compile.go`: SETLIST extended form (commit `4b5ebb6`)

**File:** `compile.go` (and possibly `parse/`, search for SETLIST).
**Why:** OP_SETLIST extended form for large array literals
(`{1, 2, 3, ..., N}` with N ≥ 25,550) was crashing at compile time
in upstream. Patch fixes the compile path.

**Status:** ⚠️ **INCOMPLETE.** Compile succeeds for arbitrary N,
but at **runtime**, tables with N ≥ 25,551 elements come out with
the inner field missing (specifically: `t.outer.arr` exists at
compile but `arr` field is `nil` at runtime). Test that
documents this is in `luatools/gluabc/fork_verify_test.go` —
`TestVerify_GluaFork_BisectSizes/n=25551+` is skipped with a
"see gopher-lua fork" comment.

**Next steps:** investigate the runtime path. Likely in
`vm.go` / `opcode.go` — wherever SETLIST is executed. Compare
upstream's behavior; this fix only touched the compile side and
may need a complementary runtime fix.

### Patch 1 — `alloc.go`: `(*LState).LNumber2I` exposed

```go
func (ls *LState) LNumber2I(v LNumber) LValue {
    return ls.alloc.LNumber2I(v)
}
```

**Why:** the `(*allocator).LNumber2I` already exists in upstream
and uses an `unsafe.Pointer` trick to amortize `LNumber→LValue`
interface boxing across slab pages. But it's unexported on
`*LState`, so external code (encoders writing many numbers) can't
share that path. This patch makes the existing optimization
accessible from outside the package.

**Downstream use:** `luatools/pool/vm/encoding/encoding.go`'s
`marshalCtx.marshalValue` uses `L.LNumber2I` for `kindInt/Uint/Float`.
Drops alloc count from ~1 per LNumber to ~1 per slab page
(default 32 numbers/page; configurable, see next patch).

### Patch 2 — `state.go`: `Options.NumberPoolSize`

```go
type Options struct {
    // ... existing ...
    NumberPoolSize int  // page size of internal LNumber allocator; defaults to 32 if zero
}
```

`newLState` reads `options.NumberPoolSize` and passes it to
`newAllocator(pageSize)` (default 32 preserved when unset).

**Why:** the previous patch is much more effective when the page
size matches the workload. luatools benches numeric slices of
hundreds to thousands of floats — page size 32 means many slab
allocs per call; page size 1024 collapses a 1000-float marshal to
one slab alloc. The downstream caller sets this via
`lua.Options{NumberPoolSize: 1024}`.

### Patch 3 — `state.go`: bounds-check in `where()`

```go
// Before:
line = fmt.Sprintf("%v:", proto.DbgSourcePositions[cf.Pc-1])

// After:
pos := cf.Pc - 1
if pos >= 0 && pos < len(proto.DbgSourcePositions) {
    line = fmt.Sprintf("%v:", proto.DbgSourcePositions[pos])
} else {
    line = "?:"
}
```

**Why:** `proto.DbgSourcePositions` is empty when debug info is
stripped from the bytecode (which is exactly what `luatools/gluabc`
does — it strips debug to shrink the tar). With upstream code,
**any** `RaiseError` from a Go LGFunction in a stripped-bytecode
context panics with index out of range when reading
`DbgSourcePositions[cf.Pc-1]`. This patch returns `"?:"` for
unknown line info instead of panicking.

**Status:** unambiguous upstream bug; should be upstreamable as a
defensive fix.

### Patch 0+1+2+3 commits on `fix-setlist-extended-form`

```
5e24870  state, alloc: expose LNumber2I on LState, add NumberPoolSize option, bounds-check where()
4b5ebb6  compile: fix OP_SETLIST extended form for >25,550-element array literals
75f4976  docs: update README                                        (upstream)
b87eac2  chore: update test workflow                                (upstream)
```

## 3. Where the time and allocations go (profiles)

These numbers come from `luatools` benchmarks against this fork.
The fork itself doesn't have benchmarks; building any here is
welcome.

### CPU profile — `BenchmarkExecute_StructInStructOut` (heavy)

End-to-end Go→Lua→Go call with a struct of 100 strings, 1000
floats, plus an xxhash callback into Go. ~77 µs/op, 168 allocs/op.

| Function                               | Cum CPU | Notes |
|----------------------------------------|---------|-------|
| `gopher-lua.mainLoop`                  | **71%** | bytecode interpreter; *the* dominant cost |
| `gopher-lua.LNumber2I` (slab path)     | 16%     | already amortized via the existing slab |
| `runtime.mallocgc`                     | varies  | driven by allocation rate below |
| `gopher-lua.opArith`                   | ~9%     | arithmetic opcodes |
| `LTable.RawGet*`                       | several %| key lookups |

**Reading:** the interpreter loop itself is the biggest fish. Even
if you optimized all marshaling to zero, you'd save ~15-20% of CPU
total. The biggest single function to improve is `mainLoop` or its
high-frequency callees (`opArith`, `opGetTable`, `RawSetString`,
etc).

### Allocations profile — `BenchmarkMarshal_Complex` (pure encoding)

This bench runs `encoding.Marshal` on a deeply-nested struct, no
PCall. ~30 µs/op, 609 allocs/op. Allocs by source:

| Source                              | Flat %  | Notes |
|-------------------------------------|---------|-------|
| `LTable.RawSetString` (inline)      | **60%** | Go map insertion for the dict portion of LTable |
| `marshalValue` (in luatools encoding)| 19%    | `LString→LValue` boxing on return |
| `newLTable` (inline)                | 16%    | one alloc per `CreateTable` |
| `reflect.unsafe_New`                | 4%     | reflect's own internal allocs (MapIter etc) |

**Reading:** **76% of allocations come from gopher-lua internals,
not the caller's code.** Specifically:

- Every `RawSetString` allocates because the LTable's hash portion
  is backed by a Go map; each new key creates a new map entry.
- Every `CreateTable` is a fresh `*LTable` allocation; no pool.
- `LString → LValue` boxing requires heap-allocation per call
  (LString is `type LString string`, 16 bytes, doesn't fit in
  the 1-word interface data slot).

The three structural problems above are where the biggest
non-API-breaking wins live.

## 4. Optimization candidates, ranked

In rough order of expected impact × low risk. **None of these have
been measured yet** — they're directional and require profiling
to confirm.

### A. `LString2I` slab (mirror of `LNumber2I`)

**The single biggest known win for string-heavy workloads.**

`LNumber2I` already proves the pattern: allocate a slab of
`LNumber` values, hand out pointers, the interface boxing then
references the slab slot instead of doing a fresh `convT*` heap
alloc. Same idea would work for `LString` — except LString is
variable-size data (a Go string header).

Two ways to attack:

1. **String-header slab:** maintain a slab of `LString` values (each is a 16-byte string header). New `(*allocator).LString2I(s LString) LValue` returns an LValue whose interface data points into the slab. Same trick LNumber2I uses, just for a 16-byte type instead of 8.

2. **Interned LString table:** if the same strings recur (struct field names like "name", "age", "items"), an interning table avoids both the boxing AND the underlying string copy. Requires a hash lookup per call.

Path 1 is simpler and matches the existing pattern. Path 2 has higher upside for workloads with repeated keys (which most real workloads have — struct field names repeat).

Add `Options.StringPoolSize` (defaulting reasonably) for symmetry.

**Expected impact:** drops ~100+ allocs/op from luatools' heavy
bench. CPU win is smaller (~5-10%) because string boxing itself
is cheap; the GC pressure reduction is the bigger contribution.

### B. LTable hash storage: replace `map[LValue]int` with custom hash

**Higher-effort, biggest potential win.**

The hash portion of `LTable` is backed by a Go `map`. Reading
gopher-lua source: `LTable.RawSetString` triggers a Go map
insertion through `mapassign_faststr`. Profile shows this is **60%
of allocations** in the marshal-complex bench.

Each Go map insert can:
- Allocate a bucket entry
- Trigger map growth (more buckets)
- Hash the key string

A custom hash table designed for LValue keys could:
- Avoid the Go map's bucket-overhead allocation
- Use a single contiguous backing array with linear probing
- Pre-size when `CreateTable(0, n)` hint is given (already passed
  by callers but apparently doesn't fully eliminate per-insert
  allocs)

Risk: this is a significant refactor of `table.go`. Semantics
must remain identical (iteration order with `ForEach` etc).

**Expected impact:** could cut alloc count by 40-60% on marshal-
heavy workloads. CPU win smaller but real.

### C. LTable pool / freelist for short-lived tables

In typical marshal workloads, an LTable is created, populated,
passed to lua, used during the call, then becomes garbage. The
**LState owns the GC**, so lua's GC reclaims them.

A pool of pre-allocated LTables, reset between uses, could
eliminate the `newLTable` 16% allocation share.

Complications:
- LTable's internal map needs to be cleared, not just reset.
- Lua-side code may retain references — pool can't reclaim if so.
- Best fit: tables created by Go code for a known-short scope
  (the Marshal call site). Lua-created tables go through the
  normal GC path.

Possible API: `(*LState).BorrowTable() *LTable` /
`(*LState).ReturnTable(*LTable)`. Callers (the encoding package)
opt into the pool; others continue using `CreateTable`.

**Expected impact:** drops ~50 allocs/op on luatools' marshal bench
(the table-creation share). Modest CPU.

### D. Specialised `RawSet` variants that skip LValue boxing

Today `RawSetString(key string, value LValue)` requires the
caller to box concrete types into the LValue interface. Each
LBool/LNumber/LString → LValue conversion is potentially an
alloc.

Adding:
```go
func (t *LTable) RawSetStringNumber(key string, n LNumber)
func (t *LTable) RawSetStringString(key string, s LString)
func (t *LTable) RawSetStringBool(key string, b LBool)
```

… avoids the boxing alloc at the call site. Internally these
still need to store an LValue in the table — but the table's
internal representation can know the concrete type, OR can use
the same LNumber2I/LString2I slab to box without per-call malloc.

Risk: API surface bloat. The wins compose with A and B above.

**Expected impact:** depends on caller adoption. If luatools'
encoding package switches to these, drops several allocs per
struct field marshaled.

### E. `mainLoop` micro-optimizations

71% of heavy-bench CPU is in the interpreter. Easy wins are
unlikely (Lua has been optimized for decades), but possible
investigations:

- **Hot opcodes:** profile shows `opArith` taking ~9% cum.
  Reading the dispatch logic in `state.go` / opcode handler —
  any bounds checks or interface conversions that can be hoisted?
- **Register file**: `mainLoop` operates on a `registry` (stack-
  based register window). The frame setup per CALL might be
  optimizable.
- **Inline opGet/opSet for constant keys**: if the bytecode
  references a constant string key, RawGetString is the path.
  Could pre-resolve at compile time.

This is the highest-ceiling and hardest-to-realize bucket. Save
for after A-D.

### F. PCall setup overhead (per-call constant cost)

Each `*LState.PCall(nargs, nret, errFn)` does:
- Save registers
- Set up a new frame
- Run the bytecode
- Restore on return
- Recover from any error

For tiny lua functions (`add(a,b) return a+b end`), the per-call
overhead dominates the actual computation. The `luatools/pool/
BenchmarkExecute_Concurrent` bench shows ~2 µs/op for a function
that itself is two table reads + an addition.

Possible angle: a "fast PCall" path for known-leaf lua functions
(no `error()` possible, single return value). Risky because lua's
`error()` semantics need preserving — but if the function-level
metadata says "no error can be raised here", the recover path is
unnecessary.

## 5. Constraints — don't break these

- **Lua semantics**: every program that runs correctly on upstream
  must run correctly on this fork. The PUC-Lua test suite plus
  `gopher-lua`'s own `_glua-tests/*.lua` should pass.
- **Single-goroutine LState rule**: `*LState` is not safe for
  concurrent use. Preserve that — don't add internal locks that
  would slow the common single-goroutine path.
- **API stability**: luatools depends on `(*LState).LNumber2I`,
  `Options.NumberPoolSize`, the patched `where()`. Any new API
  is fine; removing/renaming existing ones breaks downstream.
- **`go.mod` module path**: stays `github.com/yuin/gopher-lua`
  because luatools uses a `replace` directive (idiomatic Go-fork
  pattern). Don't change the module path.

## 6. Suggested research methodology

For the next session:

1. **Baseline first.** From the luatools repo:
   ```
   go test -bench=. -benchmem -count=5 -benchtime=2s ./pool/... > /tmp/before.txt
   ```
   Plus CPU/mem profiles:
   ```
   go test -bench=BenchmarkMarshal_Complex -benchmem -benchtime=3s \
     -cpuprofile=/tmp/cpu.out -memprofile=/tmp/mem.out \
     -o /tmp/encoding.test ./pool/vm/encoding/
   go tool pprof -top -alloc_objects -nodecount=25 /tmp/mem.out
   ```
   (Note `-o /tmp/encoding.test` — without this, `go test` with
   `-cpuprofile` leaves the compiled binary in cwd.)

2. **Pick one optimization** from §4. Don't combine. Each change
   should be measurable in isolation.

3. **Implement minimally.** Smallest patch that achieves the
   structural change. Save refactoring for later.

4. **Re-bench with the same `-count=5`.** Use `benchstat` for
   significance (`go install golang.org/x/perf/cmd/benchstat@latest`):
   ```
   benchstat /tmp/before.txt /tmp/after.txt
   ```

5. **Run the gopher-lua test suite.** From this dir:
   ```
   go test ./...
   ```
   Plus the luatools test suite from its dir:
   ```
   go test ./...
   ```
   Both must stay green.

6. **Commit per optimization.** Reverting is easier; profiles
   stay attributable.

## 7. Build/test commands

From this directory (`/home/efraim/adk2/forks/gopher-lua`):

```bash
go build -o /tmp/glua ./cmd/glua    # build the CLI
go test ./...                        # all gopher-lua tests
go test -run TestSomething ./...     # focused test
go vet ./...                         # static analysis
```

From luatools (its location depends on user's working setup;
prior to the destination move it was at
`/home/efraim/adk2/proj/claude/luatools`):

```bash
go test ./...                        # all luatools tests
go test -bench=. -benchmem ./pool/...
```

## 8. Existing perf facilities in upstream gopher-lua

Worth knowing about — these already exist and may be relevant:

- **`(*allocator).LNumber2I`** in `alloc.go`: the slab trick we
  exposed in Patch 1. Reading its implementation is essential
  before designing LString2I.
- **`SkipOpenLibs` option:** disables auto-opening of stdlib
  modules. Saves significant LState construction time when
  callers don't need everything.
- **`MinimizeStackMemory` option:** dynamic call-stack sizing.
- **`CallStackSize`, `RegistrySize` options:** preallocate
  per-LState memory; avoids growth allocs.
- **`CreateTable(narr, nrec)`:** pre-sizes the array AND record
  portions. Callers in luatools already pass good hints; the
  question is whether internals fully use them (some profile
  evidence suggests `RawSetString` still allocs even with size
  hints — investigate).

## 9. Upstream-PR review (research direction)

Before reinventing, check what's been tried upstream:

```bash
# In this dir:
git log upstream/master --all --oneline | head -40
git log --all --oneline --grep='perf' | head -20
git log --all --oneline --grep='alloc' | head -20
```

And on GitHub: scan https://github.com/yuin/gopher-lua/issues and
`/pulls` for `perf`, `alloc`, `LTable`, `LNumber2I` keywords.
Some optimizations may have been proposed and rejected for
specific reasons — knowing those reasons saves time.

## 10. Quick reference — files in this repo

- `alloc.go` — `allocator`, `LNumber2I` slab. **Critical for any
  numeric/string boxing work.**
- `state.go` — `LState`, `newLState`, `Options`. Patches 1, 2, 3
  touch this.
- `table.go` — `LTable` implementation. **Critical for any
  table-storage work.**
- `vm.go` — `mainLoop`, opcode dispatch. **Critical for any
  interpreter work.**
- `compile.go` — bytecode compiler. Patch 0 touches this.
- `value.go` — `LValue`, `LString`, `LNumber`, `LBool`, etc.
  Type definitions.
- `_lua5.1-tests/` — PUC-Lua reference test suite. **Run this
  before/after any semantic change.**
- `_glua-tests/` — gopher-lua's own tests.
- `cmd/glua/` — the standalone Lua CLI; useful for ad-hoc lua
  scripts during investigation.

## 11. What I'd actually do first (opinion)

If I had one afternoon: **profile + LString2I**. Concrete steps:

1. Run `BenchmarkMarshal_Complex` in luatools with -memprofile.
2. Confirm the LString boxing share — it should be ~125+ allocs
   per call on that bench.
3. Implement `(*allocator).LString2I(s LString) LValue` mirroring
   the LNumber2I pattern, with associated `(*LState).LString2I`
   and `Options.StringPoolSize`.
4. Wire luatools' encoding package to use it for `kindString`/`kindBytes`.
5. Re-bench. Expect 100+ allocs dropped per call on the bench.

Then `benchstat` to confirm, commit, push, hand over.

## 12. What's NOT worth doing

- Premature inline of the kind-switch in encoding (already tried;
  rolled back; see luatools memory `project-state.md` for the
  story). The compiler handles it well.
- Renaming the module path / module structure. Idiomatic Go-fork
  with replace works.
- Carrying a fork forever. Long term, the patches should be
  upstreamed:
  - Patch 1 (`LNumber2I` exposure) and Patch 2 (`NumberPoolSize`)
    are additive and uncontroversial. PR-ready.
  - Patch 3 (`where()` bounds check) is a bug fix. PR-ready.
  - Patch 0 (SETLIST) is incomplete; finish it first.

## 13. End-state goal

Eventually: this fork is empty (all patches upstreamed). Until then,
`fix-setlist-extended-form` carries the patches and `master`
mirrors upstream so any rebase / merge is mechanical.

For *perf-research* specifically: produce a series of focused
commits, each with bench numbers in the commit message, each
green-tested. When done, either merge into
`fix-setlist-extended-form` or open PRs to upstream depending on
how the changes feel.
