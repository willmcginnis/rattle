# Rattle: How far does the proof actually reach?

> Provenance: this critique was written independently by GPT-6.3 Astra (OpenAI, through the Codex CLI at high reasoning effort) on 2026-12-19, from a fresh clone of `anthropics/rattle` at commit `3237c1496bb7566637d2bacf51c67d8c984d4e56`, without sight of `CRITIQUE.md`. It read and searched the tree and did not build it. Its text below is unedited. Its file and line citations were then checked against that commit by opening each cited range, and the one command it cites was re-run; all held.

**MEASURED** — I reviewed commit `3237c1496bb7` (`git rev-parse --short=12 HEAD`) by static inspection, without building the project or reproducing its benchmarks.  
**DOCUMENTED** — Rattle presents an unusually ambitious verification result connecting intermediate-language contracts to executable bytes, conditional on a substantial trusted base (`README.md:38,68–76`).  
My assessment is that this is a significant research achievement whose strongest results deserve serious study, but whose assurance is presently inadequate for production use.

## What is strong

**DOCUMENTED** — The backend theorem is considerably stronger than preservation of successful return values. It relates concurrent executions, ordered system-call requests and replies, and potentially infinite runs. Safety applies even to unfair schedules, while whole-run correspondence requires fairness and survival (`rattle/compiler/backend/refinement/DETAILS.md:7–11,109–119`).

**DOCUMENTED** — The project takes specification testing seriously. Its authors report differential frontend testing on roughly 26,000 generated programs, backend comparisons against the MIR interpreter, deliberate introduction of faults, and repeated attempts to establish false contracts. They disclose limitations of those experiments, including bugs discovered after apparently successful audits (`rattle/docs/THREAT_MODEL_DETAILS.md:377–392`).

**DOCUMENTED** — AnTT offers a second route to checking finished proof terms without rerunning elaboration. The bootstrap additionally provides a procedure for rechecking a smaller compiler against separately supplied claims and MIR. These are valuable architectural provisions for independent scrutiny (`antt/README.md:67–87`, `rattle/bootstrap/recheck/README.md:3–38`).

**DOCUMENTED** — The machine model distinguishes behavior permitted by manuals from behavior inferred experimentally on particular processor families. It records which assumptions exceed the manuals and where observations overturned earlier conclusions. That is unusually useful documentation for anyone deciding whether a machine theorem applies to their system (`x86-model/x86/docs/CLAIM.md:91–116,171–193`).

## Where it is weak

1. **The ordinary proof checker has insufficient assurance.**

   **DOCUMENTED** — Both kernels and the rewritten elaborator were days old at publication. Four fixed defects in the main kernel admitted closed proofs of falsehood, including two involving 32-bit truncation. The soundness record counts 31 historical false-statement admissions across layers, 21 attributed to caching, with eight cases or classes still open. These categories include misinterpreted axioms and missing disclosures. They should not be conflated with eight surviving kernel inconsistencies (`antt/docs/overview.md:12–15,62–64,75–89`, `antt/docs/soundness-record.md:13–36,57–79`).

   **DOCUMENTED** — The second kernel's unpublished Lean proof establishes a model for an axiom-free, complete collection under its translated rules. Those rules differ from AnTT's. The driver, census of theorem premises, parts of memory management and patched translation tools remain trusted. The second implementation was derived from the first (`antt/docs/kernel/proved.md:4–32`, `antt/docs/soundness-record.md:81–92`).

   My principal concern is correlated failure. Agreement between these implementations provides weaker evidence than an independently designed checker would.

2. **The trusted base is substantially larger than the headline suggests.**

   **MEASURED** — `python3 -B antt/tools/front-page/counts.py` reports 17,238 code lines for the main kernel, 8,233 for its interface and supporting components, 18,601 for caching, 5,453 for the reader and 410,123 for elaboration. These categories overlap and should not be summed.

   **DOCUMENTED** — The detailed inventory correctly distinguishes trusting term validity from trusting statement meaning. Rattle additionally trusts source lowering, semantic definitions, standard-library contracts, the verdict driver, build infrastructure and bootstrap. Its normal compiler executable has no covering theorem. Foreign contracts become axioms and reduce the guarantee to MIR (`antt/docs/overview.md:42–58`, `rattle/docs/THREAT_MODEL.md:19–29,43–49`).

   **DOCUMENTED** — Even the borrow checker's exclusion from the trusted base needs qualification. Its inferred lifetime bounds can make a returned closure's library theorem vacuous, although a program verdict checks calls (`rattle/docs/THREAT_MODEL_DETAILS.md:232`).

   The detailed documentation is commendably candid. The opening description of a fully verified backend invites a broader interpretation than these qualifications support.

3. **A successful proof can establish surprisingly little about intended behavior.**

   **DOCUMENTED** — Stack overflow is permitted at any call. An executable that immediately reports overflow can satisfy the backend theorem. Heap safety also rests on library contracts because MIR treats the heap as ordinary library code (`rattle/docs/THREAT_MODEL_DETAILS.md:19–27,56`).

   **DOCUMENTED** — Pattern names such as `Some LIMIT` can bind variables, and equality between cells can ignore their contents. There is no command displaying the resolved Rattle clause. The recommended workaround is independently stating and proving equality with the generated guarantee (`rattle/docs/THREAT_MODEL_DETAILS.md:101–117,145–149`).

   Resource abstraction is a defensible design choice. Silent reinterpretation of specifications and known frontend miscompilations are defects. Their combination makes human review particularly difficult.

4. **The last step to physical hardware remains empirical.**

   **DOCUMENTED** — The processor correspondence claim ends at failed assumptions or stuck states and supplies no fairness guarantee. No valid profile suffices to prove stock Linux correct. The separate userspace model claims one-sided simulation, acknowledges rare counterexamples, and reports skipping roughly half its threaded test programs. Some rejected traces remain unexplained (`x86-model/x86/docs/CLAIM.md:14–27,187–189`, `x86-model/x86-user/docs/CLAIM.md:3–27,325–331`).

   **DOCUMENTED** — Rattle assumes correspondence between the tested Lean model and its AnTT counterpart, specific Linux behavior, restrictions on special files and signals, and an incompletely mechanized argument about newly mapped memory (`rattle/compiler/backend/refinement/README.md:19–32`).

   Booting Linux is impressive evidence of executable coverage. It cannot establish that every relevant real execution is represented.

5. **The mathematical demonstrations establish conditional results.**

   **DOCUMENTED** — Mathlib coverage excludes 88 of 230,940 eligible theorems. The translation changes 146 definition bodies, and some declarations receive no correspondence comparison. The interpretation of propositions and coded types also differs from Lean's (`antt/mathlib/README.md:5–6`, `antt/mathlib/TRUST.md:19–40`).

   **DOCUMENTED** — The GRH result concerns Dirichlet L-functions and depends on excluded middle and a designated choice function, `eps`. Its elimination through ordinary choice is argued informally. The large translated proof must be regenerated externally, and the underlying proof is described as awaiting peer review (`antt/mathlib/DETAILS.md:42–67`, `README.md:52–53`).

   I regard the standalone mathematical statement over AnTT's reals as a particularly good design decision. The demonstration remains conditional on the checker, axioms and interpretation of that statement.

6. **Performance evidence is promising but narrow.**

   **DOCUMENTED** — The 10× compilation and sub-100 ms incremental figures are goals. The documented incremental command skips verification (`README.md:8–12`, `rattle/docs/REFERENCE.md:52`).

   **DOCUMENTED** — Against libdeflate, the assembly decoder reports 1.56× on warm held-out AMD workloads and 0.36× on fresh 4 KiB inputs. Held-out timings influenced an allocation change. The ray-tracing comparison used an earlier compiler and its benchmark is absent (`rattle/examples/zlib/benchmark/README.md:60–93`, `rattle/examples/ray_tracer/README.md:273–279`).

   These results support the feasibility of fast verified applications. They offer limited evidence for general LLVM competitiveness.

## What I checked in the code

**DOCUMENTED** — `rattle/compiler/backend/codegen/lemmas/Theorem.antt:249–305` constructs `IsBuiltFrom` using closure and executable refinement. `refinement/behavior/src/Behavior.antt:131–156`, relative to `rattle/compiler/backend/`, requires a nondecreasing, unbounded correspondence clock. This prevents an infinite execution being explained by permanently stopping MIR time. The negative proofs in `codegen/tests/theorem/lemmas/WrongFiles.antt:37–87` exclude concrete wrong-return and panic executables for a program returning seven.

**DOCUMENTED** — `antt/crates/antt-elab/src/artifact.rs:4900–4923` explicitly loads cached items through trusted admission. Its comment claiming exclusive construction of the grant is stale. `antt/devloop.sh:563–575` permits three sites, including two for installing kernels. This is an audit-documentation discrepancy, with no demonstrated soundness consequence.

**DOCUMENTED** — `rattle/tests/programs/variants.sh:198–232` supplies an actual proof exploiting impossible vector growth to discharge a solver's return obligation. Separately, `rattle/examples/zlib/format/specs/Deflate.antt:109–117` limits distance codes to 30. The implementation acknowledges that its reference accepts and rejects cases differently from the RFC (`format/src/deflate.rt:4–20`). Agreement with this reference is the precise achievement.

**DOCUMENTED** — `antt/mathlib/src/Base/Reads.antt:12–19` makes a proposition's interpretation a record field with no accompanying correctness law. Conversely, `antt/mathlib/tools/check.py:556–582` explicitly requests both kernels, checks the GRH theorem's printed type and rejects displayed theorem dependencies on `ac`. These checks materially improve auditability.

**DOCUMENTED** — The zlib benchmark validates timed outputs byte-for-byte (`benchmark/time-batch.js:38–44`), but its corrupted-checksum control accepts any exception, including driver failure (`benchmark/measure.js:52–59`, `benchmark/codecs.js:61–73`, under `rattle/examples/zlib/`). That control cannot distinguish deliberate rejection from a crash.

## What would change this assessment

Publish the second kernel's complete proof, translator patches and replay procedure. Commission an independent checker and external audit. Provide a cache-independent release verification path with machine-readable resolved contracts and explicit axiom dependencies. Establish resource-sensitive progress guarantees, strengthen correspondence between both machine models, and publish reproducible compiler comparisons separating verified and unverified builds.

I would prioritize checker assurance and specification transparency above additional demonstrations of scale.
