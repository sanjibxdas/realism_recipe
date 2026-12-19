# Realism Recipe

**Everything needed to make AI UGC video look like a real person filmed it** — 57 realism rules, every useful technique extracted from 8 GitHub repos on Muse Video prompting, 45 curated example prompts, merged negative-prompt lists, every prompt template, and the full workflows for character consistency, segmenting, and verification. Built for Muse Video 2 portrait/UGC work: no face drift, no waxy skin, no studio polish — imperfections everywhere, phone-camera realism, audio that follows distance.

## What's in this repo

- **This README** — the final 57-rule Realism Recipe, with the copy-paste prompt block. Start here.
- **[sources/](sources/)** — one exhaustive extraction per source repo: every useful technique, template, parameter, and workflow, translated where the original is in Chinese, with attribution and license notes.
  - [apimodels/muse-video-prompts](sources/apimodels-muse-video-prompts.md) — 205 real prompts from X creators, reference-sheet format, phone-flaw spec
  - [museaigen/awesome-muse-prompts](sources/museaigen-awesome-muse-prompts.md) — selfie vlog, POV, fashion close-up prompt gallery
  - [imagineVid/Awesome-muse-video-prompts-and-skills](sources/imaginevid-awesome-muse-video-prompts-and-skills.md) — verified cases, shot template, iterate-one-variable method
  - [aprilwu1988/muse-video-prompts-plus](sources/aprilwu1988-muse-video-prompts-plus.md) — 366 prompts with negative lists, e-commerce/talking-head sales
  - [masonmosen/muse-video-prompt-skill](sources/masonmosen-muse-video-prompt-skill.md) — six-part template, segment stitching, frame verification
  - [liangdabiao/realistic-portrait-video](sources/liangdabiao-realistic-portrait-video.md) — reference owns the face, blink mechanics, lag chain, failure taxonomy
  - [dichenxiang/muse-video-prompt](sources/dichenxiang-muse-video-prompt.md) — Muse Video 2 director workflow, reference tags, seam engineering
  - [realyoking/Better-Muse-Video-Generate-Skill](sources/realyoking-better-muse-video-generate-skill.md) — character sheets, whole-script-first, mandatory end check
  - [Ori Silver — hyper realistic AI UGC ads](sources/orisilver-hyper-realistic-ugc-ads.md) — remake a winning ad from one text prompt, 7-part order, timing from word count
  - [Meet Shukla — clone any UGC video](sources/meetshukla-clone-any-ugc-video.md) — timestamped transcript, one action per line, ~80 words per 30s, two quiet seconds
  - [Arcads AI — 6 UGC ad formats](sources/arcads-muse2-ugc-formats.md) — 1000+ generations tested, block skeleton with LOCKS, hard jump cuts, six proven formats
  - [Manu Zürcher — ultra-realistic AI UGC for free](sources/manu-zurcher-ultra-realistic-ugc-free.md) — 8-angle identity sheet, source video as motion reference, silent reaction format, sound added in post
  - [YannHmd — framing, emotion, reference, timings](sources/yannhmd-realism-framing-emotion-reference-timings.md) — human friction over spectacle, emotion in two beats, place completes the thought, interview framing
  - [Billel — AI realism full guide](sources/billelxyz-ai-realism-full-guide.md) — nobody performs, capture a reaction not a demo, operator flaws, worn details, 10-block structure, one close-up per small detail
- **[prompts/](prompts/)** — merged across all repos:
  - [templates.md](prompts/templates.md) — every prompt template in fill-in-the-blank form, with a chooser table
  - [negative-prompts.md](prompts/negative-prompts.md) — merged avoid lists by failure type, ready-to-paste blocks
  - [example-prompts.md](prompts/example-prompts.md) — 45 curated examples by format, with why each works
- **[workflows/](workflows/)** — merged across all repos:
  - [character-consistency.md](workflows/character-consistency.md) — keeping the same face across every segment
  - [segmenting-and-stitching.md](workflows/segmenting-and-stitching.md) — building longer videos without seams or drift
  - [verification-checklists.md](workflows/verification-checklists.md) — frame and audio checks before delivery

---

For UGC videos that should feel filmed in real life, not generated.
Built from your FACELOVE prompt and your corrections (17 Dec 2026),
ZED's (@zedmadeit) realism post, half's (@half_of_snow) 8 GitHub
repos — all read in full — and gokaygokay's (@gokayfem)
"Meta Muse Video 2 Prompt Guide for Realism" (18 Dec 2026).

The core idea: people don't need perfection, they need it to feel real.
If every scene looks perfect, it reads as AI. Imperfections everywhere.
And the failure has a name: adjective-only prompts ("beautiful,
cinematic, premium") force the model to fill gaps with training-set
averages. The average *is* the AI look. Physical facts beat adjectives.

---

## 1. Character consistency — the face must not drift

1. **The reference image owns her face; prompt text owns only her
   actions, camera, and sound.** Never describe facial features in
   text — when text and image conflict, text wins and the face
   becomes someone else's. One identity-lock sentence is enough:
   same face as the reference, proportions unchanged, no drift, no
   beautification.
2. **Character sheet beats a single photo.** Headshot on the left,
   three-view outfit sheet (front/side/back) on the right, or a
   front/side/back/three-quarter sheet. Add a face close-up asset so
   push-ins don't drift. Written character info (outfit item by item,
   hairstyle, accessories, voice profile) sits *beside* the sheet,
   never baked into the image — generated text garbles.
3. **One image, one job.** Character, scene, and prop references are
   separate assets. A scene reference must contain no people, or that
   person becomes the subject. Declare what each reference controls
   (face only / outfit only / environment) on first mention, and
   declare the scene image as the environment or it gets rendered as
   a poster inside the scene.
4. **Repeat non-face anchors verbatim in every segment** — outfit,
   hairstyle structure, accessories, setting, voice profile, style
   anchor. Rewriting them is the #1 cause of drift. Name the droppable
   details explicitly: glasses, earrings, badges, nail colour,
   patterns. Generators drop accessories first.
5. **Safe turn geometry.** Turn toward the side the nose already
   points in the reference, revealing more of the already-visible
   cheek. Never rotate to expose the unphotographed half-face — the
   model invents a default face. Near-frontal = 3–5° micro-turns,
   ending back near the opening angle. Say "frame left/right," never
   "her left/right."
6. **Keep the cast small.** One featured character; background people
   get mundane business (looking at phones, holding bags) and are
   told never to look at camera. A crowd can't share one reference
   face.
7. **Honesty rule.** No prompt guarantees face-lock. Verify by frames
   (section 9); redo only the drifted segment.

## 2. Prompt structure

8. **Fixed section order, every time:** format lock (aspect, duration,
   resolution) → subject + reference roles → scene → light → camera →
   timed beats → style/texture → sound → avoid list. First 20–30
   words pin the subject. Key constraints up front, restated at their
   timeline stage and at the end.
9. **Template:** `[duration + aspect]. [subject] [visible action] in
   [setting]. Camera: [framing + move]. Beats: [timed actions].
   Audio: [dialogue + foley + ambience]. Preserve: [identity /
   product / layout]. Avoid: [failure modes].`
10. **Timed beats, written per segment** — never one long timeline
    axis (the model compresses it). Second-by-second for dialogue
    beats, sub-second micro-beats for body movement. Each segment
    prompt is self-contained; never write "same as above."
11. **Physical facts, not adjectives.** Don't write "she's gentle";
    write the blink as eyelid mechanics. Observable motion: blocking,
    momentum, object interaction, physical consequence. Beats, not
    synopsis.
12. **Positive-first wording.** Describe what to see; naming an
    unwanted object can summon it. Keep exclusions few and
    failure-specific (section 8).
13. **No production notes in the prompt** ("add title in post" gets
    drawn into frame or spoken). On-screen text: exact wording in
    quotes + surface + layout + "already printed, unchanged during
    camera move."
14. **Leave nothing important open** — the generator improvises
    whatever you don't specify: exact dialogue, language, continuity
    anchors, framing, what must not happen. But don't over-direct
    performance either: leave small natural gaps (a glance away, a
    pause). Fully choreographed reads staged.
    - **Write directions for a real person filming themselves, not an
      ad brief.** The closer the prompt sounds to an ordinary TikTok,
      the closer the output. Include the phrase "not an ad"
      deliberately. The model is literal: vague prompt, vague video.
    - **Describe the product like to a friend who has never seen it:**
      colour, size compared to a familiar object, material, pointable
      parts, words printed on it. Anything with cables, ports, stands,
      or print needs every part named — small product details are
      what the model changes first.
    - **Use the block skeleton, same order every prompt:** FORMAT →
      CHARACTER (identity-only reference, one fixed outfit) → PRODUCT
      (exact reference, size, colours, label, how held/worn) →
      SETTING → LIGHT (one source, which side of the face) → SHOTS
      (time, framing, one action, one quoted line) → HUMAN DETAILS
      (where eyes go off lens) → AUDIO → LOCKS (same person, outfit,
      room, light; one product, same size; lines once, in order,
      exactly as written, nothing added) → AVOID.
    - **Count objects so counts hold:** "only ever ONE shoe", "exactly
      two patches", "one bottle and ONE cap" — even when the
      reference photo shows the product twice. State what the
      reference shows that must not appear: studio background, second
      copy, backdrop colour.
    - **Describe which part moves vs stays still,** and write the
      product's state at every step with its own time window — wet,
      setting, peeling, done. "She applies it" forces the model to
      guess.

## 3. Camera and room

15. **iPhone 17 Pro front camera, handheld where it fits.** Slight
    shake, drift, tilt, imperfect off-center framing, the arm holding
    the phone visible at the frame edge, gestures only with the free
    hand. Autofocus hunting once or twice, focus breathing, phone
    grain, noise-reduction smear, platform compression. Front-camera
    quality, never cinematic. Ban HDR, studio retouching, perfectly
    sharp faces, gimbal float, digital zoom.
16. **Composition geometry:** face ~60% of frame height, eyes on the
    upper third, head near the top edge, body/hand diagonal across
    frame, close-perspective distortion left as-is.
17. **Every shot has a camera move** — size, angle, movement, speed,
    start→end framing; one move per shot; static is a choice, banned
    moves listed. Adjacent segments change shot size (medium → close
    → pull back). End on a described move + stable final frame.
18. **Nothing perfect:** real, lived-in room, clutter where a real
    person would leave it, nothing styled or symmetrical. Concrete
    colour palette and lighting setup named in every prompt.
19. **Scene already unfolding.** Recording starts mid-moment, not at
    a clean beginning; conversation continues past the end of the
    clip. Spare seconds belong to location noise and hand movement,
    not more dialogue. Let the camera be late sometimes — a delayed
    pan or tilt-down reveal feels found, not directed.
20. **One-take protection:** a long continuous shot needs explicit
    "one continuous shot, no cuts" or the model inserts jump cuts.
    Conversely, name hard cuts as hard cuts and place them on beats.
    - **Start from a neutral resting frame:** she begins settled and
      still in frame — natural resting expression, hands down — and
      the action grows out of that frame. No mid-gesture, mid-word
      cold open unless the scene is meant to feel caught mid-moment.
    - **Lock the camera for talking-head shots:** phone propped and
      fixed, no zooms, no push-ins, no reframing mid-line. Movement
      comes from her, not the camera. Handheld is for scenes where
      she would actually hold the phone; a locked propped phone is
      what makes a sit-down talk feel real.
    - **Or hard jump cuts at exact timestamps** — 5–10 shots per 30s,
      framing, distance, and angle clearly changing each cut,
      continuous within shots. Pick locked one-take or jump cuts and
      state it; never drift between them. Deep focus, ordinary
      exposure, slightly wide lens: background as sharp as the face,
      because background blur is an AI tell in UGC.

## 4. Skin, texture, light

21. **Real skin, named:** visible pores, fine lines, blemishes,
    T-zone shine, cheekbone/nose/forehead highlights, lip lines,
    slight redness around nostrils, shallow under-eye shadows,
    flyaway hairs, imperfect makeup, chipped nail polish, crooked
    teeth. No beauty filter, no skin smoothing, no soft focus, no
    AI glow.
22. **Preserve, don't invent.** Keep the reference's actual texture
    and marks; never add pores/moles/freckles the photo doesn't have
    — text–image conflict is drift. Real moles locked by position,
    size, darkness. Imperfections must match the reference.
23. **One light source, fully derived.** Not "soft window light" but
    its optical result on forehead, nose bridge, near cheek, under
    chin, neck. The light patch is fixed in space — it deforms as
    she breathes and moves, it doesn't travel with her. Catchlight
    moves across the iris as the eye turns and is covered by the lid
    on blink. Exposure and colour temperature stable throughout;
    subject and background share one light — no separate face fill.
24. **Specific lighting vocabulary,** never vague "cinematic": soft
    window, overcast, golden hour, harsh noon, mixed-temperature
    practicals. Dark scenes need a reference keyframe or the model
    auto-brightens them.
25. **Hair and clothing physics:** strands lag and slide, hair
    shadows keep noise, wrinkles obey gravity, fabric sheen flows
    with breath.

## 5. Performance — how she talks and moves

26. **Tone:** never generic "happy girl" presenting. Conversational,
    friend-to-friend, slightly nervous-excited, whispering "debrief"
    energy — oversharing with her closest friend, not performing
    an ad.
27. **Voice inflection:** flat delivery gives it away. Pitch rises at
    questions, volume drops for asides, speed picks up with
    excitement, slows for the punchline. Brief laughs, pauses,
    breathing, lip smacks, sighs.
28. **Imperfect speech:** fillers — "um", "like", "wait", "okay so",
    "right" — self-interruptions, restarting mid-sentence, unfinished
    thoughts, talking over a laugh. Answers can arrive in two parts.
29. **Speed:** a real person filming casually talks fast and a little
    rushed, not enunciating every word — unless the format is a
    slower sit-down talk.
30. **Eyes:** darts, glancing away mid-thought, widening for emphasis,
    looking away and back while multitasking. Never locked on the
    lens the whole time. Gaze moves first; face and shoulders follow.
31. **Face:** micro-expressions — raised eyebrows, lip bites, eye
    rolls, nose scrunches, half-smiles, squinting while thinking.
    **Motivate the expression:** dust, heat, and hat shadow earn a
    squint; an expression with a physical cause reads real, one
    without reads performed.
32. **Blink mechanics:** upper lid does the work, lower lid barely
    meets it; crease flattens on close, refolds on open; reopening
    reveals lower iris first. Blink intervals deliberately uneven —
    metronome blinking is a puppet tell. Mixed short, half, and slow
    blinks. Cutting mid-blink-recovery makes it feel clipped from
    longer real footage.
33. **Lag chain:** eyes lead → head follows a beat later → hair and
    accessories lag behind that → settle with residual motion.
    Simultaneous movement = puppet. Same lag on the way back.
34. **Hands and body:** touching hair and face, adjusting clothing,
    fidgeting, leaning in and out, head tilts, shoulder shrugs,
    gestures drifting out of frame. Hands never cover the face.
    - **Tie every gesture to a spoken line:** each hand movement,
      nod, or lean lands on a specific word or phrase she is saying.
      Gestures with no line attached read as mime.
    - **No silent mime beats:** never direct a beat where she acts
      without speaking — nodding, pointing, reacting in silence.
      Muse drops lines around silent beats and the dialogue comes
      back with gaps. If she moves, she is talking; if she pauses,
      it is a breath inside a line, not a separate silent beat.
    - **Eye contact only on landing lines.** Eyes go to the product,
      room, mirror, her own screen image; return to lens when the
      line lands. No sustained eye contact. One hand holds the
      phone, so one free hand and one simple hand action per shot.
      Start mid-sentence, finish mid-word; never a posed ending.
      Off-camera voices — partner yards away, parent one floor up —
      heard, never seen.
    - **Emotion arc, precise and physical:** one exact physical
      emotion per timed segment — breathless, trembling smile, voice
      breaking — never a vague "happy". Reveal emotion in two beats
      and let the viewer feel the tipping point where it turns; that
      moment, not the tears, reads true. Give every feeling a
      concrete reason to react and let the place complete the
      thought: a look at the blocks behind the stadium, a glance at
      someone blurred in the background. Timings stop emotion
      smearing across the whole clip; choreographed silences and
      looks live in the gaps. Realism is human friction — hesitation,
      embarrassment, ambient noise, a conversation that began before
      recording — not spectacle.
    - **Nobody performs for the camera.** Capture a reaction, not a
      demo: someone who was there films an unguarded moment for
      their own camera roll, and the subject sells nothing. The
      camera has an operator with named flaws — framing a beat late,
      one misjudged zoom, autofocus hunting once — not generic
      shake. Details specific and worn (pilling sweater, chipped
      polish, yesterday's mascara): new and clean looks fake, worn
      looks real. Leave the background alive, list 3–4 room sounds,
      two voices with hesitations and a line starting on the tail
      of a laugh, unfinished lines, end on a spontaneous gesture,
      stop mid-life. When adapting a proven prompt, change place,
      character, product, and lines — never the camera and sound
      sentences; they are what make it real.
35. **Secondary micro-life:** breathing at collarbone/neckline,
    flyaways drifting, earring sway, fabric sheen — only 2–4 items
    that actually exist in the reference, so still seconds aren't
    "a blinking photograph."
36. **Slow, single action arc; gradual verbs.** Too many or too fast
    actions is the top fake tell. One or two actions per segment,
    two or three shots per generation.
37. **Story beats that feel real:** a shared micro-problem both
    people work on, a withheld reveal, a delayed answer, the
    location finishing the thought, saving the last seconds
    wordless for the listener's reaction. Mundane confession beats
    big drama.

## 6. Audio logic

38. **Distance = volume.** How far she is from the camera is how loud
    she is. Close selfie = close, present voice, breathing near the
    mic. Across the table = quieter, more room around the voice.
    Level-match in the edit if a take comes back wrong.
39. **Real room sound:** room tone, background noise, phone-mic
    quality, slight echo, fridge hum, chair, mug, kettle, brush on
    skin — specific ambient noises named per scene, never
    studio-clean. Ambient bed always under dialogue; silence reads
    synthetic.
40. **Sound as prose, not a list:** sounds attach to visible physical
    contacts; ambience recedes under dialogue and returns after;
    pauses are filled with a specific sound. Hierarchy: dialogue >
    music > ambience. Music continuous across cuts, never restarting
    per shot; for talking realism, none or faint.
41. **Dialogue discipline:** each line written once, in quotes, at
    the moment of speaking, bound to speaker + tone + lip-sync.
    Writing it twice = spoken twice. Writing only effects = silent
    video. Dialogue only in shot sizes where the mouth is visible.
    - **Paste the exact script in quotes:** the full script goes into
      the prompt word for word inside quotation marks, never
      paraphrased, summarized, or described as "she talks about…".
      What is in quotes is what gets spoken.
42. **Language + accent declared every time** — native British,
    casual — in the header and per segment. Voice profile (age,
    pitch, timbre, accent, speed, energy, speech habits) repeated
    verbatim; emotion may change, identity may not.
    - **Specify accent, pace, and close phone mic together:** every
      prompt states the accent, the speaking pace (fast and slightly
      rushed, or slow sit-down), and that the voice is recorded
      close on the phone microphone — present, intimate, room noise
      underneath, never distant or studio-clean.
43. **Speech-rate budgeting:** the line must fit its window (~2–3s
    per short line) or cut the line rather than cram. Short simple
    lines, one idea each; respelling guides for names and hard
    words; pauses marked in the line; one speaker per beat.
    - **Word budget: ~80 English words per 30 seconds.** 83 words in
      30s had room; the same 83 squeezed into 26s ran ~1.4s late;
      130 words in 30s lost the final line entirely. Speech drifts
      late cumulatively — budget for it. Other languages work but
      need fewer words than English, and non-English scripts are
      typed manually, never speech-to-text.
    - **Timing derived from word count, not guessed:** when remaking
      a real video, give each line the same share of total time as
      its share of total words (line seconds = total seconds × line
      words ÷ total words), preserving the speaker's pace — a fast
      talker ~4.5 words/sec, a slower one ~3.7. Actions then land at
      the same seconds as the original.
    - **Final 2 seconds quiet:** end every talking video with two
      wordless seconds of continuing action. This is a cushion, not a
      mime beat — if the model runs late, the last line lands in
      silence instead of being cut off.
44. **Silence guards:** write "no speech" / "no music" explicitly
    when unwanted, or the model may add them. No captions, no
    subtitles, no on-screen text unless the brief asks.
    - **Ban captions and music outright:** every prompt ends with no
      captions, no subtitles, no on-screen text, no music, no
      background score. Stated every time, never assumed — the model
      adds them back the moment they go unmentioned.

## 7. Workflow — building longer videos

45. **Whole script first:** timed shot list for the entire video
    before generating anything; beat durations sum to runtime;
    half a second of breathing room at part boundaries.
    - **Cloning a real video:** transcribe every word with the second
      each line begins; review at 2 frames per second and log hands
      and face per line; one action per line taken from the original.
      Keep the transcript shape and timing, swap in a new person,
      room, and product — any winning ad becomes a template. Never
      clone the original creator's face. Length = the real video's
      length rounded up, so the whole thing fits one take.
    - **Six proven UGC formats:** guilty confession (make the product
      the problem; sincere shame never sounds like selling); bathroom
      demo (product state at every step, one propped take); stress
      test (hardest honest proof in the first 3 seconds, product
      named after, stakes raised, one complaint at the end);
      half-clean shot (before and after in one frame, understood
      before speech); bad morning (one true small downside said
      aloud makes the good line believable); friend films you (full
      outfit, both hands free, reason to look away — for anything
      worn or carried).
    - **Silent reaction recreation (motion reference):** for a
      no-dialogue reaction video, upload the character sheet as
      identity reference and the source video as motion reference,
      roles assigned explicitly; recreate its exact expressions,
      gestures, head and body movement, camera movement, and timing
      with your character, same duration, one continuous shot,
      vertical 9:16. State the negatives absolutely: zero text, zero
      captions, zero speaking, zero audio — and remove the source's
      text overlays. Add hook, demo, and trending sound in the edit,
      never in the generation. Pick the reaction (surprise,
      laughter, crying) to fit the product first, then find a source
      you may reuse. The no-silent-mime rule protects spoken lines;
      it does not apply when the whole video is intentionally
      silent. An 8-angle iPhone-style identity sheet makes the
      reusable creator stronger.
46. **Length strategy:** ~10s per generation is the quality sweet
    spot. Over ~10s, build in short segments — but never generate
    independent segments with no shared constraint; that's what
    fractures face, light, and ambience at the seams.
47. **Chain, don't restart:** each next segment continues from the
    previous segment's last frame (step back to a clean frame if
    mid-blink or blurred) with the character sheet re-attached and
    the full continuity anchors restated. Never continue by pure
    text-to-video — it reinvents the person and the place. Each
    segment opens declaring its place in the whole ("segment 2 of
    4, continuing same person, scene, light, texture") and covers
    only its own beats.
48. **Seam engineering:** first ~2s of a segment inherit camera and
    subject direction, speed, and action phase. Trim duplicated
    seam frames; normalize resolution/fps/audio; crossfade ambience
    so room tone doesn't jump at cuts.
49. **Check before building on:** verify each segment before
    generating the next; regenerate failures immediately, changing
    one variable per retry. A correction becomes a permanent anchor
    repeated in all later prompts.
50. **Captions only if asked,** burned in post from approved lines —
    never trust generated text.

## 8. Avoid list — failure-specific, never generic

51. **Name the failures, tailored per scene:** face swap or drift,
    hairstyle change, missing accessory, extra fingers, background
    people looking at camera, deformed background faces, flicker,
    watermark, iris texture jumping, floating pores, mole
    relocating, light switching sides, arm holding phone
    disappearing. Generic "low quality, blurry" is useless.
52. **Dynamic assembly:** the avoid list mirrors the positive locks
    one-to-one and is built from what's actually in the reference —
    no mole in the photo, delete "mole moves," keep "new mole
    appears."
53. **Never ban performance:** avoid the failure (lip-sync mismatch,
    teeth through lips), not the action (mouth opening, expression).
54. **Negative-first debugging:** when a generation fails, add the
    observed failure to the avoid list and rerun before rewriting
    the positive prompt.

## 9. Verification — before anything is delivered

55. **Frame check:** extract frames from start/middle/end of every
    segment plus both sides of every seam; compare side by side
    with the reference — same face, hair, outfit, accessories, place,
    light position, shot size actually changed, props present,
    camera move as scripted. Close-up segments checked hardest for
    face swap.
56. **Audio check:** transcribe the generated speech and confirm the
    script word for word; check loudness follows camera distance;
    a track existing is not a track being continuous. Sound level
    varies wildly between generations — one take can come back ~15 dB
    quieter than another — so level the audio before posting. Expect
    small word swaps and unrequested additions; the voice is the
    weakest link and gives AI away before the picture does.
57. **Failure = regenerate that segment,** one variable changed.
    Never deliver with an apology. Report what couldn't be verified.

---

## Copy-paste prompt block

```text
Vertical 9:16 UGC video, [duration] seconds, filmed on an iPhone 17 Pro
front camera, handheld, native audio, fast paced with a cut or angle
change every 2 to 3 seconds. The scene is already unfolding as
recording starts and continues past the end. Real lived-in room,
cluttered and imperfect, nothing styled or symmetrical, soft natural
window daylight from the side, no studio light, one light source with
stable exposure. Real skin texture with visible pores, fine lines,
blemishes, T-zone shine and flyaway hairs, imperfect makeup, no
beauty filter, no skin smoothing, no AI glow. Slight phone grain and
compression, autofocus hunting once or twice, imperfect off-center
handheld framing with slight shake and drift, arm holding the phone
visible at the frame edge.

She is the same woman as the reference image, face and proportions
unchanged, no drift, no beautification. She talks like she's
oversharing with her closest friend, not presenting: conversational,
slightly nervous-excited, whisper-debrief energy. Natural casual
native British voice, talking fast and a little rushed, with fillers
like "um", "like", "wait", "okay so", self-interruptions and
unfinished thoughts. Voice inflection varies: pitch rises at
questions, volume drops for asides, brief laughs, breaths, lip
smacks and sighs. Eyes dart and glance away mid-thought, gaze leads
and head follows, uneven natural blinking, micro-expressions
throughout — raised eyebrows, lip bites, half-smiles. Hands touch
hair and face, fidget, lean in and out, gestures drifting out of
frame. Slow single action arc, gradual movements, breathing visible.

Audio follows distance: close to camera means close and present with
breathing near the mic, farther away means quieter with more room
sound. Real room noise underneath — room tone, fridge hum, small
everyday sounds attached to visible actions — phone-microphone
quality, slight echo, never studio-clean. Dialogue lip-synced, each
line spoken once. No music. No captions, no subtitles, no on-screen
text.

Avoid: face drift or swap, hairstyle change, missing accessories,
extra fingers, plastic or waxy skin, beauty filter, studio lighting,
gimbal-smooth camera, HDR, flicker, watermark, lip-sync mismatch.
```

## Sources

- Sanjib's FACELOVE prompt + corrections, 17 Dec 2026
- ZED (@zedmadeit), X post, 18 Dec 2026
- half (@half_of_snow), X post + 8 GitHub repos, read in full:
  apimodels/muse-video-prompts, museaigen/awesome-muse-prompts,
  imagineVid/Awesome-muse-video-prompts-and-skills,
  aprilwu1988/muse-video-prompts-plus,
  masonmosen/muse-video-prompt-skill,
  liangdabiao/realistic-portrait-video,
  dichenxiang/muse-video-prompt,
  realyoking/Better-Muse-Video-Generate-Skill
- gokaygokay (@gokayfem), "Meta Muse Video 2 Prompt Guide for
  Realism," X Article, 17 Dec 2026

Where sources disagreed, this recipe picks a side: reference owns the
face (text never describes features) while non-face anchors repeat
verbatim; segments are chained from the previous last frame with
shared constraints rather than generated independently; avoid lists
stay short and failure-specific under positive-first wording.

## How to use it

Send the script, the product photos, and the scene list — Muze applies
this recipe by default, so you don't have to re-explain realism each
time. If a cut still looks too perfect, say which scene, and the
recipe gets updated with what we learn.
