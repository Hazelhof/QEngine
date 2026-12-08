# UPSTREAM-DRAFT-2026-12-09 — the QEngine test-lane packet

**STATUS 2026-12-09: Filing 1 was sent to the maintainer as bpx03/QEngine#92; Filing 2 is NOT sent and waits on his reply to #92.**

**Originally a draft for internal review.** Bench note, 2026-12-09. Nothing here has been sent to a
maintainer. upstream is the product, this is a bench; upstream's licence and headers are untouched. Measurement host:
a 4x16 GB class box (the shape their `tests/host_budget_unit.cpp:278` already encodes). Publishing here makes the
bodies reviewable before filing; the decision to file stays the owner's, per body. (One filing fact: an outside
account cannot set labels on the venue — `AddLabelsToLabelable` and the REST route both refuse — so #92 went
unlabelled, `enhancement` intended.)

Two filings, in this order: Filing 1 first; Filing 2 only after the maintainer's reply to Filing 1 (it proposes adding
a name to the list Filing 1 part 1 asks to confirm). Bodies below are the exact bytes that would be posted, minus this
header.

---

## Filing 1 — The CPU test lane is real, but narrower than the tree — and no published image can run it

> First, a thank-you, specific rather than general: the CPU-only unit lane is what let us validate host-side work on a box
> that is not yours. We found it late — by grepping for `ctest`, which appears in the project once, in a source comment at
> `CMakeLists.txt:149` — and it has been the most useful thing in the tree for us since. Two of our own reports are now
> standing tests in it: `tests/test_server_mock.py` and `tests/test_reasoning_effort.py` both name club-3090 #1966, and
> `tests/host_budget_unit.cpp:278` carries a 4x16 GB TP2/TP3/TP4 case at a 262K window with the parameter sweep to match.
>
> **1. Seven tests on disk are never registered, and two registered names have no file.**
> `CMakeLists.txt:151` names twelve targets. At `v1.7.4`, fresh clone at the tag: `cmake -B bt -G Ninja -S . && ctest -N` →
> **`Total Tests: 10`**. Missing from the lane: `env_unit`, `graph_oom_unit`, `guard_rule_unit`, `host_budget_unit` (397
> lines), `kv_evict_unit` (1,182), `page_out_unit`, `gptoss_capi_unit` (864) — plus `q8_layout_unit` (130), which looks like
> the file the stale `w4_layout_unit` name was left behind by, and `qfn_pp_plan_unit`, whose file is absent at the tag.
>
> We pre-flung this before asking, so the report is not a TODO list: **six of the seven build and pass today** in the CUDA
> 13.1 devel container with no GPU (`env_unit`, `graph_oom_unit`, `guard_rule_unit`, `host_budget_unit`, `kv_evict_unit` —
> which prints `all passed` — and `q8_layout_unit`, `ok (0 failures)`). Two are legitimately out: **`page_out_unit`** needs
> `src/safetensors.cpp` on the link line *and* an argument on a real disk filesystem (it exits 2 with a usage line, so adding
> it as-is would turn `ctest` red — it looks deliberately unregistered), and **`gptoss_capi_unit`** links the gpt-oss C API,
> which `src/gptoss/build.sh` builds outside the CMake graph — not a defect, just not a CPU-lane target.
> **So the ask is small and specific: register the six that pass, correct `w4_layout_unit` → `q8_layout_unit`, and tell us
> whether `qfn_pp_plan_unit` was removed or renamed.** We don't want to add names to a `foreach` and have the exclusions look
> like our preferences; the six green ones are the part we can vouch for.
>
> **2. The python suite cannot run in any container you publish.**
> `docs/advanced.md:1330-1337` says `pip install -r requirements-dev.txt` and names four CPU tests — correct as far as it
> goes. `ghcr.io/bpx03/qengine:1.7.4` ships `/opt/venv` with `fastapi`, `uvicorn`, `numpy`, `httpx` and **none of**
> `jsonschema`, `requests`, `psutil`, `jinja2`, `tokenizers`, `transformers` or `torch`: of the 54 `tests/*.py` that reference
> no GPU at all, **46 die at import** in that image. The `Dockerfile` has a build stage and a runtime stage and no test stage.
> We worked around it with an environment on our own box, so this is not a blocker for us — it is the reason most people never
> run the lane. **Would you take a test stage** (install `requirements-dev.txt`, run `ctest` and the model-free python tests,
> no `--gpus`)? We would rather send it than ask for it, and it needs no card to prove.
>
> **3. `tests/mock_engine.c` deserves a line in the docs — and here is one thing it already certifies.**
> It is a ctypes-compatible `libqengine` with scripted replies (`QE_MOCK_SCRIPT`, `QE_MOCK_MASK`, `QE_MOCK_LOG`,
> `-DMOCK_TIER0` / `-DMOCK_GRAMMAR` / `-DMOCK_BAN`) that drives the whole HTTP server on CPU, and `tests/env_write_shim.c` is
> an `LD_PRELOAD` spy for the issue #11 `setenv` race. Between them, roughly the python suite's server-level tests run with no
> engine and no card — which is exactly the gate a contributor on a different card class needs, and nothing in `docs/` points
> at it. Its bound is honest and we state it: at TIER 0 the server prints the fallback list and **degrades**, so the test
> passes by exercising the degraded path. Right for behaviour, protocol, admission, parsing and refusal shape; never a
> stand-in for a rate or a numerics claim.
>
> One measured data point on that degraded path: even with `cache` in the fallback list, a TIER-0 run still answers a repeated
> request with `usage.prompt_tokens_details.cached_tokens` populated in the OpenAI response (`0`, then `56` of `57` prompt
> tokens) — server-derived, not an engine read-back. That is the exact field our own cache probe reads, so the mock already
> covers the response-shape half of a check we used to only be able to do on a live boot. (Second property, noted so nobody
> mis-reads it: a `QE_MOCK_SCRIPT` shorter than the number of requests repeats its last scripted reply rather than erroring.)
> **Is the mock a supported seam for contributors?** If yes, a paragraph in the tests section would save the search we did;
> if it's internal, that is a fine answer and we will keep treating it as pinned to a tag.
>
> **4. The `FLASH_TEST_*` hooks — may we treat them as stable?**
> Twenty, all present as literals in the shipped `libqflash.so` at this tag, none documented: `CAL_NOISE`, `CP_LOAD_OOM`,
> `GRAPH_LAUNCH_OOM`, `GRAPH_OOM`, `GRAPH_OOM_HARD`, `GRAPH_OOM_RANK`, `LINK_GBPS`, `LINK_HOST`, `LINK_REAL_GBPS`,
> `LINK_SKIP`, `PICK_PP`, `PREAD_FAIL`, `RUN_STALL`, `SLOW_CARD`, `TP4_WINDOW`, `TP_CTX_STOP`, `TP_LOAD_OOM`, `TP_RAM_STOP`,
> `UNPARK_MISS`, `VRAM_HOG_MB`. Several are instruments we built ourselves before discovering theirs — `VRAM_HOG_MB` is the
> ballast we wrote a boot for, and `LINK_GBPS` with `_LINK_SKIP`'s per-transfer-kind mask is a slow-link dial with
> attribution. From the comments (`#9`, `#59`) these read like your reproducer kit for reported defects, which is the workflow
> that has been most useful to us as reporters. **Short question: are they intended for contributors, and stable enough to
> build on?** We use them as instruments pinned to a tag, never as a contract. If the answer is "internal, may vanish", a
> one-line note in `advanced.md` saying so saves the next person the same search.
>
> **5. Two sentences we cannot resolve from inside the file — offered as a reader of our own regression case, not as a
> correction.** Both are places where two lines in your own tree sit side by side and we genuinely cannot tell which is
> current; each is ours to ask because our hardware is the example inside them.
> (a) `src/flash/flash_capi.cpp:3210` reads `env_ll("FLASH_CP_MIN_TOKENS", 6144)`; the comment at `:4013` documents the
> default as 7168. Which is current? Whichever it is, aligning the other half helps, because the comment is the sentence a
> tuner reads.
> (b) `README.md:153` says 4-or-more Flash-Next cards run `tp` "exactly 4 equal cards with verified P2P, otherwise a pipeline
> (`pp`)". `src/flash/pp_plan.h:253` caps the group at `kMaxGroupTp = 3` *"(TP4 is a separate item)"*, and the n=4 branch at
> `:732` — the one our class lands in — carries *"#12, 4 x RTX 5080: tp 310 vs pp 145 tok/s at c = 1; the model's 4-card
> numbers stay unfitted"*. On the box `host_budget_unit.cpp:278` already encodes, a 4-card boot does give us `tp`; we have no
> view on whether "unfitted" means the prose should say "default by rule, not by tuned fit" — we raise it because that line
> decides what a reader expects from the shape we actually run.

---

## Filing 2 — Could the stage/ordinal arithmetic join the pure-host headers, so `ctest` can reach it?

> Your CPU-only lane (`CMakeLists.txt:149`, `ctest`, the twelve named `*_unit` tests, no GPU) is how we were able to check a
> change at all on a box that is not yours: several of these build and pass standalone inside the CUDA 13.1 devel image with
> `g++ -std=c++17 -Isrc -I.`, which is a genuinely useful property and we would not have guessed it from the docs.
>
> The pattern in that lane is that the *decision* lives in a header and the engine calls it, so the test can read the
> decision: `src/archive_order.h`, `src/kernels/comm_rule.h`, `src/kernels/xchg_seq.h`, `src/flash/guard_rule.h`,
> `src/drv_gate.h`, `src/host_pressure.h` — eleven of them by our count, which is why we read this as your house idiom rather
> than a coincidence of two files.
>
> The piece we keep tripping over is the dense engine's **stage/rank layer-ordinal** arithmetic — `pp_range()` and the count
> of linear (or full-attention) layers below a stage's range, used to key per-layer scratch and state arrays. It currently
> only exists inside `Worker`, so the only way to test it is to boot it.
>
> That has cost us several sessions of false negatives: on a rank whose range does not start at 0, a whole-vector walk and a
> range-filtered walk produce different ordinals for the same layer, and every check we ran was on the first rank, where the
> two coincide — so the clean results were a property of the test shape, not the code. Nothing a CPU test could have caught,
> because nothing CPU could see it.
>
> **Would you accept** a small header (say `src/stage_range.h`) holding `pp_range(n, rank, ngpu, lo, hi)` and a
> `below(n_from, is_full, lo)` counter as pure host functions, the engine's call sites reading them, and a
> `stage_range_unit.cpp` in the existing `foreach` list — asserting the two walks agree when `lo == 0` and disagree otherwise,
> and that a stage's owned ordinals are exactly `[below(lo), below(hi))`? No behaviour change; it is the same arithmetic moved
> where `ctest` can reach it. We have it written against the shape of your other unit tests and can send it as a PR if the
> form is acceptable.
