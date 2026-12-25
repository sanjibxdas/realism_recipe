# Realism Recipe — AI UGC video that looks like a real person filmed it

**This README is the only file to load.** It holds 25 proven rules, one
prompt skeleton, and one copy-paste block. Everything else in this repo
lives under `archive/` and is reference only — do not load it by default
(see the fence at the bottom).

Core idea: realism is imperfections with physical causes, not adjectives.
Describe what the phone, room, body, and voice actually do; never ask for
"cinematic", "beautiful", or "high quality". The script is the biggest
thing in the prompt — if the brief is longer than the script, cut the brief.

## Identity

1. The reference image owns the face. Prompt text never describes facial
   features; it describes only actions, clothing, props, and setting.
   Re-describing a face makes it drift into a different person.
2. Build a character sheet first: same person in several views, wearing
   the outfit worn in the video. Describe her ordinarily — moles, uneven
   brows, redness, exact nose and jaw — never "beautiful" or "model".
   Prompt enhancer off, so nothing beautifies the description.
3. One image, one job. State what each reference controls and what to
   ignore from it: ignore the sheet's plain backdrop and extra views so
   the scene doesn't inherit them or duplicate the person.
4. Repeat the non-face anchors word for word in every segment: outfit,
   hairstyle, room, light, voice. Name droppable details explicitly —
   "no necklace" — because unnamed accessories appear and vanish.
5. Count objects that must stay exact: "exactly two squares", "one mug".
   Give every small product detail its own close-up reference. Describe
   the product like to a friend — colour, size, material, printed words —
   and state what in the reference must NOT appear.

## Camera & room

6. iPhone front camera. Default: phone propped and locked for a talking
   head, no zooms. Handheld only in scenes where she would actually hold
   the phone, with slight shake and drift. This is the one camera rule;
   there is no second default.
7. Imperfect framing, phone grain and compression, autofocus hunting
   once where the camera would refocus, deep focus with the background as
   sharp as the face — background blur is an AI tell. Ordinary exposure,
   including auto-exposure shifting as she moves closer or further away.
8. Lived-in room: specific worn details (pilling sweater, chipped polish,
   used mugs, radiator under the window), background alive, nothing
   styled or symmetrical. One named light source, and which side of the
   face it hits. For a before/after demo, keep light and exposure
   identical on both sides so the comparison looks honest.
9. Start from a neutral resting frame, the scene already unfolding as if
   recording began mid-moment. End mid-life or on a quiet hold, never a
   posed finish. No mid-word cold open unless the format is a confession
   that starts mid-sentence on purpose.
10. Pick ONE format per video and state it plainly: one locked continuous
    take, OR hard jump cuts at exact timestamps with framing, distance,
    or angle clearly changing at every cut and locked within each shot.

## Performance

11. Capture a reaction or confession, not a demo. Nobody performs for the
    camera; the tone is oversharing with a close friend, and the product
    is discovered inside a moment, not presented to the lens.
12. Exact script in quotes, spoken once, in order, nothing added.
    Fillers and imperfect speech only if they are written into the
    approved script — the generator never invents lines or claims.
13. Tie every gesture to a spoken line; no silent mime beats in a spoken
    video, because silent beats make lines get dropped. The final two
    seconds quiet is a cushion for late speech, not mime. The one
    exception is an intentionally silent format: zero speaking, zero
    audio in generation, hook and sound added in the edit.
14. Eye contact on landing lines only. The rest of the time eyes go to
    the product, the room, or her own screen image. One free hand, one
    simple hand action per shot.
15. Voice inflection, eye darts, micro-expressions with a physical cause,
    hands and body fidgeting. React before speaking. Hair and clothing
    move with delayed settling after she moves. Direct one precise
    physical emotion per segment, not a vague mood.
16. Real skin exactly as in the reference — pores, fine lines, slight
    redness, flyaway hairs. Preserve imperfections; never invent new
    ones in text. No beauty filter, no skin smoothing, no AI glow.

## Audio

17. State accent, pace, and close phone mic together in every prompt:
    fast and slightly rushed by default. Voice imperfections tied to the
    physical situation — tired means slower, trailing endings, volume
    dropping on private words — one or two, never a stacked checklist.
18. Distance is volume, per scene: close and present in a selfie shot,
    quieter and roomier across a table, with phone-mic auto-gain and
    muffling as distance changes. Level-match segments in the edit; a
    quiet take reads as broken on a phone speaker.
19. Name 3–4 specific room sounds under the dialogue — radiator ticking,
    kettle clicking off, mug set down, TV through the wall. Never
    studio-clean; silence reads synthetic.
20. No captions, no music, no on-screen text in the generation — stated
    in every prompt, because the model adds them when they are merely
    unmentioned. Text and music belong to the edit, if anywhere.
21. Word budget: about 80 English words per 30 seconds, fewer in other
    languages. Derive each line's timestamp from its word count, and keep
    the final two seconds quiet so late speech lands instead of being cut.

## Build & verify

22. Write the whole script with timed beats first; one action per line,
    and one demonstrable detail drives the action. Each segment prompt is
    self-contained — never "same as above", because the generator does
    not see the other segments.
23. One length strategy: a single timed take when the script fits one
    room; over ~10 seconds or across rooms, split into segments chained
    from the previous segment's last frame, sheet re-attached, anchors
    restated. Check frames against the reference before merging;
    regenerate only the segment that drifted, one variable changed.
24. Positive-first wording with ONE short fixed avoid line: face drift,
    extra fingers, lip-sync mismatch, second product or person, visible
    phone. No bespoke avoid lists. When adapting a proven prompt, change
    only place, character, product, and lines — never touch its camera
    and sound sentences.
25. Verify before delivery: duration and dimensions, audio present (or
    absent in a silent format), re-transcribe and compare against the
    script word for word, inspect both sides of every seam for face
    consistency and captions. Report plainly what could not be verified.

## Prompt skeleton (the only one)

Write every brief in this block order, one short paragraph per block:

- **FORMAT** — vertical 9:16, duration, one take or jump cuts with
  timestamps, directions for a real person filming herself.
- **CHARACTER** — reference owns the face; outfit and hair anchors.
- **PRODUCT** — described like to a friend; exact count; close-up
  reference for small details.
- **SETTING** — specific room, lived-in clutter, traces of the moment.
- **LIGHT** — one named source, which side of the face.
- **SHOTS** — timed beats; exact script in quotes; one action per line;
  final two seconds quiet.
- **HUMAN DETAILS** — worn details, eye behaviour, fidgeting, reaction.
- **AUDIO** — accent, pace, close phone mic, distance per scene, 3–4
  named room sounds; no captions, no music.
- **LOCKS** — same person, outfit, room, light; lines once, in order.
- **AVOID** — the one short fixed line from rule 24.

## Copy-paste block

> Vertical 9:16, iPhone front camera, phone propped and locked, no zooms
> (handheld with slight shake only where she would hold it). Imperfect
> framing, phone grain, deep focus, ordinary exposure, autofocus hunting
> once. Lived-in room, worn specific details, background alive, nothing
> styled. Real skin as in the reference, no beauty filter. She overshares
> like with a close friend, nobody performs: eye contact on landing lines
> only, eye darts, micro-expressions, fidgeting, one simple hand action
> per shot, every gesture tied to a spoken line. Exact script in quotes,
> spoken once, nothing added. Native accent, fast slightly-rushed pace,
> close phone mic, volume matched to her distance from camera, named room
> sounds under the dialogue. No captions, no music, no on-screen text.
> Final two seconds quiet.

## Archive fence — do not load by default

`archive/` holds raw source extraction, old template systems, and old
workflows. None of it is rules, and loading it alongside this README
re-creates the confusion this prune removed. Load one archive file only
when Sanjib asks about that specific source or format; even then, the 25
rules above still govern. Label AI product video as AI wherever it is
posted.
