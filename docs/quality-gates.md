# Quality gates

This document is **normative**. It describes what the tree is checked against,
where each check lives, and how to change a rule. [docs/testing.md](testing.md)
is its companion: that one says how to write tests, this one says what enforces
them.

The organising idea is that a rule the compiler does not check is not a rule.
Before this document existed, `docs/crate-usage.md` R5 ("layering is a dependency
rule, not a convention") and `kmux-app/src/lib.rs`'s "Hard rule: nothing in this
crate may depend on a UI toolkit" were both true statements that nothing
executable enforced. Every rule below names the thing that fails when it is
broken.

## The three tiers

| Tier | Where it is declared | What happens on violation |
|---|---|---|
| **Hard** | `[workspace.lints]` in the root `Cargo.toml`, plus `clippy.toml` | The build fails. `mise run clippy` runs `-D warnings`, so every entry is fatal in the hooks and in CI. |
| **Ratcheted** | `quality-baseline.toml` `[meta].ratcheted` | `mise run lint-gate` fails if the count for a crate goes **up** — or **down** without the baseline being updated. |
| **Structural** | `xtask/tests/dependency_direction.rs` | An ordinary test failure, so it rides `mise run test`, the pre-push hook, and CI with no extra step. |
| **Supply chain** | `deny.toml`, plus `[package.metadata.cargo-machete]` per manifest | `mise run deps-audit` fails on a licence outside the allow-list, an unignored RUSTSEC advisory, or a declared dependency nothing uses. |

**Hard lints never live in the ratchet, and ratcheted lints never live in
`Cargo.toml`.** That is not style: because `mise run clippy` is `-D warnings`,
anything declared at `warn` in `[workspace.lints]` is already fatal, so
declaring a lint with violations there breaks the tree on the spot. Ratcheted
lints are injected by the gate instead, which also keeps `cargo build` and
rust-analyzer quiet about debt you are not currently paying down.

## The ratchet

```
mise run lint-gate       # check — this is what CI runs
mise run baseline        # re-measure and rewrite quality-baseline.toml
```

`quality-baseline.toml` records, per crate and per lint, how many violations
remain. The gate fails in **both** directions:

* **Count went up.** A regression. The failure names up to five offending
  `file:line` sites, so it is actionable without a second run.
* **Count went down, baseline unchanged.** The budget is stale. This is the half
  people find surprising and it is the half that makes the ratchet work: a
  budget of 40 against 12 real violations is 28 violations of headroom that a
  future change can grow into without anyone noticing. Run `mise run baseline`.

Three details carry most of the weight:

**`--force-warn`, not `-W`.** The gate injects each ratcheted lint as
`--force-warn`, which outranks `-D warnings` (so the lint stays a warning and
gets *counted* rather than failing the compile) **and** any in-source `#[allow]`
(so a budget cannot be paid down by suppressing instead of fixing). Verified:
adding `#[allow(clippy::unwrap_used)]` over a new `.unwrap()` still fails the
gate, and additionally trips the `[[allows]]` budget.

**The `[[allows]]` budget.** A separate per-crate count of `#[allow]`
attributes. `#[expect(…, reason = "…")]` is deliberately not counted: it expires
by itself once it stops applying (`unfulfilled_lint_expectations` is a hard
lint), which is why AGENTS.md requires it for every new suppression. `#[allow]`
never expires, so what is left of it is debt with a number.

**Refusing partial measurements.** cargo stops at the first crate that fails, so
one hard-lint error leaves everything downstream of it unlinted — and unlinted
reads as *zero violations*. Writing that as a baseline would record budgets that
are too loose for half the tree. `mise run baseline` therefore refuses to write
when the run did not finish, and `lint-gate` skips budget comparison entirely
when it sees hard-lint errors, so the real cause is not buried under a dozen
phantom "stale budget" lines. This failure mode is not hypothetical: it is
exactly how the June 2026 mutation baseline came to report a fabricated 100% for
three crates.

**A build cache of its own.** The gate exports
`CARGO_TARGET_DIR=target/lint-gate`. cargo emits diagnostics only for units it
actually runs the driver on and replays them for units it considers fresh, so
sharing a tree with an ordinary `cargo clippy` — different features, no
`--force-warn` — lets whole crates come back fresh with nothing attached. A gate
run immediately after `cargo clippy --all-features` reported **0 violations for
all of kmux-app, kmux-ffi and kmux-gtk**; re-running it alone gave the real
counts. Numbers that depend on what you happened to run beforehand are not
measurements. The extra tree is the price.

**The unmeasured sentinel.** Prevention is not proof, so the gate also refuses a
result it should not believe: a crate whose *every* budgeted lint reads zero
against a combined budget of ten or more did not get measured — it did not fix
hundreds of violations across twenty lints at once. Ten is low enough that a
small crate genuinely clearing out still passes. Like the mutation gate's
believability check, this runs before the budget comparison and suppresses it,
and `--write` refuses outright; unlike it, the danger is a budget silently
tightened to zero, after which the next real violation reads as a regression
from a clean sheet.

### Graduating a lint

When a ratcheted lint reaches zero everywhere, it stops needing a budget and
starts being free:

1. Delete it from `[meta].ratcheted` in `quality-baseline.toml`.
2. Add it to `[workspace.lints]` in the root `Cargo.toml`, with a comment
   saying what clearing it involved.
3. `mise run baseline` to drop the now-empty rows.

Two lines of real change. The migration from column two to column one is the
point of the whole exercise; the baseline is scaffolding, not architecture.

### Toolchain stamps

`[meta].rustc` records the toolchain the counts were last measured on. The
toolchain floats on stable (`rust-toolchain.toml`), so a mismatch is the normal
state after a release and is not itself a failure: the gate still compares every
budget, and prints the stamp beside any failure. A compiler that changed what
fires then shows up as failures on a change that did not cause them, labelled as
the toolchain's — fix the lints, or re-measure with `mise run baseline`, in a
commit of its own rather than in the commit that changes code. A passing run on
a newer compiler prints a note; `mise run baseline` restamps it.

## Structural rules

`cargo test -p xtask` asserts five things about the dependency graph, read from
`cargo metadata`:

* No UI toolkit is reachable from `kmux`, `kmux-app`, `kmux-client`, or
  `kmux-protocol` — the failure prints the shortest offending path, e.g.
  `kmux -> kmux-app -> gtk4`, not just the fact.
* `kmux-protocol` depends on no internal crate.
* The internal graph is acyclic.
* `kmux-worker-protocol` never reaches a GUI frontend.
* Every workspace member is classified, so a sixteenth crate cannot silently
  escape the rules by being new.

Deliberately no `--filter-platform`: the platform-union graph is the strictest
reading and gives identical verdicts on the Linux and macOS runners.

`cargo run -p xtask -- deps-graph` prints the graph these read, for when one
fails and you want to see what it saw.

## Supply chain

`mise run deps-audit` is cargo-deny plus cargo-machete. Both were added because
nothing checked what they check:

* **Licences.** kmux ships `AGPL-3.0-only OR LicenseRef-Commercial`. A licence
  that is fine for the AGPL build can still be a problem for the other half, so
  "nobody has looked" is not a position a dual-licensed project can hold.
  `deny.toml` carries the allow-list; two weak-copyleft entries (MPL-2.0 for
  uniffi, LGPL for a wasi-only shim) are there with the reason attached.
* **Advisories.** A daemon speaking QUIC and TLS sits on rustls, ring and
  quinn, and had no RUSTSEC check at all. The first run found three live
  vulnerabilities — a remote memory exhaustion in quinn-proto from unbounded
  out-of-order stream reassembly, a reachable panic in rustls-webpki's CRL
  parsing, and unsoundness in `anyhow::Error::downcast_mut`. All three were a
  lockfile update away. Unmaintained crates are flagged at the strictest
  setting (`unmaintained = "all"`, the whole graph) and each one currently in
  the tree is listed in `deny.toml` with a reason, so it is a decision on the
  record rather than a category switched off.
* **Unused dependencies.** cargo-machete replaces the R4b grep in
  `docs/crate-usage.md`, which that document itself admitted "is a name check,
  not a compiler check" — it passed a dependency named only in a comment. Its
  first run found `kmux-ghostty` declared by `kmuxd` and used by nothing.

cargo-machete reads `use` statements, so a dependency used any other way — via
`#[serde(with = "…")]`, or purely for its build-script metadata — needs an
`ignored` entry in that manifest's `[package.metadata.cargo-machete]`, with a
comment saying why. An entry without one is the thing to be suspicious of.

## Documentation

`RUSTDOCFLAGS=-D warnings` on `mise run doc-check`. A rustdoc warning is a
broken intra-doc link or a malformed doc attribute: the docs say one thing and
render another, which is worse than saying nothing at all.

## Mutation score

Coverage is measured by mutation score, not line count. Two commands:

```
mise run mutants          # sweep, one pass per crate-group
mise run mutants-gate     # judge the sweep, then hold it against the baseline
```

`mise run mutants` dispatches by crate shape (`--lib`, `--bins`,
`--bins --tests`) because cargo-mutants passes `additional_cargo_test_args`
through verbatim and `--lib` hard-errors on a bin-only package — which it then
reads as "mutant caught".

**The gate asks whether to believe the sweep before it asks whether the sweep
is within budget**, and skips the budget comparison entirely when the answer is
no. This is the most important thing in this document. On 2026-06-14 the
recorded sweep reported `kmuxd` 712 caught / 0 missed, `kmux-gtk` 608/0 and
`kmux` 15/0 — a perfect score for 24k lines that had never been mutation-tested
at all, because `cargo test --package=kmuxd --lib` fails in a tenth of a second
with "no library targets found" and cargo-mutants read that failure, correctly
by its own lights, as a catch. 1,320 of 2,592 "caught" mutants were fabricated,
and the number was cited as evidence the daemon was well covered.

The tell is in each mutant's log: a caught mutant ran the test binary and some
test in it failed, so its log shows the libtest harness starting (`running N
tests`); a mutant "caught" by a target that does not exist has cargo's error and
no harness at all. The gate flags any package with a perfect score where not one
caught mutant's log shows the harness — evidence, not an inference, so there is
no threshold to tune. (It used to infer this from timing, a catch under a fifth
of the sweep's baseline or under a second without one, which would have flagged
genuine perfect scores: a crate-group's baseline tests every crate in the group
while a mutant's test phase tests only its own, and a small crate's whole suite
runs well under a second.) `mise run mutants-gate --write` refuses to record a
sweep it does not believe — recording a fabricated 100% would enshrine it.

Budgets are absolute `missed` counts, not percentages, so adding well-tested
code to a crate cannot fail an unrelated PR by moving a ratio. Only crates a
sweep actually covered are judged, so a sharded or scoped run says nothing
about the rest instead of reporting them all as stale.

Per PR, CI mutates **the diff only** (`--in-diff`) and judges it with
`mutants-gate --diff`, which holds it to **zero** survivors rather than to the
crates' `[[mutants]]` budgets: those count survivors across a whole crate, so
held against the few mutants a diff generates they would read as stale and let
that many new survivors through. That is why the diff job needs no baseline and
cannot go stale — its scope *is* the change under review. It can be skipped with
a `skip-mutants` label, which is visible on the PR.

The diff runs as four shards (`--shard k/4`, each `--in-place` so its baseline
builds on the cached `target/`), because rebuilding the mutated crate per
mutant is nearly all the cost and it divides by the shard count. The check a
PR shows, `Mutation (diff)`, is the job that merges them and runs the gate —
after refusing the sweep unless all four shards finished and uploaded results.
A shard that never ran leaves nothing, and the other three merged would read
as a clean diff; the weekly sweep's judge counts its eight shards the same way,
for the same reason.

Neither run writes the cargo cache every other CI job restores. The diff
shards only restore it; the weekly sweep warm-starts from it but saves under a
key of its own (`<os>-cargo-mutants-<Cargo.lock hash>`), so what a sweep leaves
in `target/` never becomes what the next CI job builds on.

Scoping flags are forwarded to every crate-group pass and echoed on each `==>`
line, so a CI log says what was actually swept rather than implying it. A group
with nothing in scope passes; a group that exits non-zero having written no
outcomes fails, because it did not run and its crates are unmeasured. When every
group ran and none had anything to test — a docs-only or xtask-only diff —
`mise run mutants` leaves `mutants.out/NOTHING_IN_SCOPE`, and `mutants-gate`
passes on that marker alone; with neither outcomes nor the marker it still fails.

See [docs/testing.md](testing.md) for the methodology, the per-crate table, and
the register of intentionally-untested areas.

## Running everything

| Command | Covers |
|---|---|
| `mise run fmt-check` | formatting |
| `mise run clippy` | the hard tier |
| `mise run lint-gate` | the hard tier **and** the ratchet |
| `mise run test` | tests, including the structural assertions |
| `mise run build-no-gpu` | the lean, wgpu-free path |
| `mise run mutants` | mutation score |
| `mise run mutants-gate` | believability + the mutation ratchet |
| `mise run deps-audit` | licences, advisories, unused dependencies |
| `RUSTDOCFLAGS=-D warnings mise run doc-check` | documentation |

`lint-gate` subsumes `clippy`, so CI runs the gate and not both. The pre-push
hook still runs `clippy`, which is the faster check and the one that catches the
common case.
