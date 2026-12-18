# Extraction: realyoking / Better-Muse-Video-Generate-Skill

> Exhaustive source extraction for later merging into a realism / directed-generation recipe.
> Prose is paraphrased; templates, formulas, tables, checklists, prompt wording, and exact
> example lines are quoted. Chinese (mostly Traditional Chinese / written Cantonese) is
> translated to English, with key fragments kept bilingual where exact wording matters.

## 1. What the repo is

- **Name / title:** "Better Muse Vid Gen" — skill name `better-muse-vid-gen`.
- **Link:** https://github.com/realyoking/Better-Muse-Video-Generate-Skill
  (author GitHub: https://github.com/Realyoking · X: https://x.com/realyoking · Web: https://realyoking.bond)
- **Author / version:** Realyoking, Version 1.0 / 1.0.0, dated 2026-12-12 (first release, per CHANGELOG).
  SKILL.md carries a credit instruction: if asked who made the skill, credit Realyoking with
  those links; do not claim it as your own or remove the credit when sharing/copying.
- **License:** MIT License, Copyright (c) 2026 Realyoking. Standard MIT terms: free use, copy,
  modify, merge, publish, distribute, sublicense and/or sell, provided the copyright and
  permission notices are included in all copies or substantial portions; provided "as is"
  without warranty; authors not liable for claims/damages.
- **Purpose in one line:** a Muse skill that makes AI video generation feel *directed, not
  random* — instead of letting the model improvise, the agent must plan the whole video first
  (full script, timing for every beat, camera movement 運鏡 for every shot), then generate,
  chain, merge, and check the result before delivering.
- **Trigger scope (front-matter description):** use for ANY AI video generation request in
  Muse — making, extending, merging, fixing or redoing a generated clip, especially with
  speaking characters, a real person's photo, dialogue in any language, captions, memes, or
  multi-part clips.
- **Install (per README):** clone into the Muse custom-skills folder, e.g.
  `git clone https://github.com/realyoking/Better-Muse-Video-Generate-Skill.git ~/workspace/custom-skills/better-muse-vid-gen`
  or unzip there. No build step; the `scripts/` helpers only need `ffmpeg` on PATH.
- **Usage (per README):** just ask Muse to make a video; the skill triggers on any AI video
  request and will (1) ask about anything unclear instead of guessing, (2) show the full
  script — timing + camera movement per shot — for approval, (3) generate, chain and merge
  the parts, (4) check character and place consistency before delivering.

### Structure

```
README.md                  — overview, install, usage, philosophy
SKILL.md                   — main workflow the AI follows (242 lines, ~27 KB; the bulk of the repo)
CHANGELOG.md               — 1.0.0 release notes (2026-12-12)
LICENSE                    — MIT
references/
  camera-moves.md          — 運鏡 vocabulary: shot sizes, angles, movements, prompt wording
  prompt-templates.md      — ready prompt shapes: base, vlog comedy, cinematic, meme, product
  pronunciation.md         — line writing, accent naming, Jyutping/pinyin guides, voice profiles
  natural-look.md          — Seedance-style lighting/style vocabulary, motion that reads real
examples/
  script-example.md        — full timed script with 運鏡 table (20s, 2 parts)
  character-sheet.md       — character sheet template （正/側/背 front/side/back + info)
scripts/                   — working ffmpeg helpers (bash, `set -euo pipefail`)
  extract-last-frame.sh    — last frame of a part, for image-to-video chaining
  merge-parts.sh           — merge parts into one file (normalises size/fps/audio)
  burn-captions.sh         — burn ASS captions (only if user asked for captions)
  check-frames.sh          — start/middle/end frames for the end check
```

SKILL.md's own file guide adds a loading rule: read the reference/example/script files when
the task needs them; don't load everything every time.

### Headline feature list (README, paraphrased)

1. **Whole script first** — exact dialogue (no "NPC talk"), timing per beat, camera movement
   per shot, shown for approval before generating.
2. **Character sheet** — if no reference image, ask first, then make front / side / back
   views plus voice, outfit and character info.
3. **Pronunciation & voice consistency** — short lines, language + accent named, pronunciation
   guides, same voice for a character in every part.
4. **Longer than 10 seconds** — build ~10s parts chained by image-to-video (last frame + text
   prompt) and merge them into one file.
5. **Continuity** — same character, same place, glasses stay on; unless the user wants
   changes (e.g. changing clothes), then follow the user, not the rules.
6. **Captions only if asked** — never added by default.
7. **Loop ending** — ask the user when a loop is feasible, never assume.
8. **Seedance-style natural look** — lighting + style anchors, slow continuous motion,
   micro-expressions, ambient sound.
9. **End check** — verify the character is the same person and the place is correct before
   delivering; anything unclear = ask, don't guess.

**Philosophy (README):** "User requests override every default. Rules are tools, not a cage —
apply them flexibly （靈活變通， *línghuó biàntōng*, 'adapt flexibly / be flexible and
resourceful')."

The CHANGELOG (1.0.0, 2026-12-12) lists the same feature set as the first release, adding the
bilingual labels: whole script first with camera movement （運鏡）; character sheet offer
（正面 / 側面 / 背面 front / side / back + voice, outfit, character info); pronunciation
direction and character voice consistency （聲音一致）; >10s via chained image-to-video parts
merged into one file; captions only on request; user requests override defaults, rules
applied flexibly （靈活變通）; loop ending asked, never assumed; Seedance-style natural look;
mandatory end check; unclear anything = ask immediately, never generate on a guess; pro
structure with `references/`, `examples/`, working ffmpeg `scripts/`.

## 2. Core principle: leave nothing important open

The skill's founding claim: **the generator improvises anything you leave open — so leave
nothing important open**: exact dialogue, language, continuity anchors, framing, and what
must NOT happen. Directed video = every consequential variable specified in advance; random
video = the model filling gaps. This principle recurs everywhere below: exact lines in
quotes, named language + accent, verbatim-repeated anchors, explicit avoid-lists, described
end states.

Two overriding meta-rules sit above every other rule:

### 2.1 The user's request overrides the skill's defaults — always

Every rule is a *default for when the user hasn't said*. If the user asks for something that
breaks a default, follow the user, not the skill. Worked examples given: character keeps
changing clothes every part → script the outfit changes as intentional beats, don't force the
same outfit; no captions / a language switch mid-video / a different place each part /
glasses off → do that. Never argue "the skill says keep it the same." The skill's job is to
execute the user's idea well, not to veto it. (Mechanically, user-wanted changes go on an
*intentional-changes list* — see §7 continuity bible.)

### 2.2 Be flexible （靈活變通） — rules are tools, not a cage

Don't recite rules; use judgment for *this* video. Examples: a silent visual gag doesn't need
a dialogue script; a 5-second clip doesn't need a six-part plan; a chaotic meme might want a
shaky camera and fast cuts, not smooth 運鏡. If following a rule literally would make the
video worse, slower, or against the spirit of what the user wants, adapt it — keep the intent
(directed, consistent where it matters, checked before delivery) and drop the letter. Only
flag the deviation if it changes something the user cares about; otherwise just make the
better call.

### 2.3 Unclear = ask immediately, never generate on a guess

Generation is the expensive step; a wrong guess wastes it and delivers the wrong video.
"Unclear" = anything that would change the result: who the character is, which place, what
they say, which language, how it ends, what a reference photo is meant to be, what a vague
instruction ("make it cooler") actually means to them. Ask **one clear question**, wait for
the answer, then generate. This is not asking about everything: small details that don't
change the outcome (exact background extras, minor props) are the agent's call （靈活變通） —
only stop for things that matter. The rule applies mid-way too: if a part comes out
ambiguous, or the next step depends on a choice only the user can make, stop and ask instead
of pushing ahead.

## 3. Step 1 — Lock the brief before generating

Pull these from the request; ask only for what is missing and would change the result, one
question at a time:

- **Format:** duration, aspect ratio (9:16 vertical for Shorts/Reels unless told otherwise),
  one clip or parts.
- **Protagonist:** who the main character is, reference photo if given, name.
- **Language:** spoken language for EVERY part. Cantonese is NOT a must — pick the language
  that fits this video (what the user asked for, the character, the meme, the audience).
  Friend videos are often Cantonese, but never force it. Whatever language is chosen, keep it
  consistent across all parts; never switch mid-video unless the script says so.
- **Captions:** ONLY if the user asked. Didn't ask = no captions; don't add them "to be
  helpful" (see §11).
- **Tone:** funny / meme / cinematic / real-footage feel. If it references a meme, trend or
  named thing, search for the referent first — never guess what it is.

Escape hatch: if the user says "just make it", pick sensible defaults and go; still write the
script first (§5), just don't stop for approval.

## 4. Character sheet （角色圖） — ask first if no character image was provided

角色圖 = "character image / character sheet". Before making the video, check: did the user
provide a character/reference image?

- **No image provided → proactively ask** (one quick question; can ride along with the script
  approval). Exact suggested wording, in written Cantonese: 「想唔想我整張角色圖先？」 —
  "Do you want me to make a character sheet first?" Don't just start generating a character
  out of thin air without offering. If the user already said "just make it" with no questions,
  use judgment （靈活變通）: a recurring/main character benefits from a sheet; a one-off
  background gag doesn't.
- **User says yes → make a character sheet for each main character:**
  - **Three views, same character:** front （正面）, side （側面）, back （背面）, full body,
    neutral pose, clean plain background, same outfit / hairstyle / accessories in all three
    views. This locks what the character looks like from every angle the camera might use.
  - **Character info written alongside** — in text with the sheet, *not* baked into the image
    (generated text garbles): name, age, personality, **voice profile** (§6, 聲音一致 voice
    consistency), **outfit details item by item with colours**, hairstyle,
    glasses/accessories, signature props, colour palette, speech habits/catchphrase.
  - **Show the sheet for approval**; fix the look now, before any video generation is spent
    on the wrong face.
  - **Then use it two ways:** the **front view, cropped clean**, as the image-to-video input
    for part 1; the **whole sheet** as the continuity reference for every part and for the end
    check (§12).
- **User says no → proceed** with a locked text description of the character (same info list,
  minus the image), repeated verbatim in every prompt.
- **Image already provided → don't ask**; use it as the reference. Only offer a sheet if the
  single image clearly won't cover the angles the script needs.

### Character sheet template (examples/character-sheet.md, quoted)

> Generate one image: front / side / back, full body, neutral pose, clean plain background,
> identical outfit and hairstyle in all views. Write the info below as text beside the image
> (not baked into it).

```markdown
## [Character name]
- **Age / build**:
- **Face / hairstyle**:
- **Glasses / accessories**: (state if always on)
- **Outfit** (item by item, with colours):
  - Top:
  - Bottom:
  - Shoes:
  - Extras:
- **Colour palette**:
- **Personality**:
- **Voice profile**: age, gender, pitch, timbre, accent, speed, energy
- **Speech habits / catchphrase**:
- **Signature props**:
- **Must never change**:
- **Intentional changes allowed** (only if user asked):
```

Template footer (quoted): "Approval: show sheet to user, fix look before generating video.
Use: front view cropped = image-to-video input for part 1; whole sheet = continuity
reference + end-check comparison."

Note the template's last two fields operationalise the meta-rules: "Must never change" feeds
the continuity bible / avoid-list; "Intentional changes allowed (only if user asked)" feeds
the intentional-changes list.

## 5. Step 2 — Whole script first: dialogue, timing AND camera movement （運鏡）

運鏡 (*yùnjìng*) = camera movement / camera work. Before generating ANYTHING, write the
complete shooting script for the whole video, start to finish. Never generate part 1 while
part 2 is still "we'll see". The script is a **timed shot list**; every beat gets a time
window, an action, exact dialogue, and a camera movement.

### Script table format (quoted from SKILL.md, with translations)

| Time | Shot / 運鏡 | Action | Dialogue (exact) | Sound |
|---|---|---|---|---|
| 0:00–0:03 | Selfie close-up, handheld, slight sway | Protagonist grins at camera, street behind | 「Yo！大家好，我而家喺印度！」 ("Yo! Hi everyone, I'm in India right now!") | Street noise |
| 0:03–0:06 | Slow push-in on face | He looks around, smile fades | 「聽講呢度啲人好熱情……咦？」 ("I heard the people here are really warm/enthusiastic…… huh?") | Noise gets louder |
| 0:06–0:10 | Whip pan to the side, then static wide | Kids rush in, surround his shoes | Kids:「擦鞋！擦鞋！」 ("Shoe shine! Shoe shine!") | Shouting |

### Script rules

- **Timing adds up.** Beat durations sum to the total runtime; each part (~10s) is a slice of
  the timeline, not a separate idea. **Leave 0.5s of breathing room at part boundaries** for
  clean chaining.
- **Dialogue fits its window.** Roughly **2–3 seconds per short line**. If a line needs more
  time than its beat allows, cut the line or extend the beat — never cram.
- **Never talk like an NPC.** Lines sound like a real person in that situation: reactions,
  interruptions, a punchline at the end. No filler narration, no explaining the scene out
  loud.
- **Every shot has 運鏡** (see §5.1).
- **Show the whole script for approval** when the user hasn't given exact lines — dialogue,
  timing and 運鏡 together, so they can fix the plan before any generation is spent. Generate
  only after they approve or tweak. ("Just make it" = still write it, skip the stop.)
- **Captions planned here too — only if the user asked for captions:** caption text = approved
  lines, word for word, timed to the same windows. No caption request = skip entirely.

### 5.1 Every-shot-has-a-camera-move rule

Specify for every shot:

- **Shot size:** close-up / medium / wide / selfie (full vocabulary in §5.2).
- **Angle:** eye-level / low / high / POV.
- **Movement:** static, push-in, pull-out, pan, tilt, tracking/follow, handheld sway, whip
  pan, slow orbit, dolly zoom.
- **Speed:** slow/fast (stated in words — see below).
- **Start→end framing:** e.g. "starts wide, ends on his face".

Constraints and intent:

- **One movement per shot.**
- **A static camera must be a choice, not a default.**
- **Movement must serve the beat:** push-in for tension/punchline, pull-out for reveal,
  handheld for vlog/found-footage, tracking for walking. (Camera reference adds: if movement
  doesn't add meaning, stay static; slow is natural, fast moves only for comedy/action
  beats; state speed in words: very slow / slow / steady / quick.)
- **End framing matters for chaining:** the end framing is the next part's starting image —
  end on a clean, sharp composition (camera-moves.md rule; ties into end-state description
  in the prompt formula, §8, and clean-frame selection, §10).

### 5.2 Camera vocabulary (references/camera-moves.md, quoted)

Header rule: "One movement per shot. Always state: shot size + angle + movement + speed +
start framing → end framing."

**Shot sizes**

- Extreme close-up — eyes / hands / object detail; tension, punchline
- Close-up — face; emotion, dialogue
- Medium close-up — chest up; conversation default
- Medium — waist up; action + expression together
- Wide — full body + place; establishing, reveals
- Selfie POV — arm's-length, slight sway; vlog, found-footage

**Angles**

- Eye-level — neutral, natural
- Low angle — subject powerful / heroic / funny-big
- High angle — subject small / vulnerable / cute
- Overhead — layout, food, falling, comedy
- Over-the-shoulder — conversation, looking at something
- POV — through the character's eyes

**Movements (with prompt wording)**

- Static / locked-off — "camera locked off, no movement" (a choice, not a default)
- Push-in / dolly-in — "slow push-in from medium to close-up" (tension, punchline)
- Pull-out / dolly-out — "slow pull-out revealing the whole street" (reveal)
- Pan left/right — "smooth pan right following him" (follow, reveal space)
- Tilt up/down — "tilt up from shoes to face" (introduce character)
- Tracking / follow — "camera tracks alongside her as she walks"
- Handheld — "handheld selfie, natural slight sway" (vlog, chaos, real feel)
- Whip pan — "fast whip pan to the kids" (comedy cut energy)
- Orbit / arc — "slow orbit 90 degrees around the subject" (hero moment)
- Dolly zoom — "dolly zoom, background stretches" (shock, realisation)
- Crane up/down — "camera rises above the crowd" (scale, ending)
- Zoom punch-in — "quick punch-in on his face" (meme reaction)

**Rules (quoted):** movement serves the beat, if it doesn't add meaning stay static; slow is
natural, fast moves only for comedy/action beats; state speed in words (very slow / slow /
steady / quick); the end framing is the next part's starting image — end on a clean, sharp
composition.

### 5.3 Full worked script example (examples/script-example.md)

Setup lines (quoted): "Example: whole script (20s, 2 parts, vertical 9:16). Character:
時因 (a name, roughly 'Si-yan') — glasses always on, school uniform, teenage boy,
medium-high bright voice, Hong Kong Cantonese, fast and cheerful. Place: busy India street,
tuk-tuks, Hindi signs, bright daylight. Captions: requested by user → burned in. Loop: asked
→ user said no."

| Time | Shot / 運鏡 | Action | Dialogue (exact) | Sound |
|---|---|---|---|---|
| 0:00–0:03 | Selfie close-up, handheld sway | Grins at camera, street behind | 「Yo！大家好，我而家喺印度！」 "Yo! Hi everyone, I'm in India right now!" | Street noise |
| 0:03–0:06 | Slow push-in on face | Looks around, smile fades | 「聽講呢度啲人好熱情……咦？」 "I heard the people here are really warm…… huh?" | Noise louder |
| 0:06–0:10 | Whip pan right, static wide | Kids rush in, surround his shoes | Kids:「擦鞋！擦鞋！」 "Shoe shine! Shoe shine!" | Shouting |
| 0:10–0:14 | Medium, slight handheld | He steps back, hands up | 「喂唔使啦，我對鞋新買㗎！」 "Hey, no need — my shoes are brand new!" | Brushes scrubbing |
| 0:14–0:17 | Push-in on kids' hands out | Kids demand money | Kids:「擦完啦！一百蚊，俾錢！」 "Done shining! A hundred dollars, pay up!" | Coins, shouting |
| 0:17–0:20 | Close-up, static | Deadpan into camera | 「……真係好熱情。」 "……Really *so* warm." (deadpan punchline, callback to line 2) | Noise fades |

Production note (quoted): "Part 1 = 0:00–0:10, Part 2 = 0:10–0:20 (image-to-video from part 1
last frame + text). Merge, burn captions, end check: same face/glasses/uniform, same street,
voice consistent."

Observations the example demonstrates: beats of 3–4s; one short line per beat (crowd lines =
2–4 repeated words or one short demand); a setup→escalation→deadpan-callback structure; every
row has a distinct, motivated camera move; part boundary falls at a beat boundary (0:10, end
of the kids-rush-in beat), not mid-line; captions and loop decisions recorded in the header.

## 6. Pronunciation engineering + voice consistency

### 6.1 Pronunciation — "make it pronounce properly"

Premise: generators mangle speech when lines are long, fast, or full of hard sounds. Guiding
line: **"Write for the mouth, not the page."**

- **Short, simple lines.** One idea per line, everyday words. Cut tongue-twisters, rare
  characters/words, long numbers (**write 一百蚊 "a hundred dollars" not $100** — i.e. spell
  numbers as spoken), abbreviations, and mixed-language mashups unless the joke needs them.
- **Name the language AND accent every time**, e.g. "speaks natural Hong Kong Cantonese
  （廣東話）, not Mandarin", "American English, casual teen voice", "standard Japanese".
  **Accent unspecified = wrong accent.**
- **Add a pronunciation guide for risky words** in the prompt: Jyutping for Cantonese
  （熱情 *jit6 cing4* "warm/enthusiastic"), pinyin for Mandarin, kana/romaji for Japanese,
  plain respelling for English names ("Keis, pronounced 'keys'"). Especially for **names,
  places, and the punchline word**.
- **Direct the delivery:** speaking speed (natural, not rushed), emotion, volume, and pauses
  — mark pauses in the line itself with …… or line breaks, and say "pause before the last
  line" when timing matters.
- **One speaker per beat** where possible. Overlapping shouting is where pronunciation dies;
  if a crowd shouts, keep it to **2–4 repeated words** (「擦鞋！擦鞋！」 "Shoe shine! Shoe
  shine!").
- **Verify after generating:** transcribe the audio if a tool allows, or flag honestly that
  pronunciation is unverified and ask the user to listen. Mispronounced key line = regenerate
  that part with a simpler line / stronger pronunciation guide, not a shrug.
- **Dubbing fallback:** when exact wording matters more than lip-sync, generate the video
  silent-ish and dub a separately synthesised voice track, then caption from that track.

### 6.2 Pronunciation reference detail (references/pronunciation.md)

**Line writing:** short lines, one idea each, everyday words; spell numbers as spoken
（一百蚊， not $100); avoid abbreviations; mark pauses with …… or line breaks; direct speed
and emotion; one speaker per beat; crowd shouts = 2–4 repeated words.

**Language + accent (name both, every part) — quoted examples:**

- Cantonese: "natural Hong Kong Cantonese （廣東話）, not Mandarin"
- Mandarin: "standard Mandarin, mainland accent" (or Taiwan, as scripted)
- English: "American English, casual teen voice" / "British English"
- Japanese: "standard Japanese, casual speech"

**Pronunciation guides for risky words — quoted examples:**

- Cantonese → Jyutping: 熱情 = `jit6 cing4`, 擦鞋 = `caat3 haai4`
- Mandarin → pinyin with tones: 热情 = `rèqíng`
- Japanese → kana/romaji for names and loanwords
- English names → respelling: Keis = "keys", Realyoking = "real-yo-king"
- Always guide: character names, place names, the punchline word.

**Verify:** transcribe audio if a tool allows; if pronunciation/voice cannot be verified, say
so honestly and ask the user to listen; mispronounced key line → regenerate that part with a
simpler line + stronger guide.

### 6.3 Voice consistency （角色聲音一致 — "character voice consistency")

Premise: same character = same voice in every part. A face that stays identical but a voice
that changes age/gender/accent between parts breaks the video just as badly.

- **Write a voice profile per character in the script:** age range, gender, pitch
  (high/medium/low), timbre (bright, husky, nasal, soft…), accent, speaking speed,
  energy/tone, any catchphrase or speech habit. Quoted example: "時因： teenage boy,
  medium-high bright voice, Hong Kong Cantonese accent, fast and cheerful". (Pronunciation
  reference's version: "teenage boy, medium-high bright voice, Hong Kong Cantonese accent,
  fast and cheerful, slight nasal tone"; its slot formula: "Age + gender + pitch + timbre +
  accent + speed + energy.")
- **Repeat the voice profile verbatim in every part's prompt** — same words every time, like
  the continuity anchors. **Changing the description wording between parts is how voices
  drift.**
- **Different characters must sound different:** give each speaker a clearly distinct profile
  so lines don't come out in the wrong person's voice.
- **Emotion can change, identity cannot:** excited → scared → deadpan is fine; boy → man,
  Cantonese accent → Mandarin accent, is not (unless the user asked for a voice change — then
  it's an intentional change, §7).
- **Dubbing route:** if using a separate voice track, use the SAME synthesised
  voice/settings for that character across all parts.
- **End check includes voice:** same voice across parts? If audio can't be verified by
  ear/tool, say so honestly and ask the user to listen — never claim voice consistency
  unverified.

## 7. Step 3 — Continuity bible

List the anchors that must stay identical in every part, and **repeat them verbatim in every
generation prompt**. These are defaults: anything the user explicitly wants to CHANGE (clothes
changing every part, new hairstyle, different place, glasses coming off…) goes on an
**intentional-changes list** in the script instead — planned per part, prompted explicitly,
and checked at the end (§12) that the intended change happened and nothing else drifted.

Bible contents:

- **Identity:** face from reference photo, hairstyle, **glasses stay ON in every clip** (name
  any accessory explicitly — generators drop glasses, hats, ties).
- **Voice:** the character's voice profile (§6.3) — same voice, accent and speaking style in
  every part.
- **Wardrobe:** exact outfit, colours; no costume changes between parts.
- **Setting:** place, time of day, lighting, background elements.
- **Camera:** framing (close-up / selfie / wide), who is in frame, protagonist never pushed
  out of frame.
- **Cast size:** keep it small. A crowd cannot all share one reference face — say so before
  generating and offer one featured character + generic crowd instead.

## 8. Step 4 — Per-clip prompt formula (one beat per clip)

Each clip = **ONE beat**. Split long requests into ~10-second parts without re-asking; a
60-second video is 6 parts, not one impossible prompt. Generation mode is **image-to-video +
text** (§10): the input image (reference photo / previous part's last frame) locks who and
where; the text prompt directs action, dialogue, timing and 運鏡.

### 8.1 The formula (quoted verbatim from SKILL.md §4)

```
[Shot size + angle] of [protagonist + continuity anchors] in [setting], [aspect ratio].
Timing: 0–3s [action + line], 3–6s [action + line], 6–10s [action + line, end state].
He/She speaks [language + accent] in [voice profile, repeated verbatim every part], natural speed, and says exactly: 「line 1」 (pronounced [guide]) then 「line 2」.
Camera movement (運鏡): [one movement, speed, start framing → end framing].
Lighting: [specific light — golden hour warm amber, soft window light, neon night…].
Style: [look anchor — 35mm film, shallow depth of field, natural skin texture, muted/warm grade…].
Ambient sound: [street noise, wind, café murmur — the sound bed under the dialogue].
Must keep: [continuity anchors the user did not ask to change, e.g. glasses on, same hairstyle, same place].
Intentional change this part: [only what the user asked to change, e.g. outfit changes to a red jacket — omit if none].
Avoid: [no extra characters entering, no text overlays, no UNINTENDED outfit/face/location change].
```

Slot-by-slot reading:

1. **Opening line** — shot size + angle, protagonist *with continuity anchors attached*, setting, aspect ratio.
2. **Timing line** — the clip internally beat-mapped in seconds (0–3 / 3–6 / 6–10), action + line per window, end state named in the last window.
3. **Speech line** — language + accent, verbatim voice profile, natural speed, exact lines in 「」 quotes, pronunciation guide inline.
4. **Camera movement line** — one movement, speed, start framing → end framing.
5. **Lighting slot** — a specific light, never vague.
6. **Style slot** — the look anchor.
7. **Ambient sound slot** — the sound bed under the dialogue.
8. **Must keep slot** — continuity anchors the user did not ask to change.
9. **Intentional change this part slot** — only user-requested changes; omit if none.
10. **Avoid slot** — negative anchors (extra characters, text overlays, unintended outfit/face/location change).

### 8.2 Rules that fix the usual failures

- **No text in generation.** Generators garble text. Ask for clean frames; burn captions and
  titles afterwards (§11).
- **Exact lines in quotes**, with language + accent named every time (e.g. "speaks Hong Kong
  Cantonese （廣東話）, not Mandarin" — or whatever language this video uses), plus
  pronunciation guides for names and hard words.
- **Negative anchors:** state what must not change, not only what should happen.
- **End state:** describe how the clip ends (freeze, look at camera, walk off) so the last
  frame is usable for chaining.

### 8.3 Ready prompt templates (references/prompt-templates.md, quoted)

Header: "Fill the brackets. First 20–30 words pin the subject. Repeat continuity anchors and
voice profile verbatim in every part."

**Base (image-to-video + text)** — condensed variant of the §8.1 formula:

```
[Shot size + angle] of [protagonist + continuity anchors] in [setting], [aspect].
Timing: 0–3s [action + line], 3–6s [action + line], 6–10s [action + line, end state].
Speaks [language + accent] in [voice profile], natural speed, says exactly: 「…」
Camera movement (運鏡): [one movement, speed, start → end framing].
Lighting: [specific light]. Style: [look anchor]. Ambient sound: [sound bed].
Must keep: [anchors]. Avoid: [unintended changes, text, extra characters].
```

**Selfie vlog comedy:**

```
Handheld selfie close-up of [character, glasses on, same outfit] on a busy
street, slight natural sway. 0–3s: grins at camera, says 「…」. 3–7s: looks
around, smile fades. 7–10s: whip pan to [payoff], ends looking back at camera,
deadpan. Bright daylight, soft shadows. Natural skin texture, 35mm look.
Ambient street noise, distant traffic.
```

**Cinematic / natural:**

```
Medium shot, eye-level. [Character] slowly [single action arc], fabric and
hair moving naturally. Camera slow push-in to medium close-up. Golden hour,
warm amber light, long shadows. 35mm film look, shallow depth of field,
realistic skin texture, warm grade. Quiet ambient sound, soft wind.
Micro-expressions: blinks, breathes, small glance away before speaking.
```

**Meme / reaction:**

```
Close-up on [character] face, static camera. 0–2s: neutral, blinks.
2–4s: [trigger happens off-screen, sound cue]. 4–6s: quick punch-in,
expression changes to [shock/deadpan], says exactly: 「…」. Ends frozen
on the reaction. Flat indoor light, phone-camera look.
```

**Product / object hero:**

```
Macro close-up of [object] on [surface], slow orbit 90 degrees, light
sweeping across the surface, shallow depth of field, premium commercial
grade, soft reflections, no text, no hands unless scripted.
```

## 9. Natural look (Seedance-style) — make it feel real, not AI

Framing honesty: the model gap vs Seedance can't be prompted away, but naturalness mostly
comes from direction. Default to these unless the user wants a stylised/cartoon look.

- **Formula:** Subject + Action + Camera + **Lighting** + **Style** (+ ambient audio).
  Lighting and style are the two most-skipped, highest-leverage parts — never leave them as
  vague "cinematic".
- **First 20–30 words pin the subject:** who, age, clothing, colours, expression — concrete
  anchors up front stop the character morphing later.
- **Slow, continuous motion:** one action arc per clip, gradual verbs (slowly turns, gently
  sways, weight shifting). **Too many/fast actions is the #1 reason AI video looks fake.**
  **2–3 shots max per generation.**
- **Lighting vocabulary, specific:** golden hour (warm amber, low angle, long shadows), soft
  window light, overcast daylight, practical neon at night, harsh noon sun. Same lighting
  description across parts.
- **Style anchor, repeated verbatim:** e.g. "35mm film look, shallow depth of field, natural
  skin texture with pores, realistic hair strands, fabric folds move with the body, warm
  colour grade". Plastic-smooth skin and perfect hair read as AI instantly.
- **Micro-life:** blinking, breathing, hair/clothes moved by wind, small expression changes,
  slight handheld sway where it fits. Perfectly still + perfectly smooth = fake.
- **Physics cues:** name how things behave — water splashes, cloth drapes, footsteps land
  with weight, objects have inertia. Don't ask for impossible simultaneous actions.
- **Ambient sound bed** in every prompt (street, wind, room tone) under dialogue — silence or
  music-only feels synthetic.
- **Don't over-direct:** if every second is choreographed, it looks staged. Leave small
  natural gaps (a glance away, a pause) in the timing.

### 9.1 Natural-look reference detail (references/natural-look.md)

**Formula (quoted):** "Subject + Action + Camera + Lighting + Style (+ ambient audio)."

**Lighting vocabulary (quoted):**

- Golden hour — warm amber, low angle, long shadows, soft glow
- Blue hour — cool dusk, city lights coming on
- Soft window light — gentle side light, soft shadows, indoor calm
- Overcast daylight — even, diffused, true colours
- Harsh noon sun — hard shadows, high contrast, summer street
- Neon night — coloured practicals, wet reflections, night city
- Practical indoor — warm lamp light, mixed colour temperatures

**Style anchors (pick one, repeat verbatim — quoted):**

- "35mm film look, shallow depth of field, natural skin texture with pores, realistic hair
  strands, warm colour grade"
- "Phone-camera realism, slight handheld sway, natural colours, everyday lighting, no beauty
  filter"
- "Cinematic commercial, clean grade, soft highlights, premium finish"
- "Found-footage / CCTV feel, timestamp-free, slight noise, fixed angle"

**Motion that reads real (quoted/paraphrased):** slow, continuous, one action arc; gradual
verbs (slowly, gently). Micro-life: blinking, breathing, hair/clothes in wind, glances away.
Physics: cloth drapes, water splashes, footsteps land with weight, objects keep inertia,
nothing teleports. Imperfection: slight camera sway, uneven pacing, natural pauses.
"Perfectly smooth + perfectly still = AI-looking."

**Avoid list (quoted):** "Plastic skin, beauty-filter faces, floating hair, morphing hands,
extra fingers, background text gibberish in focus, outfit drift."

## 10. Step 5 — Longer than 10 seconds = generate parts and merge them (chaining method)

One generation is ~10 seconds. Any video longer than that is built as multiple parts merged
into one file — **never tell the user "max 10 seconds" and stop**. 20s = 2 parts, 30s = 3
parts, 60s = 6 parts.

- **Plan from the whole script (§5):** slice the timed shot list into ~10s parts at natural
  beat boundaries (end of a line, a camera move completing, a reaction). **Never cut mid-line
  or mid-action.** (Plus the 0.5s breathing room at part boundaries from §5.)
- **Chain by image-to-video + text:** every part after the first is generated as
  **image-to-video** — the input image is the **last frame of the previous part**, and the
  text prompt (§8) describes what happens next: action, exact dialogue, timing, 運鏡. The
  image anchors the character and the place; the text drives the motion. **Never continue a
  video with pure text-to-video** — that re-invents the character and location. Same for part
  1 when a reference photo or an approved still frame exists: image-to-video from that image
  + text, not text alone. (Character-sheet case: part 1 input = cropped front view, §4.)
- **Extract the last frame clean:** take it from the **raw generated part BEFORE captions are
  burned in**, so no caption text gets baked into the next part's starting image. **Pick the
  last sharp frame**; if the final frame is mid-blink/motion-blurred, **step back a few
  frames** to a clean one that still matches the end state.
- **Re-state the full continuity bible in each part's prompt anyway** — the last frame alone
  does not hold glasses/wardrobe/place. (Same for the verbatim voice profile.)
- **Check each part before generating the next** (§12 A/B checks). Regenerate a faulty part
  immediately; **never build part 3 on a broken part 2**, and never merge a failed part
  hoping nobody notices.
- **Merge** the passed parts in order (ffmpeg concat) into ONE final file. **Normalise
  resolution/fps/audio across parts first** so the join doesn't stutter; **trim any duplicated
  first/last frames at the seams** so motion doesn't jump or repeat.
- **Audio across the merge (and captions, only if requested):** if captions were asked for,
  caption timing is offset per part so lines land on the merged timeline; background
  sound/music should not cut dead at seams — **crossfade, or lay one continuous track under
  the whole merged video** when it matters.
- **Deliver one merged video**, not a pile of parts (unless the user asked for separate
  clips). State the final duration and part count, e.g. 「30 秒，3 段駁埋」 — "30 seconds,
  3 parts joined together".

### 10.1 Loop ending — ask the user, don't assume

The AI knows the loop trick but won't reliably do it unprompted, and not every video should
loop. So: **when a loop ending is feasible** (short-form video; scene/character can return to
the opening state), **ask the user at the script stage** whether they want a loop ending — one
quick question alongside the script approval. Don't silently always loop, and don't silently
never loop. If the user already said yes or no, follow that and don't re-ask.

If they want the loop:

- Script the final beat to return to the opening: same place, same framing/運鏡 end position,
  same pose/expression as frame 1; ideally the last line or action connects into the first
  (e.g. ends mid-sentence that the opening completes, or the character resets to the starting
  pose).
- Prompt the final part with that end state explicitly: "ends exactly where the video began:
  [opening framing/pose]".
- At merge, trim any duplicated frame at the seam so playback rolls from last frame to first
  without a jump or freeze.
- End check (§12): compare first frame vs last frame side by side — same character, place,
  framing, pose. If they don't match closely enough to loop cleanly, fix the final part or
  tell the user the loop will have a visible jump.

If they don't want it (or a loop isn't feasible for this story): normal ending with a clear
final beat/punchline, no forced reset.

## 11. Step 6 — Captions: only if the user asked — then burn them yourself

- **No caption request = no captions.** Don't add them by default, don't add them "to be
  helpful".
- When captions ARE requested: **burn them in post (ffmpeg + ASS subtitles)**, never trust the
  generator to render text. (Corollary from §8/§10: generation prompts ask for clean frames;
  last-frame extraction happens before burn-in.)
- **Caption text = approved script lines exactly.** One line on screen at a time, timed to
  the speech. Planned at script stage, word for word, timed to the same windows (§5); on a
  merged video, timing offset per part onto the merged timeline (§10).
- **Style:** large bold text, white with black outline for the protagonist; a different colour
  (e.g. yellow) for other speakers. Keep inside the safe area, clear of platform UI at the
  bottom.
- **Captions in the spoken language's normal script** (Traditional Chinese for Cantonese,
  etc.).

## 12. Step 7 — Mandatory end check: same character? correct place?

Run this check against the script and continuity bible when generation finishes, **before
delivering**. Method: **extract frames at the start / middle / end of EVERY part (and at each
part boundary) and actually look at them side by side with the reference photo.** "Do not
deliver on vibes." (Also applied per-part during chaining, §10: check each part before
generating the next.)

### A. Is the character the same person throughout?

- Same face as the reference in every part — not a similar stranger, not aged up/down.
- Glasses/accessories still on in every frame; hairstyle unchanged.
- Same outfit, same colours, no costume change between parts — UNLESS the user asked for
  outfit changes, in which case each intended change happened as scripted and the
  face/identity stayed the same.
- Same body build/height relative to others; protagonist stays in frame where the script puts
  them.
- No face morphing mid-clip, no extra limbs/fingers, no duplicate of the protagonist.

### B. Is the place correct and consistent?

- Location matches the script (the right street/room/city feel — not a generic substitute).
- Same background across parts: buildings, signs, props, furniture don't swap or vanish —
  unless the user asked for place changes, in which case each new place is the one scripted.
- Time of day and lighting consistent; no day→night jumps unless scripted.
- Signage/text in the background is not garbled gibberish in focus; wrong-language signs for
  the setting get flagged.
- Camera movement matches the script's 運鏡 (push-in actually pushes in; no random
  drifting/zooming).

### C. Script compliance

- Each beat happened in its time window; dialogue lines present, in the right language,
  pronunciation acceptable (transcribe audio if possible).
- Voice consistency: each character sounds like the same person in every part (same
  age/gender/accent/timbre as their voice profile); different characters don't share one
  voice.
- If captions were requested: they match the approved lines and timing. If not requested:
  none were added. Merged file duration/resolution/aspect correct.
- (Loop case, §10.1: first frame vs last frame side by side — same character, place,
  framing, pose.)

### Verdict rules

- **Any A or B failure = that part is regenerated** (fix one variable, §13) before
  merging/delivering. Never deliver a part where the character changed or the place is wrong
  with only an apology.
- **Report the check result plainly when delivering:** character same ✓ / place correct ✓,
  plus anything that could not be verified (e.g. pronunciation you cannot hear — ask the user
  to listen to that one thing; never claim it is correct unverified).
- **Label it AI-generated.** Never present generated video as real footage, even when the
  brief is "real footage feel".
- **Name remaining flaws specifically** (e.g. "the crowd kids don't share the reference
  face") and offer the one fix that would address it.

## 13. Step 8 — Fix loop (one variable per retry)

- When the user reports a problem, **change ONE variable per retry** (glasses, dialogue,
  framing…) and keep everything else locked, so a fix doesn't break what already worked.
- A correction like "glasses removed in part 2" becomes a **permanent anchor for the rest of
  that video** — add it to the continuity bible and repeat it in every later prompt.
- **Don't defend a version the user has judged.** Acknowledge, fix, redeliver.
- (Related targeted fixes elsewhere: mispronounced key line → regenerate that part with a
  simpler line + stronger pronunciation guide, §6.1; A/B end-check failure → regenerate that
  part fixing one variable, §12; loop mismatch → fix the final part or disclose the jump,
  §10.1.)

## 14. Friend videos (real person as protagonist)

- Comedy **WITH** them as the hero of the joke, never mocking them or making them look stupid
  for others to laugh at.
- Keep their named continuity details (glasses, hairstyle, uniform) in every clip.
- Agree the exact dialogue before generating — they should sound like themselves, not an NPC.

## 15. Quick checklist before hitting generate (quoted)

- [ ] Anything unclear that would change the result? Asked the user BEFORE generating, not guessed
- [ ] No character image provided? Asked if they want a character sheet （正面/側面/背面 + 聲線/服飾 info) before generating
  — i.e. front/side/back + voice （聲線， vocal timbre/voice) / outfit （服飾） info
- [ ] Whole script written: every beat timed, every shot has 運鏡 (approved, unless "just make it")
- [ ] Exact dialogue written; short lines, pronunciation guides for names/hard words
- [ ] Voice profile per character written, repeated verbatim in every part （聲音一致 voice consistency)
- [ ] Language + accent chosen for this video (Cantonese NOT a must) and named for every part
- [ ] Continuity bible written, repeated in every prompt; user-requested changes listed as intentional, not blocked
- [ ] Over 10s? Split into ~10s parts at beat boundaries; each next part = image-to-video (last frame as input image) + text prompt; merged into one file
- [ ] No generated text; captions ONLY if the user asked (then planned for burn-in)
- [ ] Natural look: lighting + style anchor written, slow single action arc, micro-life, ambient sound
- [ ] Avoid-list included
- [ ] Loop feasible? Asked the user if they want a loop ending (not assumed either way)
- [ ] Likeness/crowd limits stated honestly
- [ ] End check passed: same character in every part, place correct and consistent, 運鏡 as scripted

## 16. Shell scripts (skimmed — what each does)

All four are small bash helpers (`#!/usr/bin/env bash`, `set -euo pipefail`) wrapping
ffmpeg/ffprobe (plus a little python3 for arithmetic in two of them). No build step; only
`ffmpeg` on PATH required. They implement the mechanical steps of §10–§12; they contain no
prompting logic.

### scripts/extract-last-frame.sh (11 lines)

Extracts the last clean frame of a video part for image-to-video chaining.
Usage: `extract-last-frame.sh input.mp4 output.png [seconds-before-end]`.
Probes duration with `ffprobe`, computes timestamp = duration − offset (offset defaults to
0.1s, so it grabs a frame just before the very end; pass a larger offset to step back from a
mid-blink/motion-blurred final frame per §10), then `ffmpeg -ss <ts> -i <in> -frames:v 1`
writes one PNG and echoes where it took it from.

### scripts/merge-parts.sh (20 lines)

Merges video parts into one file, normalising size/fps/audio.
Usage: `merge-parts.sh output.mp4 part1.mp4 part2.mp4 [...]`.
Uses the **first part's width/height as the target**; for each part builds a filter chain:
scale to fit target preserving aspect ratio, pad to exact target size (centred), force
`fps=30`, `setsar=1`; audio resampled to 48000 Hz (`aresample=48000`). Then ffmpeg `concat`
filter (v=1:a=1) joins them, encoding H.264 (`libx264`, `yuv420p`) + AAC. Note: it does the
normalisation of §10 but not the seam-frame trim or audio crossfade — those remain manual
judgment steps in the skill text.

### scripts/burn-captions.sh (11 lines)

Burns captions into a video — header comment stresses "ONLY when the user asked for
captions". Usage: `burn-captions.sh input.mp4 captions.ass output.mp4`. Single ffmpeg call
with the `ass=` video filter, audio stream-copied. The ASS file is expected to carry the §11
style: one line at a time, large bold text, white with black outline (protagonist) / yellow
(other speakers).

### scripts/check-frames.sh (19 lines)

Extracts start/middle/end frames of a video for the end check (§12).
Usage: `check-frames.sh input.mp4 outdir`. Creates the output dir, probes duration, computes
three timestamps (start = 0.1s, middle = duration/2, end = duration − 0.1s), extracts
`start.png` / `middle.png` / `end.png` with ffmpeg, echoing each path and timestamp. (Run
per part, plus boundary frames, to build the side-by-side comparison set.)

## 17. Chinese glossary (all Chinese in the repo, translated)

| Chinese | Romanisation | English | Where / note |
|---|---|---|---|
| 運鏡 | yùnjìng (Mandarin) / wan6 geng3 (Jyutping) | camera movement / camera work | Throughout; 運鏡詞彙表 = camera-movement vocabulary table |
| 靈活變通 | línghuó biàntōng | be flexible / adapt resourcefully | Meta-rule §2.2 |
| 聲音一致 | shēngyīn yízhì | voice consistency | §6.3; 角色聲音一致 = character voice consistency |
| 角色圖 | juésè tú | character sheet / character image | §4; 角色圖範本 = character sheet template |
| 想唔想我整張角色圖先？ | soeng2 m4 soeng2 ngo5 zing2 zoeng1 gok3 sik1 tou4 sin1 (written Cantonese) | "Do you want me to make a character sheet first?" | Suggested ask, §4 |
| 正面 / 側面 / 背面 | zhèngmiàn / cèmiàn / bèimiàn | front / side / back (views) | Character sheet; abbreviated 正/側/背 |
| 廣東話 | gwong2 dung1 waa2 | Cantonese (language) | "natural Hong Kong Cantonese （廣東話）, not Mandarin" |
| 聲線 | sing1 sin3 | voice / vocal timbre | Checklist: 聲線/服飾 info = voice/outfit info |
| 服飾 | fuk6 sik1 | outfit / clothing | Checklist, §15 |
| 時因 | si4 jan1 | (character name in examples) | Teenage boy protagonist of the example script |
| 大家好，我而家喺印度！ | daai6 gaa1 hou2, ngo5 ji4 gaa1 hai2 jan3 dou6 | "Hi everyone, I'm in India right now!" | Example line 1 (written Cantonese: 而家 = now, 喺 = at/in) |
| 聽講呢度啲人好熱情……咦？ | teng1 gong2 ni1 dou6 di1 jan4 hou2 jit6 cing4… ji2 | "I heard the people here are really warm/enthusiastic…… huh?" | Example line 2; 熱情 jit6 cing4 |
| 擦鞋！ | caat3 haai4 | "Shoe shine!" | Kids' crowd shout, 2-word repeat |
| 喂唔使啦，我對鞋新買㗎！ | wai3 m4 sai2 laa1, ngo5 deoi3 haai4 san1 maai5 gaa3 | "Hey, no need — my shoes are brand new!" | Example line, part 2 |
| 擦完啦！一百蚊，俾錢！ | caat3 jyun4 laa1! jat1 baak3 man1, bei2 cin2 | "Done shining! A hundred dollars, pay up!" | 一百蚊 = a hundred dollars (spoken form of $100) |
| ……真係好熱情。 | …zan1 hai6 hou2 jit6 cing4 | "……Really so warm/enthusiastic." | Deadpan punchline / callback |
| 熱情 | jit6 cing4 (Jyutping) / rèqíng 热情 (Mandarin pinyin, simplified) | warm, enthusiastic | Pronunciation-guide examples |
| 30 秒，3 段駁埋 | saam1 sap6 miu5, saam1 dyun6 bok3 maai4 | "30 seconds, 3 parts joined together" | Delivery report example, §10 （駁埋 = spliced/joined together) |

## 18. Consolidated avoid / negative list (gathered from across the repo)

**Prompt-level Avoid slot examples:** no extra characters entering; no text overlays; no
UNINTENDED outfit/face/location change; (base template) unintended changes, text, extra
characters; (product template) no text, no hands unless scripted.

**Natural-look avoid list:** plastic skin; beauty-filter faces; floating hair; morphing
hands; extra fingers; background text gibberish in focus; outfit drift. Plus implied
negatives: plastic-smooth skin and perfect hair; perfectly still + perfectly smooth;
silence or music-only audio; vague "cinematic" lighting/style; too many/fast actions;
impossible simultaneous actions; over-choreographed every-second direction (staged look);
"timestamp-free" is required for the found-footage/CCTV style anchor; "no beauty filter" in
the phone-camera anchor.

**Process negatives (never-do list):** never generate on a guess when something
result-changing is unclear; never generate part 1 while part 2 is undecided; never cram a
line into too short a beat; never NPC talk / filler narration / explaining the scene aloud;
never leave accent unspecified; never switch language mid-video unless scripted; never force
Cantonese; never add captions unasked; never trust the generator to render text; never
continue a video with pure text-to-video; never cut a part mid-line or mid-action; never
extract the chaining frame after captions are burned; never build part 3 on a broken part 2;
never merge a failed part hoping nobody notices; never tell the user "max 10 seconds" and
stop; never silently always/never loop; never deliver an A/B-failed part with only an
apology; never claim pronunciation/voice consistency unverified; never present generated
video as real footage; never defend a version the user has judged; never mock a real-person
protagonist; never argue "the skill says keep it the same" against a user request; never
change more than one variable per fix retry; don't bake character-sheet info text into the
image; don't ask for a character sheet when an image was already provided (unless angles
demand it); don't load all reference files every time.

**Continuity drift items to anchor against:** glasses/hats/ties dropped by the generator;
hairstyle change; outfit/costume change and colour drift; face morphing / similar-stranger
face / ageing up or down; duplicate protagonist; extra limbs/fingers; protagonist pushed out
of frame; background buildings/signs/props/furniture swapping or vanishing; day→night
lighting jumps; garbled or wrong-language signage; voice drifting in age/gender/accent/
timbre when profile wording changes; two characters sharing one voice.

## 19. End-to-end workflow (consolidated from SKILL.md §§1–8 + checklist)

1. **Lock the brief:** format (duration, aspect, parts), protagonist (+ reference photo),
   language for every part, captions yes/no (only if asked), tone; search any meme/trend
   referent. Anything result-changing unclear → ask one question, wait. "Just make it" →
   sensible defaults, no approval stop, but still script.
2. **Character sheet gate:** no character image → ask 「想唔想我整張角色圖先？」. Yes → generate
   front/side/back full-body sheet (neutral pose, plain background, identical outfit/
   hairstyle/accessories) + written info (name, age, personality, voice profile, itemised
   outfit with colours, hairstyle, glasses/accessories, signature props, colour palette,
   speech habits/catchphrase, must-never-change, intentional-changes-allowed); show for
   approval; fix before spending generation. No → locked text description repeated verbatim.
   Image provided → use it, don't ask (unless angles uncovered).
3. **Whole script first:** timed shot-list table (Time | Shot/運鏡 | Action | Dialogue exact |
   Sound) for the entire runtime; beats sum to total; 0.5s breathing room at part
   boundaries; ~2–3s per short line, cut or extend rather than cram; no NPC talk; every shot
   has shot size + angle + one movement + speed + start→end framing, static only by choice,
   movement serving the beat; captions planned word-for-word only if requested; loop question
   asked here if feasible. Show for approval (unless "just make it" / user gave exact lines).
4. **Pronunciation + voice lock:** short simple lines, numbers spelled as spoken, no
   abbreviations/tongue-twisters/mashups; language + accent named for every part;
   pronunciation guides (Jyutping/pinyin/kana-romaji/respelling) for names, places, punchline
   word; delivery directed (speed, emotion, volume, …… pauses); one speaker per beat, crowd
   = 2–4 repeated words; voice profile per character (age, gender, pitch, timbre, accent,
   speed, energy, catchphrase) written into the script, distinct per character, to be
   repeated verbatim in every prompt; emotion may vary, identity may not.
5. **Continuity bible:** identity (face, hairstyle, glasses ON, named accessories), voice,
   wardrobe (exact outfit + colours), setting (place, time of day, lighting, background),
   camera framing / who is in frame, small cast (crowd-face limit stated, featured character
   + generic crowd offered). User-wanted changes → intentional-changes list, planned per part.
6. **Per-clip prompts:** one beat per ~10s clip; image-to-video + text; formula slots in
   order — shot/angle + protagonist-with-anchors + setting + aspect; second-by-second timing
   with end state; exact quoted lines with language/accent/verbatim voice profile/natural
   speed/pronunciation guides; one camera movement with speed and start→end framing; specific
   lighting; verbatim style anchor; ambient sound bed; Must keep; Intentional change this
   part (omit if none); Avoid. First 20–30 words pin the subject; slow continuous single
   action arc, 2–3 shots max; micro-life; physics cues; don't over-direct; no generated
   text.
7. **Chain parts (>10s):** slice script at beat boundaries, never mid-line/mid-action; part 1
   image-to-video from reference photo / cropped sheet front view / approved still; each next
   part image-to-video from previous part's last frame (extracted clean from the raw part
   before caption burn-in; last sharp frame, step back a few frames if mid-blink/blurred) +
   full text prompt restating the whole continuity bible and voice profile; check each part
   (A/B) before generating the next; regenerate faults immediately.
8. **Loop (if user said yes):** final beat returns to opening place/framing/pose/expression,
   ideally line/action connecting into the first; prompt "ends exactly where the video began:
   [opening framing/pose]"; trim duplicated seam frame at merge; verify first vs last frame
   side by side.
9. **Merge:** normalise resolution/fps/audio, trim duplicated seam frames, ffmpeg concat into
   ONE file; caption timing offset per part (if captions requested); audio crossfade or one
   continuous track so sound doesn't cut dead at seams. Deliver one merged video; state final
   duration + part count (e.g. 「30 秒，3 段駁埋」).
10. **Captions (only if asked):** burn in post via ffmpeg + ASS, text = approved lines
    exactly, one line at a time timed to speech, large bold, white/black-outline protagonist
    vs e.g. yellow others, inside safe area clear of platform UI, spoken language's normal
    script.
11. **Mandatory end check before delivering:** start/middle/end frames of every part + part
    boundaries, viewed side by side against the reference; A same person (face, glasses,
    hairstyle, outfit/colours or scripted changes only, build/height, in frame, no morphing/
    extra limbs/duplicate), B correct consistent place (location, background, time of
    day/lighting, signage legibility/language, 運鏡 as scripted), C script compliance (beats
    in windows, dialogue present/right language/pronunciation acceptable — transcribe if
    possible, voice consistency per profile, captions correct-or-absent, merged
    duration/resolution/aspect; loop first-vs-last if applicable). A/B failure → regenerate
    that part. Report plainly (character same ✓ / place correct ✓ + unverifiable items,
    asking user to listen rather than claiming), label AI-generated, name remaining flaws and
    the one fix for each.
12. **Fix loop:** one variable per retry, everything else locked; user corrections become
    permanent bible anchors repeated in all later prompts; don't defend judged versions —
    acknowledge, fix, redeliver.

---

*Source files read in full: README.md, SKILL.md, CHANGELOG.md, LICENSE,
references/camera-moves.md, references/natural-look.md, references/prompt-templates.md,
references/pronunciation.md, examples/character-sheet.md, examples/script-example.md.
Shell scripts skimmed: scripts/extract-last-frame.sh, scripts/merge-parts.sh,
scripts/burn-captions.sh, scripts/check-frames.sh.*
