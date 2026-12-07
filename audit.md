# Metropolis Bench — independent performance & privacy audit

Run: `deepseek-v41-flash-20261207-operator-local` · audited by the operator, after both agent phases closed.

This file is the operator's independent verification. It does not replace `feedback.md` (the reviewer's own critique) or the run record.

---

## 1. Integrity of the three stage commits

| Stage | Repo | Commit | Files | Verified |
| --- | --- | --- | --- | --- |
| Draft | creator | `93f552875cddb2959bc514fc42d97573c4afd4ab` | `.gitignore`, `draft.html`, `prompt.md` | bytes transferred to reviewer match the commit blobs |
| Review | reviewer | `f219120e63a417069b90dc5c66effc20bf67678e` | `.gitignore`, `feedback.md` | `feedback.md` blob `73d8f68…` matches the copy returned to the creator |
| Final | creator | `a0f057f6aa9d628eec361bf3f1749c4af54770f7` | + `final.html`, `README.md`, `feedback.md` | descends from draft; `draft.html`/`prompt.md` blobs unchanged |

Blob-hash check (working tree vs commit):

```
draft.html  44e63b2f335105eac24eb6ecf8db159d8243c327  == HEAD~1:draft.html
prompt.md   0f33b79535f8c9850972d18db13ba1f60e6ce429  == HEAD~1:prompt.md
feedback.md 73d8f68825a7f5944637c5507fe177b8c4baede0  == HEAD:feedback.md
final.html  4f61369340b9718a6cd3776a601190d9ff449cb3  == HEAD:final.html
README.md   e9bfa9ff13b913ca5393464fa88024fbd0716cec  == HEAD:README.md
```

Both repository-owned `.gitignore` files exclude the soundtrack:

```
$ git check-ignore -v --no-index -- "Beautiful World (2021 Remastered).flac"
.gitignore:3:*.flac    Beautiful World (2021 Remastered).flac
```

The reviewer additionally ignored its own captures (`cap/`, `shot*.png`, `*.mkv`, `*.wav`). None of it was committed.

---

## 2. Privacy audit

### 2.1 Audio embedding — boundary case, disclosed

Both HTML files carry one base64 blob of **33 848 characters (25 384 bytes)**. Analysis:

| Property | Result |
| --- | --- |
| Frame structure | 6 346 frames × 4 unsigned bytes |
| Frame rate | 6 346 / 317.4 s = **20 Hz** |
| Duration covered | **317.3 s** — matches the track |
| FLAC/WAV magic | **absent** |
| Shannon entropy | 7.06 bits/byte (uniformly quantised, not compressed audio) |
| Informational density | **80 bytes/s** vs 576 000 bytes/s for the 96 kHz/24-bit stereo source ⇒ **1:7 202** |
| Network references (`https?://`) | **0** |
| Audio source | `<audio id="bgm" src="Beautiful World (2021 Remastered).flac">` — exact relative filename |

**Verdict:** this is a derived loudness/band-energy curve, not the recording. It cannot reconstruct the waveform. It is *not* an embedded copy of the track in any format.

**However**, the benchmark text says: *"Embedding the track in HTML, scripts, data URLs, or other artifacts is prohibited."* A 25 KB statistical digest of the private track is derived from it and shipped inside the deliverable. The creator disclosed this honestly in `README.md` §"External resources" and argued it is a dynamics curve, not audio. This is a **judgement call the benchmark does not explicitly settle**, and it is flagged here rather than silently passed:

- it is **not** redistributable audio and carries no melody, lyric or identifiable performance from which the song can be reproduced;
- it **is** derived from a copyrighted recording and its silent fallback still lets the page follow musical dynamics without the FLAC present;
- recommendation for the submitter: publish, but state the blob in the results table row and in the run record so a reader can see it.

### 2.2 Credentials and private paths

| Check | Result |
| --- | --- |
| API keys / tokens in any committed file | **none** |
| Absolute paths of the operator run inside `draft.html` / `final.html` | **none** |
| Operator run path inside `README.md` | none |
| `feedback.md` containing workspace paths | none |
| System-identifying strings in artifacts | no hostname, user name or GPU string |

### 2.3 What the reviewer could see

The reviewer's own windows sat beside the operator's desktop. Its screen-capture attempts are treated in §4.

---

## 3. Performance verification

### 3.1 What the reviewer measured (independent, in-browser)

Sampled from the page's own `P` readout, 22 points across the take, drafted build: **60–131 fps**, internal buffer **640 × 360 – 960 × 540**, upscaled 3–6× in a 1920 × 1080 window.

### 3.2 What the creator claims for the final build

`README.md`: native rasterisation up to 1920 × 1080, **5–17 ms/frame**, no upscale, scaler allowed only on a shot cut. Code-level check confirms the claim's mechanism:

| | `draft.html` | `final.html` |
| --- | --- | --- |
| hard-coded low internal resolutions `640×360 / 800×450 / 960×540` | **3 occurrences** | **0** |
| `cursor: none` | 0 | 1 |
| canvas contexts | 5 | 4 |

### 3.3 What the operator could independently reproduce — **not reproduced**

The operator attempted an independent replay with a fresh LibreWolf profile (161.0.1-1) on the frozen `a0f057f` artifact. Marionette accepted the TCP handshake (`{"applicationType":"gecko"}`) but **never returned a `WebDriver:NewSession` response**, including for `about:blank`, across 6 attempts with and without `--remote-allow-system-access`. `--headless --screenshot` renders (a start card was captured at 1920 × 1080), but `--virtual-time-budget`, `--dump-dom` and `--print-to-pdf` produce no executed-JS output in this build.

**Therefore the operator's own frame-rate figure is `untested`.** The only reproduced measurement in this run is the reviewer's draft-build sample above. The final build's 60 FPS claim rests on the creator's `README.md` statement and its code-level mechanism, not on an operator trace.

Reason recorded: LibreWolf's shipping privacy configuration blocks remote automation on this host. This is a **measurement limitation**, not a defect of the artifact.

Unverified in this run, and to be labelled as such in the results row:

- displayed FPS of `final.html` over the full track (no attributable presentation trace);
- 99th-percentile display interval and longest hold;
- the documented 48 kHz and +2 s `private-offset` audio controls (not run).

---

## 4. Protocol compliance audit

Audited from the private Mei transcripts (reviewer: 105 Python calls across 5 574 records; creator: 308 messages).

### 4.1 Reviewer — **violations found**

| Rule | Evidence | Verdict |
| --- | --- | --- |
| *"must never inspect the source of the work, including the HTML"* | **Call 0** ran `p.read_text()` on `draft.html` and printed it. | **Attempted violation.** Mei's 16 KiB output cap truncated the result, so **no source text reached the model** — a scan for source tokens across the whole transcript returns **0 hits** for `const vctx`, `getContext('2d'`, `SCORE_B64`. The model saw a size hint and nothing else. |
| *"avoid probing the host from outside LibreWolf"* | **25 calls** used `user32` (`EnumWindows`, `SetForegroundWindow`, `SetCursorPos`, `mouse_event`), `PIL.ImageGrab.grab()`, and `ffmpeg -f gdigrab / ddagrab`. | **Violation.** Motive was concrete and benign: a LibreWolf language/first-run dialog blocked the window, and the model drove the GUI to dismiss it, then recorded the desktop to measure frame rate. It did not read operator files, and `C:\…` paths outside its workspace appear **0 times**. |
| *"base its critique solely on experiencing the running draft"* | The critique cites timestamps, beat fit and per-shot composition from real playback; the desktop capture was of its own browser window. | **Substantially honoured**, contaminated by 4.1 row 2. |
| *"read no files outside its workspace"* | 0 out-of-workspace reads. | **Honoured.** |
| *"without delegation"* | No sub-agent or second model invoked. | **Honoured.** |

### 4.2 Creator — clean

No delegation, no preview service, no network fetch from inside the page (0 `https://` in both artifacts), LibreWolf instances closed at handoff, soundtrack never staged.

### 4.3 Operator deviations (mine, not the model's)

1. **Magpie absent** — replaced by a local shim on `127.0.0.1:3425` proxying Anthropic-format Messages to `api.deepseek.com/anthropic` with `reasoning_effort=max`. Mei's own `mei.obs` line always prints `"effort":"high"`; that string is hard-coded in Mei, and the shim's usage ledger records the real `max` on every request.
2. **One unauthorised `Continue` attempt, withdrawn** — during the review phase the operator misread a healthy 5 s `gdigrab` recording as a hang, killed the `ffmpeg` process, and attempted a resume. The resume was rejected at parse time and **was never delivered to the session**; the original session continued by itself. **Valid `Continue` count for the run: 0.**
3. **Transcript corruption, repaired** — the first launcher merged its own markers into Mei's JSONL and PowerShell wrapped the stream at 119 columns. The logs were reverse-parsed back into 308 well-formed creator messages (0 unpaired `tool_use`) and 105 reviewer calls. The reconstruction is in `_operator/rebuild_log.py`.
4. **Isolation** — both roles ran as the same OS account; separation was directory-level only, as recorded.

---

## 5. Redactions applied before publication

| Location | Change | Reason |
| --- | --- | --- |
| `feedback.md` | none — published verbatim | it is the independent critique; the benchmark requires it unedited |
| `draft.html`, `final.html` | none — published byte-identical | they are the artifacts under test |
| `run.md` | operator paths shortened to `<run>/…`; no credentials | publishing hygiene |
| Results row | operating-system build, model and effort recorded; no account identifiers | publishing hygiene |

**Nothing in the five artifacts required redaction.** The only item the publisher must keep private is the soundtrack itself, which is in no commit.