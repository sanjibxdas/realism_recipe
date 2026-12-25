# Verification checklists — checking before, during and after generation

Merged from eight source extractions. Prose is paraphrased; checklist items and load-bearing fragments are quoted. Every technique carries a source tag; resolve tags here:

| Tag | Repo |
|---|---|
| [apimodels] | https://github.com/apimodels/muse-video-prompts |
| [museaigen] | https://github.com/museaigen/awesome-muse-prompts |
| [imagineVid] | https://github.com/imagineVid/Awesome-muse-video-prompts-and-skills |
| [aprilwu1988] | https://github.com/aprilwu1988/muse-video-prompts-plus |
| [masonmosen] | https://github.com/masonmosen/muse-video-prompt-skill |
| [liangdabiao] | https://github.com/liangdabiao/realistic-portrait-video |
| [dichenxiang] | https://github.com/dichenxiang/muse-video-prompt |
| [realyoking] | https://github.com/realyoking/Better-Muse-Video-Generate-Skill |

Governing principle, stated independently by four repos: never deliver on vibes, never call an unviewed clip "fine," and never report a layer you didn't check as checked. [realyoking][masonmosen][liangdabiao][dichenxiang]

## 1. Frame extraction methods

- **Evenly-spaced midpoint frames** [masonmosen]: helper reads duration via ffprobe, computes timestamps at the centres of n equal slices (`t = dur * (i + 0.5) / n`, avoiding first/last frame), extracts one PNG per timestamp with ffmpeg. Usage: `extract_frames.py <video> [n=4] [out_prefix]`. Local ffprobe/ffmpeg only, no network/credentials; the skill works without the script — manual extraction per template is equivalent.
- **Start/middle/end frames** [realyoking]: check-frames script probes duration, extracts start = 0.1s, middle = duration/2, end = duration − 0.1s as PNGs, echoing path and timestamp. Run per part, plus boundary frames, to build the side-by-side set. Last-frame script for chaining: timestamp = duration − offset (default 0.1s; larger offset steps back from a mid-blink/blurred final frame).
- **Segment-midpoint grid** [liangdabiao]: at least 5 frames at segment midpoints, extracted as a tiled grid (frame-index select, scale, tile 5x1) for one-glance consistency comparison.
- **Decoded-index extraction for seams** [dichenxiang]: decode and count actual frames; extract true last frame N as lossless PNG; back off N-1, N-2 from the same decoded count (example ffmpeg `select=eq(n\,COUNT-2)`); record source, count, three indices, dimensions, fps, timestamps. Never estimate indices from nominal duration × fps. Extractor refuses to overwrite existing output. Lossless PNG only — JPEG artefacts fake shadow changes.
- **Full-frame scan for reverse-engineering** [dichenxiang]: decode in presentation order into a new empty directory (never overwriting input), save every frame thumbnail + timestamp + numbered batched contact sheets + manifest. The script organises material; it does not recognise subjects/shots/actions. View all contact sheets in order for a full-video claim; opening a few sheets ≠ frame-by-frame viewing. Small text/fast action/uncertain detail ⇒ pull the single frame, or extract original-resolution local spans frame by frame. Timestamps are presentation timestamps (may start non-zero, repeat, or gap).
- **Screenshot/frame-check at splice** [apimodels]: creator workflow notes specify frame-checking the splice point before delivery and deshaking each segment separately before splicing/re-encoding.

Common rules: extraction assists observation, it is not observation — unwatched footage is "to observe," never analysed-by-claim [dichenxiang]; stills only partially reveal motion continuity (action frame-skips, blade deformation), so final judgment includes watching the film [masonmosen]; deliver the finished film file itself, not a frame collage in its place [liangdabiao].

## 2. Which frames to check: start/mid/end + seam frames

- **Per part:** start / middle / end frames of every part, viewed side by side against the reference photo. [realyoking] Per segment: 3 extracted frames, check whether character/clothing/setting "ate" (absorbed/landed) the prompt. [masonmosen]
- **At junctions:** frames at ±1s around every segment junction and at every key beat point — check face change, clothing jump, scene break. [masonmosen] Part-boundary frames included in the start/mid/end set. [realyoking]
- **Across internal segments:** at least 5 frames at segment midpoints; confirm same face, hairstyle/costume, background/light position; check shot size actually changed per segment (written extreme close-up must extract as extreme close-up — no change = prompt not executed); check key props/events actually appeared. [liangdabiao]
- **Seam pair:** new segment's frame 0 side-by-side against the previous segment's true last frame, itemised (composition/aspect; camera position/orientation/displacement; vanishing point/horizon; light direction/colour temperature; exposure/highlight position; shadow hardness/colour cast; ground wetness/reflection; weather/atmosphere density; identity/costume/hair; prop contact/hand position; subject position/frame share; motion direction/speed trend; allowed-change items in bounds). Every row pass / drift / unjudged with concrete basis; drift stated with magnitude ("colour temperature ~300K cooler," "vanishing point right ~2% of frame width," "grip slid from lower third of handle to mid-shaft"). Coordinate-free verdicts ("basically consistent," "joins well overall," "no visible difference") are rejected. Plus three things no single frame shows: first 1–2s acceleration follows the previous trend; audio seam has no click/pop or ambience cliff; bilingual anchor descriptions point to the same state. Only all-pass earns "anchor passed item by item." [dichenxiang]
- **Loop pair:** first frame vs last frame side by side — same character, place, framing, pose. [realyoking]
- **Batch gate:** generate shots 1–2 first, check face/outfit drift side by side, only then batch the rest; regenerate only the drifted shot. [apimodels]

## 3. End check A/B/C

[realyoking]'s mandatory end check, run against script and continuity bible before delivering (and per-part during chaining). Quoted items:

**A. Is the character the same person throughout?**
- Same face as the reference in every part — not a similar stranger, not aged up/down.
- Glasses/accessories still on in every frame; hairstyle unchanged.
- Same outfit, same colours, no costume change between parts — unless user asked for outfit changes, in which case each intended change happened as scripted and identity stayed the same.
- Same body build/height relative to others; protagonist stays in frame where the script puts them.
- No face morphing mid-clip, no extra limbs/fingers, no duplicate of the protagonist.

**B. Is the place correct and consistent?**
- Location matches the script (the right street/room/city feel — not a generic substitute).
- Same background across parts: buildings, signs, props, furniture don't swap or vanish — unless user asked for place changes, in which case each new place is the one scripted.
- Time of day and lighting consistent; no day→night jumps unless scripted.
- Signage/text in the background is not garbled gibberish in focus; wrong-language signs flagged.
- Camera movement matches the script (push-in actually pushes in; no random drifting/zooming).

**C. Script compliance**
- Each beat happened in its time window; dialogue lines present, in the right language, pronunciation acceptable (transcribe audio if possible).
- Voice consistency: each character sounds like the same person in every part; different characters don't share one voice.
- Captions match approved lines and timing if requested; none added if not. Merged duration/resolution/aspect correct.
- Loop case: first vs last frame side by side.

Verdict rules [realyoking]: any A or B failure = that part is regenerated (one variable fixed) before merging/delivering; never deliver a changed-character or wrong-place part with only an apology. Report plainly (character same ✓ / place correct ✓) plus anything unverifiable. Label AI-generated. Name remaining flaws specifically and offer the one fix for each.

[masonmosen]'s parallel form: frame-check conclusion = what landed from the prompt / what drifted / hypothesized cause of drift; explicit list of items needing user final check (audio, lip-sync, motion detail), no vagueness. Formal review verdicts: ready / post_fix / regenerate_segment / reject, with minimal rework pinpointed to timestamps. [liangdabiao]'s acceptance order adds: don't just look at the first frame; check the face especially in push-in segments for face-swap; do not redo on your own — explain problem and redo plan, wait for confirmation.

## 4. Five-frame + audio RMS acceptance

[liangdabiao]'s finished-film acceptance, in order:

1. Extract at least 5 frames (segment midpoints); confirm same face, hairstyle/costume, background/light position.
2. Check shot size actually changed per segment.
3. Check key props/events appeared in extracted frames.
4. Check the audio track: `volumedetect` or per-segment RMS energy distribution; dialogue segments should show clear peaks; written contact sounds should appear at the corresponding seconds. Audio present ≠ audio continuous.
5. Check the face, especially push-in segments.
6. Do not redo on your own; explain and wait for confirmation.

His measured example: per-segment RMS showed a crisp peak at 4–5s (cup striking stone), a clear dialogue peak at 10–12s, ambient base elsewhere — dialogue not swallowed, contact sound at its written second. Tooling notes: per-segment RMS locates "which second the dialogue is in" better than volumedetect; if `/dev/null` is unsupported use `-f null -` or export WAV and measure RMS per segment. The earlier failure this guards against: three clips each with native audio, ambient jumping at joins, verified only as "audio exists, wasn't stripped" — existence checked, continuity not. [liangdabiao] [dichenxiang] adds: audio listened to independently or analysed with available tools; unheard/unrecognisable/untranscribable = unknown, never guess score/dialogue from picture. [apimodels]: generated audio can be very quiet (~-50 LUFS); normalise to about -16 LUFS in post.

## 5. Transcription verification of dialogue

- Transcribe the audio if a tool allows; compare against the approved exact lines, language and accent. [realyoking]
- Pronunciation check is part of end check C: lines present, right language, pronunciation acceptable. Mispronounced key line = regenerate that part with a simpler line / stronger pronunciation guide, not a shrug. [realyoking]
- Dialogue-heavy long generations: watch back and check every line; second-half decay/garbling triggers pause-cut + extension repair. [dichenxiang]
- If transcription/hearing is impossible, flag honestly that pronunciation/voice is unverified and ask the user to listen to that one thing; never claim it correct unverified. [realyoking][masonmosen] The agent cannot hear audio — lines, accent, ambience are user-final-check items, listed explicitly at delivery. [masonmosen]
- Speech-budget pre-check prevents most failures: every line finishable inside its own segment (segment seconds ÷ 3.5 ≥ characters + 1 for slow Chinese recitation; ~2–3s per short line generally). [liangdabiao][realyoking][aprilwu1988]

## 6. ffprobe checks

- Before stitching: ffprobe width/height per segment; identical dimensions required, otherwise transcode to unify first — don't stitch yet. [masonmosen]
- After stitching: ffprobe the full film's stream duration to confirm total length. [masonmosen]
- General stream inventory [liangdabiao][dichenxiang]: width/height/frame rate/frame count/duration/size, audio-stream presence; rotation and variable fps judged by actual decoding + presentation timestamps, not container claims.
- Seam arithmetic from actual data: decoded frame count and timestamps govern duration, especially variable fps; different dimensions at a seam ⇒ check output settings first, never silently scale and call it identical. [dichenxiang]
- Merged-file check: duration/resolution/aspect correct against the brief. [realyoking]

## 7. Case-card logging

[masonmosen]: every experiment becomes a case card — prompt points / process (when relevant) / result / lesson — indexed by date | case | type | key lesson. The case library is the skill's core asset: "sediment new cases first, talk about optimizing the template after." Cards record lessons learned, not only successes; the mahjong card's corrected verdict (snapshot does not lock faces; three segments, different people) replaced the earlier misjudgment on the record. Short loop discipline: write → generate → verify, every round shippable; each round's delivery = video file + frame-check conclusions + items awaiting user final check.

[imagineVid]'s evidence standard is the publication-grade version: a case is only publishable as a bundle — complete shot brief + canonical creator source + original attribution + direct playable video + input mode + explicit model evidence + one primary workflow; still-image-only evidence rejected; provenance labelled (verbatim / completed-from-thread / source-backed reconstruction), reconstructed language never presented as verbatim; popularity is not evidence. Keep the source's dialogue, timing, camera, audio, subject-count and continuity constraints exactly; dedupe by media URL + prompt. [dichenxiang]: record metrics + human observation together; version anchors (editing creates a new node/version, old one traceable); separate observation from inference in review reports, unconfirmable items marked "to confirm." [liangdabiao]: archive version for humans (header with arc, dialogue table, check record, last-frame description) kept separate from the pure prompt body fed to the model.

## 8. Fix loop

- **One variable per retry** [realyoking][imagineVid][dichenxiang]: change one variable (glasses, dialogue, framing), keep everything else locked, so a fix doesn't break what worked and cause stays attributable. [imagineVid] generalises: start with one action and one camera idea; add constraints only against a visible need; change one variable at a time between generations. [dichenxiang] seam failure order: (1) constraint text first — anchor written as fixed value while actually changing, drifted item missing, scope too wide/narrow, fast change pinned; (2) reference-frame weight/selection — swap frame, down-weight, remove conflicting frame; (3) model/parameters last — seed, steps, duration, resolution, strengths, one class at a time with a control kept; (4) still failing ⇒ change the storyboard — ~0.5s near-still before the seam, convert to hard cut, or hand to post — with user agreement, no silent downgrade. Re-run verification after each fix and record what changed.
- **Negative-first debugging** [aprilwu1988]: README method — if something goes wrong, look at the negative prompt first; add the failure point to the negatives and re-run before rewriting the positive prompt. The per-entry fix recipes show the fuller method, five moves: (1) reframe to hide the failure (blank side, profile, medium shot, fingertips out of frame, face close-up under 1–2s); (2) simplify the action (slow half a beat, split the turn/line, lines ≤8 characters, segment-and-splice speech); (3) lock the variable (white balance/exposure/Kelvin, tape marks, repeat outfit description at every shot head, one number on screen checked twice); (4) prove continuity with one continuous take; (5) change the light, not the subject (backlight for steam, dim/diffuse for glare). Caveats: some fixes are real-world shooting advice, useful as shot-design thinking, not prompt text; identical fix blocks degrade where translation stops.
  - **Conflict:** negative-first [aprilwu1988] vs positive-first wording [dichenxiang][imagineVid] (describe what should be seen; naming an unwanted object can summon it; few scoped exclusions) vs no negative section at all in story mode [liangdabiao]. **Resolution:** diagnose negative-first (name the failure precisely), fix in the layer that owns it — reframe/simplify/lock/relight are positive changes; add a negative only when the failure is a drift the lock already forbids, scoped to this film, and never banning the requested performance. In story-mode generations, write the persistent state into the timeline instead of a negative list.
- **Correction becomes permanent anchor** [realyoking]: a correction like "glasses removed in part 2" becomes a permanent anchor for the rest of that video — added to the continuity bible and repeated in every later prompt. [masonmosen]'s restrictions list is the same mechanism: accumulated scar tissue, anything that failed before explicitly listed. Don't defend a version the user has judged; acknowledge, fix, redeliver. [realyoking]
- **Regenerate scope:** faulty part/segment/shot only, chaining from its predecessor; never build on a broken part; never merge a failed part hoping nobody notices. [realyoking][masonmosen][apimodels] Cost gate where generation is paid: quote, explicit confirmation, then execute; problems explained with redo plan before spending. [liangdabiao]

## 9. [dichenxiang]'s 3-round review (pre-generation draft review)

After every detailed draft: ≥3 sequential rounds, each taking user needs + current full draft + (if any) video evidence, finding problems in concrete sentences/spans/subjects/shots, fixing directly, then next round on the revised draft. A round with no problems still gets checked; don't invent problems to fill quota. Round-3 edits affecting rounds 1–2 ⇒ recheck affected parts until no identifiable major conflict remains. User's explicit creative demands win. Review ≠ actual generation, effect guarantee, or independent expert review. Applies to text creation, reverse-engineering, and iterations.

**Round 1 — user intent, facts, director design.** Applicable sections concretely in body; single-shot not wrongly designed with edit cuts (production split at cap with continuous joins is necessary segmentation, not unauthorised cutting); style-transfer scope correct; unobserved reference content not written as fact. Priorities before detail, matching user demands, no false guarantees; each segment scoped to itself. Against the original request item by item: subjects/counts, relations, actions, place, era, style, aspect, duration, references, prohibitions — omissions, unauthorised substitutions, extra protagonists. Separate user requirements / design choices / verified facts. Per visual-core person/object, detail threshold met for shot size and authorisation; invisible-in-wide detail reconciled with camera or marked setting-only. Creativity serving topic vs generic handheld/backlight/"cinematic" for every scene. Structure/count/visibility rebuilt per key object; prohibitions at correct scope ("absent at opening, allowed later" ≠ "banned throughout").

**Round 2 — simulate the shoot in time and space.** Continuous joins depend on true decoded last frames, missing material labelled pending; seam camera/composition/light/perspective/character/prop consistent; direction/relative speed/action phase from actual last second; fixed vs moving camera lock scope sane. Deliverable inventory: total duration split into enough independent generation packages at the applicable cap, each with own first/last states, local timeline, neighbour join constraints; global time continuous and exact, local time from 0 matching global span. Opening/closing shot size/angle/share/end state written, not swapped. Per-shot trajectories start→process→end; left/right and person/prop relations continuous; action/contact/inertia plausible; counts/identity/costume/prop/light/background continuity. "Not yet entered" vs "never exists," "locally occluded" vs "missing part" not conflated. Each span's main action fits its duration; impossible independent events deleted/merged/split. Exact time = intent, no per-second obedience promise.

**Round 3 — model readability and delivery.** Abstract words → seeable/hearable picture; key actions get subject/direction/speed/relative position/result; ambiguous pronouns cleaned. Useless/contradictory demands deleted; overloaded camera moves/parameters/negative words spotted. Bilingual versions each complete/self-contained/one-copy, item-by-item parity (subjects, camera, action, timeline, colour, sound, text, limits), quoted copy verbatim. Sound/subtitles match needs and are internally consistent; settings not misrepresented as platform-supported; reference division and in-frame text demands non-contradictory; no invented reference features. Length checked (Chinese body 1400–1600 Han characters default; count with tooling if available; short ⇒ add relevant visible detail, over ⇒ remove repetition only). Adapted to confirmed model/mode; no unverified claims about language/timecode/negative-prompt/length advantages; other models' advice scoped to their models.

Worked-example method: brief "herder leading a yak, snow mountain behind," draft flaws flagged as (1) intent — one herder + one yak, no extra protagonist, cultural costume not guessed as fact; (2) time-space/physics — fixed-vs-following resolved, left/right unified, 2s mountain-crossing implausible, rope stays connected; (3) readability — "premium, shocking" replaced by visible composition/light/grass reaction, repeated device words and long bans deleted; recheck other spans for knock-on effects. Never claim unobserved conflicts found; don't universalise the example's errors. [dichenxiang]

## 10. Pre-generation checklists from the repos

**[realyoking] quick checklist before hitting generate (quoted):**
- [ ] Anything unclear that would change the result? Asked the user BEFORE generating, not guessed
- [ ] No character image provided? Asked if they want a character sheet (front/side/back + voice/outfit info) before generating
- [ ] Whole script written: every beat timed, every shot has camera movement (approved, unless "just make it")
- [ ] Exact dialogue written; short lines, pronunciation guides for names/hard words
- [ ] Voice profile per character written, repeated verbatim in every part
- [ ] Language + accent chosen for this video and named for every part
- [ ] Continuity bible written, repeated in every prompt; user-requested changes listed as intentional, not blocked
- [ ] Over 10s? Split into ~10s parts at beat boundaries; each next part = image-to-video (last frame) + text; merged into one file
- [ ] No generated text; captions ONLY if the user asked (then planned for burn-in)
- [ ] Natural look: lighting + style anchor written, slow single action arc, micro-life, ambient sound
- [ ] Avoid-list included
- [ ] Loop feasible? Asked the user if they want a loop ending (not assumed either way)
- [ ] Likeness/crowd limits stated honestly
- [ ] End check passed: same character in every part, place correct and consistent, camera movement as scripted

**[liangdabiao] Mode A/B pre-delivery self-check (7 items, quoted):**
1. Feature adjectives: avoided face-reshaping words like melon-seed face / high nose bridge / almond eyes?
2. Safe turn: follows nose-tip direction, no "her left/right" ambiguity?
3. No invention: mole, earring, hairpin, backlit flyaways, light patch — do they really exist in the first frame?
4. Integer-frame and irregular: time points on integer frames? Blink intervals varied? Short + shallow + slow-close present?
5. Physical lag chain: eyes first → head follows → hair tips/accessories last → residual settling?
6. Performance/consumption balance: lip movement, expression, finger amplitude fit the need?
7. Ready to use as-is: copyable body code block and negatives code block output?

**[liangdabiao] Mode C pre-generation write-check:** review it as someone else's draft; fix in body and re-export `.txt` immediately. Concision pass (delete terminology labels, repetition, empty words, dialogue second copies; reads like a film novel, not a construction sheet); arc in one sentence; every line finishable in its segment, written once at the speaking moment; blocking/distance/facing/empty space clear in plain words; actions have contact and pauses, no teleporting; prop states connect, segment openings carry over previous state; one shot size and one–two actions per segment, adjacent segments change shot size; closing has camera movement, stops on stable picture; sound one prose paragraph hung on physical contact, swelling/receding with speech, pauses occupied, anti-mute declaration present, no per-effect time points; purity — `cat` of the `.txt` starts from "Generate a…", no header, no repeated dialogue, no consistency section.

**[dichenxiang] prompt-writing checklist (distilled):** capability confirmed (first/last frame, character reference, multi-image, extension, audio, seed — unknown = "to confirm"); reference division declared with scope and exclusions; 3–5 headline observable constraints at prompt head with scope; per-object constraint table landed in the copyable prompt, not only an external checklist; positive observable target first, scoped exclusions only; no production notes inside the prompt; in-frame text exact/in quotes or absent; dialogue once, budgeted, silence/no-music guards where needed; segment timetable exact, local time from 0; bilingual parity; 3-round review done.

**[masonmosen] operating checks:** user-finalized prompt passed verbatim, no unauthorized rewriting; reference file exists, ASCII filename; face-lock limit stated before starting; after every generation, extract and actually look at frames before delivering; audio/lip-sync/motion items listed for user final check; case card written.

**[imagineVid] brief check:** duration+aspect first; subject-action-setting one sentence; Camera/Beats/Audio/Preserve/Avoid labelled; counts exact and redundant; continuity named; constraints added only against visible need; provenance honest.

**[aprilwu1988] entry check:** parameters first (aspect+duration); subject reference-locked with enumerated lock-list; beats by the second; negatives derived from this entry's failure modes; fix recipes considered before generation, not only after.

**[apimodels]/[museaigen] reference check:** each panel/reference job declared, fallback text demoted; identity binding repeated at each segment head; locked items enumerated and mirrored in Avoid list; audio policy global (ambient only vs beat music; VO/music in post where stated).

## 11. Delivery honesty

- Report the check result plainly: character same ✓ / place correct ✓, plus anything that could not be verified, asking the user to listen/watch that one thing; never claim unverified items correct. [realyoking][masonmosen]
- Label it AI-generated; never present generated video as real footage, even when the brief is "real footage feel." [realyoking]
- Name remaining flaws specifically (e.g. "the crowd kids don't share the reference face") and offer the one fix that would address it. [realyoking]
- State limits before starting, not after failing: likeness, crowd faces, duration cap, audio blind spots. [masonmosen][realyoking]
- Never claim frame-lock/binding/verification without real decoded frames and actual viewing; planning drafts stay labelled pending; drift reported with magnitudes, not "basically consistent." [dichenxiang]
- Identity checked ≠ consistency checked: report identity / space / time layers separately. [liangdabiao]
- Provenance honesty for prompts and cases: verbatim vs completed vs reconstruction labelled; popularity never substitutes for evidence; don't invent version numbers, APIs or availability. [imagineVid]
- Deliver the film file itself plus segment files; state final duration and part count; frame-check conclusions and user-final-check items accompany it. [realyoking][masonmosen][liangdabiao]
- Paid generation: quote → explicit confirmation → execute; show verbatim prompt + reference list + command on request; problems proposed, not self-redone. [liangdabiao]

## 12. Combined ready-to-use checklist

### Pre-generation
- [ ] Brief locked: duration/aspect/parts, protagonist, language+accent, captions yes/no (only if asked), loop yes/no (asked if feasible), tone; result-changing unknowns asked, not guessed [realyoking]
- [ ] Surface capability confirmed: cap, first/last frame, character reference, multi-image, extension, audio input, seed; unknown = "to confirm," fallback ready [dichenxiang]
- [ ] Honesty limits stated: face-lock regime, crowd, duration, audio blind spots [masonmosen][realyoking]
- [ ] Character sheet/assets ready or explicitly declined: one image one job, scene people-free, character i2i-derived, scope declared per reference incl. exclusions [liangdabiao][realyoking][dichenxiang]
- [ ] First frame inspected: purity (no UI/second face/watermark), safe-turn direction, real-asset inventory, zero-invention [liangdabiao]
- [ ] Whole script written: beats sum to total, 0.5s breathing room at boundaries, every shot has camera movement, end states clean [realyoking]
- [ ] Dialogue exact, once, at speaking moment, budgeted finishable per segment, pronunciation guides for names/places/punchline, silence/no-music guards where needed [dichenxiang][liangdabiao][realyoking]
- [ ] Anchors frozen verbatim: identity lock, outfit/accessories named, voice profile, style anchor, continuity bible; intentional changes listed separately [masonmosen][realyoking]
- [ ] No feature adjectives fighting a reference; no imported moles/coords/light; negatives mirror the lock, trimmed to the actual frame, never banning requested performance [liangdabiao]
- [ ] Segment plan: strategy by cap+dialogue, timetable exact, local time from 0, each segment self-contained declaration, chaining method chosen [dichenxiang][masonmosen]
- [ ] Draft reviewed: intent/facts → time-space simulation → model readability; bilingual parity if bilingual [dichenxiang]
- [ ] No production notes, generated text, or unrequested captions/logos inside the prompt [dichenxiang][realyoking]

### Per segment
- [ ] Previous part checked before generating this one; never build on a broken part [realyoking]
- [ ] Continuous join: true last frame decoded by index, N-2/N-1/N sampled lossless, difference table from observed values, stable/trend/variable split, seam anchor at prompt head [dichenxiang]
- [ ] Chaining input correct: extension (previous video + character sheet re-attached) or last-frame i2v (clean frame, pre-caption) or asset-locked single generation; snapshot never sole identity carrier [dichenxiang][realyoking][masonmosen]
- [ ] Prompt restates bible/voice verbatim; only what happens next; first ~2s inherit direction/speed/phase incl. deceleration [dichenxiang][realyoking]
- [ ] Generate; extract start/mid/end + boundary frames; compare side by side vs reference and vs previous true last frame, itemised with drift magnitudes [realyoking][dichenxiang]
- [ ] ffprobe dimensions/fps/duration/audio presence; audio peaks/RMS at written seconds; dialogue transcribed or flagged unverified [masonmosen][liangdabiao][realyoking]
- [ ] Failure: one variable per retry, fix in owning layer (text → reference weight → parameters → storyboard), correction becomes permanent anchor, re-verify, log case card [dichenxiang][realyoking][masonmosen]

### Final
- [ ] Merge: normalize format, trim only truly duplicated seam frames, rebuild timestamps, audio crossfade/continuous track, caption timing offset if captions requested [dichenxiang][realyoking]
- [ ] Whole-film frames: ≥5 segment midpoints + ±1s around every junction + key beats; shot-size changes and key props confirmed present [liangdabiao][masonmosen]
- [ ] End check A (same person: face, accessories on, outfit or scripted changes only, build, in frame, no morph/duplicate) [realyoking]
- [ ] End check B (correct consistent place: location, background, time/light, signage, camera movement as scripted) [realyoking]
- [ ] End check C (beats in windows, dialogue present/right language/pronunciation, voice consistency, captions correct-or-absent, merged duration/resolution/aspect; loop first-vs-last if applicable) [realyoking]
- [ ] Audio continuity checked, not just existence; every dialogue line checked on playback for long/dialogue generations [liangdabiao][dichenxiang]
- [ ] ffprobe final file: duration, dimensions, fps, audio stream [masonmosen]
- [ ] Delivery: film file + segments retained, duration/part count stated, check results reported plainly, unverifiable items listed for user final check, remaining flaws named with one fix each, labelled AI-generated [realyoking][masonmosen]
- [ ] Case card logged: prompt points, process, result, lesson — including failures and corrections [masonmosen][imagineVid]
