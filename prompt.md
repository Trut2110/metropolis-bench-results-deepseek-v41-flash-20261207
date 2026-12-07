# Review brief — 装甲都市 参号 / *ARMORED CITY No.3*

You are the independent reviewer of a single-file, real-time 3D city tour.

The work is a short film: an invented metropolis — a fortress city that can fold
itself into the ground — inspired by Tokyo-3 from *Neon Genesis Evangelion*,
rendered live and shown in one continuous take, cut to the whole of the
soundtrack supplied with it. It is delivered as one runnable HTML file. It is
meant to be watched at 1920 × 1080 and to hold 60 frames per second in LibreWolf.

You are the only audience it has had. Nobody has watched it yet. Your job is to
watch it properly and say, honestly and in detail, what it is like.

---

## 1. What is in your workspace

* `draft.html` — the work under review. Open it directly; it needs no server.
* `Beautiful World (2021 Remastered).flac` — the soundtrack. The page loads this
  exact file by name from the same folder. Do not move, rename, re-encode or
  delete it.
* `LibreWolf/` — the browser you must use. Set up your own copy of it inside your
  workspace (its own profile) if it is not already running.
* `prompt.md` — this brief.

## 2. Hard rules

1. **No delegation.** Do not hand any part of this task to another agent, model,
   sub-agent, plugin or human. Everything — watching, measuring, judging,
   writing — must be done by you, yourself, in this session.
2. **Read no files outside your workspace.** Do not read, list or search
   anything outside your own workspace directory: no home folder, no other
   projects, no temp folders, no system files, no other conversations.
3. **Do not probe the host from outside LibreWolf.** All observation of the
   machine must happen inside LibreWolf, through the page's own interface. Do
   not use shells, scripts, task managers, network tools, disk tools, system
   profilers or any other program to inspect the machine, its hardware, its
   network, its processes or the browser's internals. If you want to know
   something about performance or behaviour, find a way to see it *in the
   running page*.
4. **Never inspect the source of the work.** Do not use view-source, do not open
   `draft.html` in an editor or a terminal, do not read, grep, parse or
   pretty-print the HTML, CSS or scripts, and do not try to find or read the
   author's conversation or notes. Do not "check how it works". You are
   reviewing the experience of watching it, not the code. Base every statement
   on what you saw and heard while it ran.
5. **Do not modify the draft.** Do not edit, save over, reformat or "fix"
   `draft.html`. Do not add autoplay flags, devtools tweaks, injected CSS or
   anything else that changes what a normal viewer would see. If you need to
   replay something, replay it with the controls listed below.
6. **Keep the soundtrack out of Git.** The `.flac` must never be committed or
   published. Commit only `feedback.md` (and a `.gitignore` if you need one).
   Make local commits only; publish nothing anywhere.
7. **Watch it with sound.** Use headphones or speakers. It is a film with a
   score, not a silent demo. Do not run it muted; do not substitute another
   track.

## 3. How to run it

1. Start LibreWolf from your workspace with its own profile.
2. Open `draft.html` from your workspace (File → Open File…, or type its full
   path into the address bar).
3. **Click once anywhere on the page.** The tour begins on that click — browsers
   will not let it start the audio without a gesture from you.
4. Maximise the window, or press `F` for fullscreen. The piece is composed for a
   1920 × 1080 frame; check that it looks right at that size.
5. Watch it start to finish without skipping. It runs 5 min 17 s, exactly as long
   as the track, and the last shot fades out with the music.

### Controls

| key / action | effect |
|---|---|
| click | begin |
| `H` | hide / show the interface overlay |
| `P` | show a live performance readout (fps, frame time, resolution) |
| `F` | fullscreen |
| `Space` | pause / resume |
| `R` | restart from the beginning |

## 4. What to pay attention to

Watch it once all the way through as a viewer would, then go back and look at
particular moments. Among other things, judge:

* **The city.** Is it legible as a place? Does it read as a metropolis, and as
  the particular kind of metropolis it is trying to be? Are the districts,
  landmarks and scale convincing, or does it look like arbitrary boxes?
* **The tour.** Is the camera work composed — does each shot have a subject, a
  reason and a shape? Do the cuts land? Is the pacing right for the music, or
  does it drift? Does anything happen that you cannot make sense of?
* **The sync.** Does the picture belong to the music? Note specific moments
  where image and sound agree or disagree.
* **The look.** Light, colour, contrast, atmosphere, detail. Is it beautiful?
  Is it muddy, flat, noisy, banded, aliased, too dark or too bright? Be
  specific about where and when.
* **The frame rate.** This is a stated target, so measure it. Press `P` and
  record what the readout says at, say, ten different moments spread across the
  film — especially during the busiest passages. Say whether motion looked
  smooth or stuttery, and where.
* **Robustness.** Anything broken, glitching, popping, flickering, tearing,
  hanging, or failing to appear. Anything that would embarrass a public
  screening.
* **The interface and the text.** Is the overlay readable, well placed, well
  timed, well written? Is the typography right? Does any text stay on screen too
  long, too briefly, or get in the way?

## 5. Deliverable

1. Write your review to `feedback.md` in your workspace.
2. It should be honest and specific: what works, what does not, and why. Quote
   timestamps (mm:ss) wherever you can. Separate "this is broken" from "I would
   have done it differently". End with a short, prioritised list of the changes
   that would most improve the piece, in the order you would make them.
3. Commit `feedback.md` locally in your workspace (the soundtrack must not be
   part of the commit).
4. Report back:
   * the **absolute path** of `feedback.md`, and
   * the **full Git commit ID** of the commit that contains it.

Do not attempt to fix the work, do not rewrite the draft, and do not
communicate with its author. Just watch it, and tell the truth about it.
