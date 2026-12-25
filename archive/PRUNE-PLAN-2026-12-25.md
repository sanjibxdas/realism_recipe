# Prune Plan — Realism Recipe (2026-12-25)

Direction from Sanjib: the repo has too much stuff. Other agents given it get
confused about which rules to use; the video generator gets confused about
what to focus on. Keep ONLY proven, logical realism rules. Remove
unnecessary/illogical stuff that makes video unrealistic.

**Headline: 144,543 words across 20 files → target ~1,800 words in ONE
README an agent actually loads. Everything else becomes a clearly-marked
archive that is never loaded by default.**

---

## 1. Current size

| File | Words | Lines |
|---|---:|---:|
| README.md | 4,468 | 531 |
| your_files/realism-recipe.md (clean copy) | 3,536 | 435 |
| prompts/templates.md | 20,547 | 1,159 |
| prompts/negative-prompts.md | 8,104 | 688 |
| prompts/example-prompts.md | 11,458 | 1,272 |
| workflows/character-consistency.md | 7,014 | 215 |
| workflows/segmenting-and-stitching.md | 6,254 | 210 |
| workflows/verification-checklists.md | 4,381 | 206 |
| sources/ (14 files) | 78,781 | 4,327 |
| **Repo total** | **144,543** | **9,053** |

Rule counts:

- README: **57 numbered rules + 22 unnumbered sub-rules** hidden inside
  rules 14, 20, 34, 41, 42, 43, 44, 45 = **79 actual directives**, plus a
  ~330-word copy-paste block that restates most of them a second time.
  Rules per section: §1 Character 7 · §2 Structure 7 (+5 sub) · §3 Camera
  6 (+3 sub) · §4 Skin/light 5 · §5 Performance 12 (+5 sub) · §6 Audio 7
  (+5 sub) · §7 Workflow 6 (+4 sub) · §8 Avoid 4 · §9 Verification 3.
- Clean copy: **73 bolded rule bullets** + a 15-item "Mistakes" list that
  restates the same rules inverted + the same copy-paste block. It is not
  a summary; it is a second full copy of the recipe in different words.
- prompts/templates.md alone contains **8 competing template systems**
  (masonmosen 6-part, liangdabiao 7-part, dichenxiang Mode A/B,
  realyoking per-clip, apimodels Master/Clip, museaigen T1–T7,
  imaginevid, aprilwu1988) plus a chooser table and a conflicts section —
  i.e. the file itself admits an agent must choose between systems.
- workflows/ (17,649 words) re-derive the same rules a third time.
- sources/ (78,781 words, 55% of the repo) is raw extraction. Nothing in
  it is a rule; all of it reads like rules to an agent that loads it.

An agent handed this repo loads README + clean copy + whatever it greps =
the same instruction 3–4 times in different wordings, plus contradictions
(§3 below). A generator handed a prompt built from all 79 directives gets
a 600+ word brief where the script — the one thing that must survive — is
a minority of the tokens.

## 2. Duplicates (same rule, multiple wordings/sections)

Within README alone:

1. **Exact script in quotes** — rule 41 AND its sub-bullet "Paste the
   exact script in quotes" AND LOCKS in rule 14's block skeleton.
2. **Accent/pace/close mic** — rule 42 AND its sub-bullet AND rule 29
   (speed) AND rule 43 (speech-rate).
3. **Ban captions/music** — rule 44 AND its sub-bullet AND rule 50
   (captions only if asked) AND rule 40 (music hierarchy).
4. **Prompt section order** — rule 8 (9-step order) AND rule 9 (template)
   AND rule 14 sub-bullet (10-block skeleton FORMAT→…→AVOID). Three
   different orders for the same thing.
5. **Eye contact** — rule 30 (eyes dart, never locked) AND rule 34
   sub-bullet (eye contact only on landing lines).
6. **Imperfections/real skin** — rule 15 (phone flaws), 18 (nothing
   perfect), 21 (real skin named), 22 (preserve don't invent), and the
   intro. Five statements of one idea.
7. **Reference owns face** — rule 1, rule 4 (anchors verbatim), rule 22
   (text–image conflict), closing "where sources disagreed" paragraph.
8. **Segment + verify + regenerate one variable** — rules 7, 49, 55, 57
   all say verify-by-frames / redo only the drifted segment.
9. **Room sound named** — rule 39, rule 40, rule 34's Billel sub-bullet
   ("list 3–4 room sounds").
10. **Worn/specific details, alive background** — rule 18, rule 21
    (chipped polish), rule 34 Billel sub-bullet, rule 35 (micro-life).
11. **Word budget / timing** — rule 43 + 3 sub-bullets (80 words/30s,
    timing from word count, final 2s quiet) restate one budgeting rule
    four ways.
12. **Copy-paste block** duplicates rules 15, 18, 21, 26–31, 34, 38, 39,
    44, 51 in prose — a second recipe inside the recipe.

Across files: every README rule also exists in the clean copy (73 bullets),
again in workflows/ (character-consistency §16 "Consolidated rules" is a
fourth copy), and again inside sources/. The "Mistakes that make it look
AI" list is the same set negated. Nothing is stated once.

## 3. Contradictions an agent must choose between

1. **Handheld vs locked camera.** Rule 15: "handheld where it fits… arm
   visible, shake/drift." Rule 20 sub: "Lock the camera… propped, no
   zooms." Copy-paste block: handheld + "cut every 2–3 seconds." Three
   defaults; Sanjib's own 7 rules say locked. An agent picks at random.
2. **Scene already unfolding / start mid-sentence vs neutral resting
   frame.** Rule 19 + rule 34 sub ("start mid-sentence, finish
   mid-word") vs rule 20 sub ("start from a neutral resting frame… no
   mid-word cold open"). Direct opposites, both stated as rules.
3. **Every shot has a camera move (rule 17) vs locked camera, no
   reframing (rule 20 sub) vs hard jump cuts (rule 20 sub).** Rule 17
   also demands adjacent segments change shot size; rule 47 demands
   segment 2 inherit camera direction/speed from segment 1.
4. **Leave nothing open (rule 14) vs don't over-direct / leave natural
   gaps (same rule) vs choreograph silences and looks (rule 34 emotion
   sub-bullet).** No boundary given for which applies where.
5. **No silent mime beats (rule 34 sub) vs final 2 seconds quiet (rule
   43 sub) vs wordless last seconds for listener reaction (rule 37) vs
   silent reaction format (rule 45 sub).** The exceptions exist but are
   scattered; an agent reads the ban first.
6. **Positive-first, few exclusions (rule 12) vs long avoid list (rule
   51) vs negative-first debugging (rule 54) vs "ban captions/music
   outright" (rule 44).** negative-prompts.md §1 literally lists "eight
   positions" on this.
7. **Music: hierarchy dialogue > music > ambience, continuous across
   cuts (rule 40) vs ban music outright (rule 44).** Rule 40 is
   soundtrack thinking in a no-music recipe.
8. **Describe skin imperfections in text (rule 21: pores, blemishes,
   crooked teeth) vs never invent imperfections not in the reference
   (rule 22) vs never describe the face in text (rule 1).** Rule 21 as
   written causes exactly the drift rules 1+22 warn about.
9. **One light source fully derived, catchlight mechanics (rule 23) vs
   concrete palette named every prompt (rule 18) vs face slightly
   darker than background (Ori, in sources).** Over-specification that
   fights the reference image's own light.
10. **~10s per generation sweet spot (rule 46) vs whole script in one
    take / length = original rounded up (rule 45 sub) vs 5–10 shots per
    30s jump cuts (rule 20 sub).** Three length strategies.
11. **Character sheet: headshot+three-view (rule 2) vs 8-angle sheet
    (rule 45 sub) vs identity-only + one fixed outfit (rule 14 skeleton)
    vs outfit sheet.** Sheet spec changes by section.
12. **Fillers/imperfect speech mandatory (rule 28) vs exact script in
    quotes, nothing added (rules 41, 14 LOCKS).** If the script has no
    "um", rule 28 tells the generator to add some — breaking exactness.
    (In practice: fillers belong IN the script Sanjib approves, or not
    at all. The recipe never says this.)

## 4. Vague / illogical / unproven — cut candidates

Each: rule — why it doesn't help or actively hurts.

- **Rule 16 composition geometry** (face 60% of frame, eyes upper third,
  diagonal) — portrait-photography rules; real UGC framing is whatever
  the arm/prop gives. Fighting for geometry = staged look.
- **Rule 23 catchlight/light-patch optics** — sub-pixel physics the
  generator cannot execute from text; pure token waste, dilutes script.
- **Rule 25 hair/clothing physics** — same; model does this or doesn't,
  prose won't change it.
- **Rule 32 blink mechanics** (lid crease, lower iris first) — same.
  Keep only "uneven blinking" if anything; even that is marginal.
- **Rule 33 lag chain** — real phenomenon, but as prompt text it's
  unexecutable detail; "gaze leads, head follows" (rule 30) covers it.
- **Rule 35 secondary micro-life list** — breathing/flyaways happen by
  default in current models; listing them adds noise.
- **Rule 37 story beats** (withheld reveal, shared micro-problem) —
  scriptwriting advice, not realism prompting; Sanjib supplies concepts.
- **Rule 40 sound hierarchy + music continuity** — contradicts no-music
  rule; cut entirely.
- **Rule 5 safe turn geometry** — plausible, never validated in Sanjib's
  results (his creators are near-frontal talking heads); keep one line
  max in archive, not core.
- **Rule 6 cast/background people** — his format is one woman, nobody
  else; dead weight for his use. (Off-camera voice line is the useful
  fragment.)
- **Rule 13 on-screen text spec** — his rule is NO generated text;
  specifying how to render text invites it.
- **Rule 24 lighting vocabulary list** — "one named light source, which
  side" (in skeleton) is enough; the vocabulary catalogue is filler.
- **Rule 52 dynamic avoid-list assembly / rule 54 negative-first
  debugging** — process meta-rules about the avoid list; one short
  fixed avoid line outperforms bespoke assembly.
- **Rule 36 "2–3 shots per generation"** — conflicts with jump-cut
  format that worked; arbitrary number.
- **"Include the phrase 'not an ad'" (rule 14 sub)** — unproven magic
  phrase; harmless but it's folklore, not proven. Demote to optional.
- **Emotion-arc two-beats / place completes the thought (rule 34 sub)**
  — directing theory for narrative clips; his format is confession/
  rating/swap talking heads. Vague enough that an agent invents staging.
- **Six proven formats (rule 45 sub)** — format menu, not realism rules;
  belongs in a concepts doc if anywhere, not the recipe agents load.
- **Cloning workflow detail (rule 45 sub: 2fps review, log hands/face)**
  — a real workflow but a niche one; archive, load only when cloning.
- **templates.md 8 systems + chooser + conflicts (20,547 words)** — the
  single biggest confusion source. One skeleton survives (below).
- **example-prompts.md 45 examples (11,458 words)** — mostly cinematic/
  POV/fashion formats Sanjib doesn't make; agents copy their polish.
- **negative-prompts.md 8 philosophies (8,104 words)** — replaces one
  avoid line with a debate.
- **workflows/ verification case-card logging, ffprobe, RMS acceptance**
  — engineering ceremony; frame-check + transcribe + regenerate is the
  proven loop.

## 5. The proven core (validated by Sanjib's own results)

Evidence: FACELOVE 15s "super realistic" (exact prompt, iPhone front
camera, imperfections, timed beats). MenoQueen v1 rejected "fully AI /
too perfect" → v2 rebuilt with imperfections, handheld/propped mix,
distance-matched audio, room noise, native British voice. 9pm swap
praised "too realistic" (full recipe: reference-owned face, segment+
merge, distance audio pulled ~7dB at table). Husband + mum reels
selected (character lock, exact script, two segments, quiet final 2s,
exactly-two-chocolates count lock). Rating reel flaw = necklace appeared
(anchor/count discipline matters). Thermostat plan kept same locks.

Keep, stated once each (~24 rules):

**Identity**
1. Reference image owns the face; text never describes facial features.
2. Character sheet (same person, outfit worn in video) + ordinary
   description, never "beautiful/model"; prompt enhancer off.
3. One image, one job; declare what each reference controls / ignore
   sheet backdrop and extra views.
4. Non-face anchors (outfit, hair, room, light, voice) repeated verbatim
   every segment; name droppable details (accessories) explicitly.
5. Count objects ("exactly two squares"); one close-up reference per
   small product detail; product described like to a friend; state what
   in the reference must NOT appear.

**Camera & room**
6. iPhone front camera; propped/locked for talking head, handheld only
   where she'd actually hold it; no zooms either way.
7. Imperfect framing, phone grain/compression, autofocus hunting once,
   deep focus (background blur = AI tell), ordinary exposure.
8. Lived-in room, specific worn details, background alive, nothing
   styled/symmetrical; one named light source, which side of face.
9. Start from neutral resting frame; scene feels already unfolding;
   end mid-life / quiet hold, never posed. (Resolves contradiction 2:
   resting frame + already-unfolding room, no mid-word cold open unless
   format is confession.)
10. Pick ONE format per video and state it: locked one-take OR hard jump
    cuts at exact timestamps with framing change per cut.

**Performance**
11. Reaction/confession, not demo; nobody performs for camera;
    oversharing-with-a-friend tone.
12. Exact script in quotes, spoken once, in order, nothing added;
    fillers only if written into the approved script.
13. Tie every gesture to a spoken line; no silent mime beats in spoken
    videos (intentionally-silent format is the one exception, stated).
14. Eye contact on landing lines only; eyes to product/room/screen
    otherwise; one free hand, one simple hand action per shot.
15. Voice inflection, imperfect speech as scripted, eye darts,
    micro-expressions with a physical cause, fidgeting.
16. Real skin as in the reference (pores, lines, redness, flyaways) —
    preserve, never invent; no beauty filter/smoothing/AI glow.

**Audio**
17. Accent + pace (fast, slightly rushed default) + close phone mic,
    stated together every prompt.
18. Distance = volume, per scene; level-match in edit.
19. 3–4 named room sounds under dialogue; never studio-clean; silence
    reads synthetic.
20. No captions, no music, no on-screen text — stated every prompt.
21. Word budget ~80 words/30s; timing from word count; final 2 seconds
    quiet as cushion.

**Build & verify**
22. Whole script + timed beats first; per-segment prompts self-contained,
    never "same as above"; one action per line.
23. Over ~10s: segments chained from previous last frame + sheet
    re-attached + anchors restated; check frames vs reference before
    merging; regenerate only the drifted segment, one variable changed.
24. Short failure-specific avoid line (face drift, extra fingers,
    lip-sync mismatch, second product/person, visible phone) — fixed,
    not assembled per video. Never touch camera/sound sentences when
    adapting a proven prompt.
25. Verify before delivery: duration/dimensions, audio present,
    transcribe vs script, seam frames; report what couldn't be verified.

Plus ONE prompt skeleton (the 10-block FORMAT→CHARACTER→PRODUCT→SETTING→
LIGHT→SHOTS→HUMAN DETAILS→AUDIO→LOCKS→AVOID, which is what the selected
reels were actually briefed with) and ONE short copy-paste block (~150
words, trimmed from current ~330). Delete rules 8/9 orders.

## 6. Proposed final structure (decisive)

**README.md — the only file an agent loads by default.**
Target: **~1,800 words, 25 rules**, sections:
1. Core idea (3 lines: imperfections, physical facts not adjectives)
2. The 25 rules above, grouped Identity / Camera & room / Performance /
   Audio / Build & verify — each rule ≤2 lines, stated once
3. Prompt skeleton (10 blocks, one line each)
4. Copy-paste block (trimmed)
5. Archive pointer (3 lines: what's in archive/, "do not load unless
   Sanjib asks for that specific thing")

**your_files/realism-recipe.md — DELETE as a separate copy.** One source
of truth. If Sanjib wants a clean local copy, generate it from README at
prune time and mark it "copy of README, do not edit separately" — or
better, just link the README. Two copies is how drift started.

**sources/ → rename archive/sources/, keep, clearly fenced.** It is the
evidence base and Sanjib asked for exhaustive extraction; deleting it
destroys work he valued. But: add `archive/README.md` stating "raw
extraction, NOT rules, do not load by default, load one file only when
asked about that source." Remove the 14-file index from the main README
(that index invites loading). Same for the 4 X-post extractions
(Ori/Meet/Arcads/Manu/Yann/Billel) — archive; their proven fragments are
already in the 25 rules.

**prompts/ → archive/prompts/, all three files, no exceptions.**
templates.md's 8 systems are the confusion engine; the one surviving
skeleton lives in README. negative-prompts and example-prompts likewise.
Nothing in prompts/ is needed to brief a video once the 25 rules +
skeleton exist.

**workflows/ → archive/workflows/.** Their proven content (chain
segments, frame check, transcribe) is rules 23+25. The rest is ceremony.

**Keep / cut / merge summary:**
- KEEP in README: 25 rules (§5), 10-block skeleton, trimmed copy-paste.
- MERGE: rules 8+9+14-skeleton → skeleton only; 15+20-sub camera →
  rule 6; 19+20-sub opening → rule 9; 21+22 skin → rule 16; 41+41-sub+
  LOCKS → rule 12; 42+42-sub+29 → rule 17; 43+subs → rule 21; 44+50 →
  rule 20; 7+49+55+57 → rules 23+25; 18+34-Billel worn/alive → rule 8;
  39+40 → rule 19 (music hierarchy deleted).
- CUT from README entirely (archive only): rules 5, 6, 13, 16, 17, 23,
  24, 25, 32, 33, 35, 37, 40, 45-subs (formats/cloning/silent-reaction
  detail — silent-reaction keeps ONE line in rule 13's exception),
  52, 54, emotion-arc sub-bullet, "not an ad" as mandatory phrase.
- DELETE: your_files/realism-recipe.md as independent copy; README's
  14-source index; "Mistakes" inverted list (duplication).
- ARCHIVE (move, don't delete): sources/ (14), prompts/ (3),
  workflows/ (3) → archive/ with do-not-load-by-default fence.

Result: agent loads 1,800 words / 25 rules / 1 skeleton instead of
144,543 words / 79+ directives / 8 template systems. Generator briefs
shrink from ~600 words of accumulated directives to skeleton + script,
where the script is again the biggest thing in the prompt.

**Open choice for Sanjib:** archive-with-fence (recommended — preserves
the exhaustive work, removes it from the load path) vs hard-delete
archive. And whether the 4 new X posts (25 Dec) get extracted into
archive only, with fragments promoted to the 25 rules only after a video
proves them.
