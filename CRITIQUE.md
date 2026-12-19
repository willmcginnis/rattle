# A critique of Rattle (research preview)

Reviewed: `anthropics/rattle` at commit `3237c1496bb7566637d2bacf51c67d8c984d4e56` ("Initial release", 2026-12-17 10:59 PST), the only commit in the repository.

This fork exists to hold this critique and a second, independently written one in `CRITIQUE-CODEX.md`. Nothing else in the tree is changed.

Labels used below:

- **MEASURED**: counted or run by the reviewer against the commit above.
- **DOCUMENTED**: stated by the repository's own documentation; the path is given.

A draft of this file was checked against the repository by an independent reviewer from another model family (GPT-6.3 Astra via Codex). Its findings over three rounds were each confirmed by reading and are folded in below.

## Summary

Rattle is a strong demonstration that AI agents can produce verification at very large scale, and a weak demonstration that the result can be trusted yet. The trusted base is long: AnTT's kernel, elaborator and cache, the front end, the definitions, the machine model, the driver, the `rattle` executable and the build (DOCUMENTED: `rattle/docs/THREAT_MODEL.md`, "What is trusted"). Within it, this critique is most concerned with two parts that are both new: the proof checker, and the reading of specifications.

## What is strong

- **The architecture is right.** Contracts are proved over MIR, a verified backend carries them to an executable, and the theorem ends at an executable model of x86-64 and Linux. The borrow checker and the proof generator are untrusted, because the checker rechecks their output (DOCUMENTED: `rattle/docs/THREAT_MODEL.md`).
- **The accounting is unusually candid.** The threat model lists known holes, and AnTT ships a record of wrong acceptances (DOCUMENTED: `antt/docs/soundness-record.md`, 136 KB). The record says its counts are lower bounds: faults cured before 2026-11-02 were not all kept.
- **No axioms in the core.** MEASURED: outside the Mathlib port, a search for lines beginning with `axiom` in `.antt` files under `rattle/`, `x86-model/`, `antt/lib/` and `antt/port/` finds one declaration, in `rattle/tests/prover`.
- **The scale is real.** MEASURED (raw line counts): 1,048,782 lines of `.rt` under `rattle/compiler`, 2,191,031 lines of `.antt` under `rattle/compiler`, 5,909,038 lines of `.antt` under `antt/mathlib`, and 97,676 lines of Lean under `x86-model`.

## Where it is weak

1. **The proof checker is new and little examined.** DOCUMENTED (`rattle/docs/THREAT_MODEL_DETAILS.md`, "How it has been tested"; `antt/docs/soundness-record.md`): AI agents wrote the main kernel in December 2026; the record says it was written "in hours"; four closed proofs of ⊥ were found in it between 2026-12-11 and 2026-12-14 (rows J2 to J5), each fixed on the day it was found; and "No person has read it line by line." In fairness, the same record describes heavy differential and mutation testing of this kernel, and `antt/docs/overview.md` says the new elaborator "has less behind it still." On size: AnTT counts its main kernel at 17,238 code lines, a figure that includes its heap, bytecode compiler and interpreter; the same table gives Lean's kernel as "5,850, or 20,000 with its runtime" (`antt/docs/overview.md`). MEASURED: `antt/kernels/judge` holds 25,928 raw lines.

2. **The evidence that would settle this is withheld.** DOCUMENTED: the consistency proof of the second ("proved") kernel is unpublished (`antt/docs/kernel/proved.md`), as are the reference checker and the old kernel that produced most of the soundness record. AnTT also keeps unpublished lists of some 750 open faults, which it describes as "mostly right programs refused, costs and poor messages", with none known to admit an ill-typed item from text (`antt/docs/overview.md`). The kernel proof covers rules that are looser in places than the documented theory and gives no model under an axiom, while the Mathlib and GRH ports rest on excluded middle and a choice function (`antt/mathlib/TRUST.md`).

3. **The cache and the build are part of the soundness boundary.** DOCUMENTED (`antt/docs/soundness-record.md`): 21 false statements were accepted through the cache, and eight false-statement faults are listed as open across all layers, two of them whole classes. The threat model tells users to delete old and checked files and rebuild after changing a library when steps are run by hand; it says it knows of no such fault under Bazel (`rattle/docs/THREAT_MODEL.md`, "Known holes").

4. **What a statement means is the softest layer.** The pitch is that a reader reviews contracts and skips proofs. But the surface language has no formal semantics, the front end is trusted and is documented to miscompile some programs silently, and the record's table lists 68 open "texts that read otherwise" for the elaborator and 74 for the new elaborator's own. By the record's convention an older row stays open until it is retested and cleared, so some of these may no longer reproduce. The overview also sorts open cases across layers by what a user loses, and its table counts 78 open under "a tactic's choice moved with spelling, order, the cache or an option" and 65 open under "a text meant another term than it reads" (`antt/docs/overview.md`). One documented example on the Rattle side: `Some LIMIT` in a pattern binds a new variable and matches any `Some`.

5. **The guarantee has a large escape hatch.** DOCUMENTED: the executable may abort for lack of stack at any call, so a program that overflows at once satisfies the theorem (`rattle/compiler/backend/refinement/README.md`); a total program does no IO, IO contracts describe system calls and not their effect, and each foreign function's contract becomes an axiom (`rattle/docs/THREAT_MODEL.md`).

6. **The tested machine model is not the one the proofs use.** DOCUMENTED: the Lean model is tested against real systems; the AnTT copy is assumed equal. The Linux model's tests skip about half of the programs with threads.

7. **Cubical type theory is an unusual foundation for this job.** Porting classical Mathlib into it needs coded types and propositions rebuilt through excluded middle. DOCUMENTED (`antt/mathlib/TRUST.md`): nothing proves outright that the translated statements say what Mathlib's say. The file describes three comparison steps that held the two together during translation, and names some 1,100 declarations compared by nothing, mostly lemmas that state a record field (963) and `mk` constructors (153). The same table that counts kernels credits Lean with 25 other checkers.

8. **The speed goals are aspirations.** MEASURED: a search of the Markdown files for "100 ms", "10x faster", "faster than Rust" and "debug build" finds the README's goals and no measurement of them. DOCUMENTED: bootstrapping the compiler takes four to six hours and 32 GiB. The zlib figure (about 1.5x libdeflate) is labelled preliminary; it does use a 42-file held-out set.

9. **It is hard to audit in practice.** A single commit with no history, unmaintained, no contributions accepted. Much of AnTT's documentation is written in a terse private idiom ("a yes", "the door") that is slow to read.

## The fault counts have not levelled off

DOCUMENTED (`antt/docs/soundness-record.md`, table by layer and month): the elaborator row shows 10 faults in September, 10 in October, 141 in November and 144 in December. This trend is confounded: early records are incomplete, and `antt/docs/overview.md` says that, of all the wrong acceptances recorded across layers (not the elaborator's alone), over a fifth were found in two days of rereading and about a third in one day of side-by-side attacks. It is a statement about search effort as much as about the code. Separately, Rattle's threat model says of its own audit of the `rattle/` folder, which did not cover AnTT or the machine model: "since every search has found something, you should expect more."

## The GRH statement

MEASURED: `antt/mathlib/grh/src/Statement.antt` is 70 lines. It states the Riemann hypothesis without defining ζ: for 0 < σ < 1, if the real and imaginary parts of the alternating (eta) series both converge to 0, then σ = ½. The Dirichlet case is stated the same way over a record of periodic, completely multiplicative functions. This is a careful way to keep the trusted statement small. That this form gives back the usual statement is proved in Lean over Mathlib's reals (`antt/mathlib/grh/Converse.lean`; DOCUMENTED in `antt/mathlib/DETAILS.md`), not in AnTT over the reals the statement uses.

## Hands-on results

All MEASURED on one machine: 8 cores, 24 GB, x86-64 Linux, at the commit above. This section was added after the independent review and was not part of it.

- **AnTT builds as documented.** `cargo build --release -p antt -p antt-core` took 17 min 19 s and peaked at 5.3 GB resident (the README says about 15 minutes and 9 GiB).
- **The standard library checks quickly.** `antt check lib` from an empty cache admitted all 85 modules in 1.5 s. `antt-core --show std.Nat.add_comm` then rechecked 6,343 items with the second kernel in 0.26 s and printed the elaborated statement, with "axioms: none".
- **The Mathlib library check passes.** `mathlib/tools/run.sh library` reported "PASSED: 401565 declarations in 11162 modules of the library; each kernel checked 1281234 items". The `antt check` step took 941 s; the whole run took 19 min 14 s and peaked at 10.0 GB. The README's figure is about six minutes on 16 cores for the check, so this is consistent with it.
- **A false proof is refused.** A two-line attempt to prove `zero ≡ suc zero` by `refl` was rejected with a type mismatch.
- **Simple stale-cache attempts are refused.** With a warm cache, changing the statement of an allowed axiom from `zero ≡ suc zero` to `zero ≡ zero` made a dependent proof fail as it should, including when the file's modification time was held fixed. No row of the soundness record was reproduced; the open rows need hosts, interface files or contrived layouts that were not tried.
- **Not run:** the Rattle compiler bootstrap (four to six hours, 32 GiB), the GRH translation (needs a built Lean checkout and 26 GiB), and anything on the x86 model.

## Public reception (as of 2026-12-19)

- Hacker News, "Anthropic's Rattle Language" (item 50953345): 706 points and 389 comments when fetched. The three authors answered questions there. One answer worth recording: fairness is assumed weak at both the x86 and MIR levels. One author's reply on the kernel: agent red-teaming hardens kernels, AnTT's was kept small and close to the theory, and the slow kernel's proof exists but is unreleased.
- r/rust, "Three bugs in Anthropic's verified Rattle parser": links a post at modulovalue.com showing three valid programs that the verified parser rejects. Its point is the one in item 4 above: a proof shows the parser matches its specification, not that the specification says what was meant.

## What would change this assessment

- Publish the proved kernel's Lean proof and the reference checker.
- An export format for outside checkers exists (`antt/docs/export-format.md`). Have a small checker written independently of AnTT replay it over the libraries, and publish the result.
- Freeze the kernels and the elaborator and report fault discovery over time.
- Give the surface language a semantics, or check the front end against one.
