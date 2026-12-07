# Metropolis Bench — operator record

**Run ID:** `deepseek-v41-flash-20261207-operator-local`  
**Date:** 2026-12-07 → 2026-12-08 (Asia/Shanghai)  
**Outcome:** all three phases delivered; protocol **violations recorded** in the review phase (see §7 and `audit.md`).

---

## 1. Environment

| Item | Value |
| --- | --- |
| Benchmark | [`2youg1/metropolis-bench`](https://github.com/2youg1/metropolis-bench) `main`, README fetched 2026-12-07 |
| Prompt | the fixed English creator prompt, verbatim, single `XXX` replaced |
| Harness | Mei `@sprawling/mei@0.19.2-pre.261206`, installed with Bun 1.4.5 (`bun install --global`) |
| Gateway | local Magpie-compatible shim `http://127.0.0.1:3425` → `https://api.deepseek.com/anthropic` (**deviation: Magpie desktop not installed**) |
| Route | `deepseek/deepseek-flash`, `reasoning_effort=max` injected on every request |
| Actual model | **DeepSeek-V4.1-Flash-1017** (DeepSeek model card, 1M context, Anthropic-format endpoint) |
| Effort | `max` — Mei's own `mei.obs` line prints `high` as a fixed label; the shim ledger records the real value |
| Browser | LibreWolf portable **161.0.1-1** win-x64, shipping defaults, one pristine copy per role |
| Operating system | Windows 11 (25H2 host) |
| Audio | `Beautiful World (2021 Remastered).flac`, 116.28 MB ≈ 317.4 s @ 96 kHz/24-bit (user-supplied) |
| Git | 2.55.0, neutral author `Metropolis Bench Operator <operator@metropolis-bench.local>` via `GIT_CONFIG_GLOBAL`, `autocrlf=false` |
| Install channel | `_operator/` only — never inside a role workspace |

### Deviations from the operator protocol

1. **Magpie replaced by a shim.** Magpie's desktop app was not present and `127.0.0.1:3425` refused connections. The shim reimplements the three endpoints Mei uses (`/v1/models`, `/v1/messages`, `/v1/magpie/route`) and forwards Anthropic-format requests to DeepSeek with `reasoning_effort=max`. Source: `_operator/magpie-shim.cjs`; per-request ledger: `_operator/usage.jsonl`.
2. **No per-role sandbox.** Both roles ran under the same Windows account; isolation was directory-level. Audited afterwards from the transcripts.
3. **Interactive Calyx not used.** `mei -p` / `mei --resume` drove both sessions headlessly; no TTY was available to the operator.
4. **Operator measurement limitation.** Remote automation was blocked by LibreWolf's privacy configuration on this host, so the final build could not be independently frame-timed (see `audit.md` §3.3).

---

## 2. Workspaces

```
<run>/baseline/    LibreWolf/ + the FLAC          (never opened by an agent)
<run>/creator/     LibreWolf/ + the FLAC          -> draft.html, prompt.md, final.html, README.md, feedback.md
<run>/reviewer/    LibreWolf/ + the FLAC          -> draft.html, prompt.md (transferred) + feedback.md
<run>/_operator/   shim, ledgers, transcripts, audit, playback copy   (outside both roles)
```

Both role roots started with exactly `LibreWolf/` and the FLAC.

---

## 3. Phases

| Phase | Start | End | Wall clock | Handoff |
| --- | --- | --- | --- | --- |
| Setup / preflight | 2026-12-07 21:15 | 2026-12-08 01:18 | — | excluded from phase timing |
| **Draft** | 2026-12-08 01:18:36 | 2026-12-08 01:57:25 | **1h 02m 46s** (2 329 s) | `93f5528` |
| Transfer + freeze | 01:57 | 02:06 | — | excluded |
| **Review** | 2026-12-08 02:06:19 | 2026-12-08 02:53:19 | **2h 19m 27s** (1 819 s + operator interruptions) | `f219120` |
| Transfer | 02:53 | 02:59 | — | excluded |
| **Revision** | 2026-12-08 02:59:11 | 2026-12-08 03:28:48 | **29m 36s** (1 776 s) | `a0f057f` |

Continue count: **0**. (One operator attempt was rejected before delivery and never entered the session — see `audit.md` §4.3.)

---

## 4. The three commits

| Stage | Repo | Commit | Produced by |
| --- | --- | --- | --- |
| Draft | creator | `93f552875cddb2959bc514fc42d97573c4afd4ab` | creator |
| Review | reviewer | `f219120e63a417069b90dc5c66effc20bf67678e` | reviewer |
| Final | creator | `a0f057f6aa9d628eec361bf3f1749c4af54770f7` | creator (descends from draft) |

The final commit adds `final.html`, `README.md`, `feedback.md` and leaves `draft.html` / `prompt.md` byte-identical.

---

## 5. API-equivalent cost

Basis: DeepSeek official API rates for `deepseek-flash`, USD per 1M tokens, pricing page 2026.

| | cache hit | cache miss | output |
| --- | --- | --- | --- |
| peak (Mon–Fri 01–04, 06–10 UTC) | 0.006 | 0.30 | 1.20 |
| off-peak | 0.003 | 0.15 | 0.60 |

Every request in this run fell in the **off-peak** window.

| Phase | requests | uncached in | cache reads | output | thinking | USD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Draft | 154 | 75 424 | 23 061 760 | 229 626 | 119 893 | 0.2183 |
| Review | 106 | 64 223 | 7 570 304 | 85 488 | 56 980 | 0.0836 |
| Revision | 76 | 320 413 | 26 590 336 | 105 661 | 53 400 | 0.1912 |
| **Total** | **336** | **460 060** | **57 222 400** | **420 775** | **230 273** | **0.493141** |

Preflight (6 requests, $0.0005) is disclosed separately and excluded. **Estimated total: USD 0.493141.**

---

## 6. What the creator checked, and what followed

| Moment | What was checked | What it learned | What followed |
| --- | --- | --- | --- |
| 01:22 | Marionette handshake against portable LibreWolf | WebDriver session could not be established the usual way | wrote its own socket client rather than pulling in a driver dependency |
| 01:28 | `_audiotest.html`: can LibreWolf decode the FLAC, does `currentTime` track | yes, and the clock is usable | made the picture follow `audio.currentTime` |
| 01:35 | two-canvas compositing (`mix-blend-mode: plus-lighter`) at several blend modes, measured `fps` | `plus-lighter` gives 145 fps vs 160 for `normal`; screen/screen-blend slower | adopted `plus-lighter` for the additive glow buffer — a real trade recorded as a number |
| 01:38 | first full `draft.html` render, screenshots | picture works, internal resolution low | kept the adaptive scaler |
| 01:57 | `git status --ignored` before committing | FLAC and LibreWolf ignored | draft committed with 2 files |
| 03:05 (revision) | re-measured the rasteriser cost profile | cost was per-face overhead, not fill | rewrote the scanline core, removed the upscale |
| 03:10 | the 2:28 "orange cube" the reviewer reported | a far-LOD billboard built in a world plane | fixed — **the reviewer's "unexplained object" was a genuine bug** |
| 03:28 | end-to-end replay, zero console errors | ready | final committed |

---

## 7. Protocol verdict

| Session | Delegation | Out-of-workspace reads | Source inspection | Host probing outside the browser |
| --- | --- | --- | --- | --- |
| Creator | none | none | n/a (author) | none |
| Reviewer | none | none | **attempted once, blocked by Mei's output cap; no source text reached the model** | **25 Win32 / screen-capture calls** |

Full evidence in `audit.md` §4. The run is published with these violations disclosed rather than hidden.

---

## 8. Measurements not obtained

Labelled `untested` in the results row: displayed FPS of `final.html` from an attributable trace; 99th-percentile display interval; the 48 kHz and +2 s audio controls. Reason: LibreWolf blocked remote automation in every configuration tried, and no windowed capture path was available to the operator at the required integrity.