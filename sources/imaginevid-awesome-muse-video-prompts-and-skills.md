# imagineVid — Awesome Muse Video Prompts & Skills: exhaustive extraction

Source repo: https://github.com/imagineVid/Awesome-muse-video-prompts-and-skills
Cloned at `/tmp/repos/imagineVid-Awesome-muse-video-prompts-and-skills`, HEAD `48f0e8d` ("docs: auto-update README [skip ci]", generated 2026-12-18T04:16:59Z per README footer).
Extraction date: 2026-12-18. Explanatory prose below is paraphrased; templates and prompt texts are quoted as functional text, with creator attribution retained per case.

## 1. What the repo is

A small, heavily-tooled "source-verifiable" case library for **Muse Video**, Meta's video-generation model previewed in July 2026 (per the repo: shares Muse Image's pretraining base, native audio, detailed prompt following, visual/temporal consistency; "coming soon to creators and Meta AI", explicitly **not** a generally available public API; Meta-acknowledged gaps in audio-video synchronisation and physically accurate fast motion). The repo's stated method, in its own tagline logic: study the brief, watch the result, trace the creator, and reuse the *directing logic* rather than copying surface style. Every published case is supposed to keep together: full prompt/shot brief, playable result video, creator, canonical source, model evidence, input mode, and one primary workflow. Showcase-only posts (clip with no reproducible prompt) are excluded by policy.

In practice the "library" is tiny and entirely seeded from Meta's own 7 July 2026 preview posts: **9 prompt records** in `data/prompts.json`, of which only **3 are labelled exact official prompts**; the other 6 are editorial/production reconstructions or completions written by the repo maintainers from watching the official clips (see provenance table in §6). There are no genuine third-party community cases yet — the "Community Prompt Cases" section contains the same official-preview material, and the only non-Meta names are Alexandr Wang, Ishan Misra (Meta), and Chris (@ChrisGPT, whose record is also a reconstruction). The bulk of the repo is infrastructure: a 14-language README generator, validators, an X-candidate scoring policy, and contribution plumbing, wrapped around those 9 records. The reusable value is therefore mostly (a) one explicit shot-template pattern plus a short directing doctrine, (b) the worked example prompts themselves as specimens of continuity/count/audio/camera phrasing, and (c) an unusually explicit evidence/provenance discipline.

### License

`LICENSE`: Creative Commons Attribution 4.0 International (CC BY 4.0), © 2026 ImagineVid — but scoped: it covers only ImagineVid-authored editorial text, repository documentation, and original code. Third-party prompt text, creator names, trademarks, images, and videos are expressly **excluded** and remain under their owners' rights, reproduced with attribution for commentary/study/source verification, no endorsement implied. So the template/doctrine prose is CC BY; the case prompts quoted in §6 are not — keep attribution attached if reused.

### Structure

- `README.md` + 13 translations (`README.{ar,de,es,fr,it,ja,ko,nl,pl,pt,ru,tr,zh}.md`) — **generated artifacts**, not hand-written; English is the data source of truth, translations keep the English source prompt in a collapsible block for verification. All 14 share identical structure (58 `###` headings, 12 imaginevid.io links each).
- `data/` — the real content: `prompts.json` (9 records), `official-cases.json` (1 group, 5 cases), `categories.json` (1 parent + 6 workflow categories, titles in 14 languages), `prompt-localizations-core.json` (es/de/fr/ja/ko/zh × 9 records) and `prompt-localizations-extended.json` (pt/it/ar/nl/ru/tr/pl × 9 records).
- `docs/` — 6 short policy docs: `CATEGORY_TAXONOMY.md`, `CONTRIBUTING.md`, `FAQ.md`, `I18N_QUALITY_REPORT.md`, `LOCAL_DEVELOPMENT.md`, `TWITTER_QUALITY_POLICY.md`.
- `scripts/` — TypeScript (Node 24, pnpm 9): `generate-readme.ts`, `validate-data.ts` (510 lines; schema/model-evidence/category/attribution/duplicate gates, optional ffmpeg visual-hash duplicate audit), `score-twitter-candidates.ts`, `sync-approved-to-data.ts` (GitHub-issue → data record), `utils/` (markdown generator 725 lines, prompt-quality scoring, prompt repository, media reference, i18n copy packs in `utils/locales/core.ts` + `extended.ts`, workflow descriptions, tests).
- `.github/` — issue templates (`submit-prompt.yml`, `bug-report.yml`), `labels.yml` (13 labels), 4 workflows (README regen every 4 hours, approved-issue sync, label sync, stale-issue closing).
- `public/images/` — one original cover image. `AGENTS.md` files in every directory (mostly Chinese-language internal maps/rules; translated in §9).
- `package.json` scripts: `generate` (= validate + generate), `validate`, `audit:duplicates`, `quality:twitter`, `test`, `sync`, `typecheck`.

### Counts (verified against data, not README claims)

| Thing | Count |
|---|---|
| Markdown files | 31 (14 READMEs incl. English; 7 in `docs/` incl. its AGENTS.md; 10 AGENTS.md maps elsewhere) |
| Prompt records (`data/prompts.json`) | **9** (ids 1–9), 5 featured/editorial picks (ids 1, 2, 3, 6, 7) |
| Official preview cases (`data/official-cases.json`) | 5 — overlapping the same clips as prompt records 1–5, with shorter/different prompt text |
| Distinct result clips | 9 (one per prompt record; official 5 reuse 5 of them) |
| Workflow categories | 6 defined; only 4 populated: Physical Motion 5, Animals/Counting 2, Camera/POV 1, Commercial 1, **Native Audio 0, Stylized/Educational 0** |
| Creators credited | 4 (AI at Meta / Meta AI / Meta Superintelligence Labs — same @AIatMeta account under 3 display names; Alexandr Wang; Ishan Misra; Chris) |
| Exact official prompts | 3 of 9 (ids 2, 3, 5); 1 completed-from-excerpt (id 4); 5 reconstructions (ids 1, 6, 7, 8, 9) |
| Languages | 14 READMEs; 13 non-English prompt localizations × 9 records |
| Reference-image (image-to-video) cases | 0 — every record has `needReferenceImages: false` |
| Dialogue cases | 0 — no case contains a spoken line, despite a Native Audio/Dialogue category |
| Aspect ratios specified | 0 — no prompt states one, despite the template having an aspect-ratio slot |

Internal count drift worth knowing: root `AGENTS.md` and `data/AGENTS.md` say "8 playable prompts"; `docs/I18N_QUALITY_REPORT.md` says coverage is "5 complete prompt records" per locale; actual data has 9. The README's own Collection Status table (9 verified, 5 editorial picks) matches the data.

## 2. The core doctrine (the repo's actual teaching)

The entire explicit technique content of the repo fits in one README section ("What is Muse Video?" + "Turn a Prompt into a Shot Template"), the taxonomy doc, and the phrasing patterns inside the 9 prompts. Extracted faithfully:

### 2.1 The shot-template pattern (the one formal template in the repo)

```
[DURATION + ASPECT RATIO]. [SUBJECT] performs [VISIBLE ACTION] in [SETTING]. Camera: [FRAMING + MOVE]. Beats: [TIMED ACTIONS]. Audio: [DIALOGUE + FOLEY + AMBIENCE]. Preserve: [IDENTITY / PRODUCT / LAYOUT]. Avoid: [FAILURE MODES].
```

Slot order is the technique: format first (duration + aspect), then subject-action-setting as one sentence, then labelled directing clauses — Camera, Beats, Audio, Preserve, Avoid. The labelled-clause style (`Camera:`, `Audio:`, `Preserve:`, `Avoid:`) is also what the candidate-scoring code rewards as a "reusable prompt signal" (regex over `camera|shot|dialogue|audio|duration|image-to-video` followed by a colon).

### 2.2 Separate scene variables from directing logic

Reusable prompts are built by splitting the brief into (a) **scene variables** — subject, setting, spoken line, product — which you swap, and (b) **directing logic** — tested camera path, beat structure, sound plan, continuity rules — which you preserve. Reuse = replace the variables, keep the logic. This is the repo's central claim about what makes a prompt a "skill" rather than a one-off.

### 2.3 Start simple, add constraints only against a visible need, iterate one variable

Verbatim rule: "Begin with one action and one camera idea. Add timing, audio, and preservation constraints only when they solve a visible production need; then change one variable at a time between generations." I.e. minimal viable brief first; every added clause must be justified by an observed failure or production requirement; single-variable changes between generations so cause/effect stays attributable. (Note the tension with the case prompts themselves, most of which are maximal constraint stacks — they are reconstructions written after seeing results, not first drafts.)

### 2.4 The six directing principles

1. **Start from text or a frame** — either write the scene, or animate an image that already carries the composition (image-to-video as composition lock). Input mode is a first-class field: text-to-video / image-to-video / video editing / video extension (issue template).
2. **Direct observable motion** — describe blocking, momentum, object interaction, and the *physical consequence* of each action; weight, contact, acceleration, balance. Not mood adjectives: things a camera could verify.
3. **Write beats, not a synopsis** — timestamps or a short action sequence when timing/reveals matter; a clip should have a beginning, a turn/obstacle, and a payoff inside its ~10 seconds.
4. **Generate sound with the scene** — dialogue, ambience, music, foley are part of the shot design, specified in the brief, synchronised to visible actions (see §3.5).
5. **Lock exact counts and identities** — state which subjects, faces, objects, and spatial relationships must remain stable; counts are stated exactly and redundantly (see §3.3).
6. **Protect continuity explicitly** — name what must not drift: face, product geometry, layout, wardrobe, background. Continuity is a Preserve clause, not a hope.

### 2.5 Classify by the production problem; one primary workflow

Each case gets exactly one primary workflow, chosen by a removal test: "Choose the category whose defining instruction would most change the result if removed." The six workflow families (taxonomy doc + workflow-copy):

1. **Physical Motion & Temporal Consistency** — weight, contact, acceleration, balance, continuity over time are the main test.
2. **Animals, Counting & Subject Continuity** — animal identity, exact subject count, anatomy, spatial relationships stable through motion.
3. **Native Audio, Dialogue & Foley** — dialogue, acting, ambience, music, or synchronised sound is essential to the result. *(No cases.)*
4. **Camera Language & Immersive POV** — camera path, framing, perspective, reveals, first-person immersion carries the shot.
5. **Commercial Story Beats & Product Motion** — product/offer drives a planned beat sequence and a deliberate finishing frame; brief should make product, audience, beats, motion plan, finishing frame clear.
6. **Stylized Animation & Educational Motion** — a defined medium, transformation rule, graphic-motion system, or explanatory sequence is the reusable core. *(No cases — the Bernoulli stop-motion case, the obvious fit, is filed under Physical Motion instead.)*

Reusable beyond this repo: the removal test is a good way to name what a given prompt is actually testing, and therefore which clause to protect when adapting it.

### 2.6 Evidence discipline (the repo's second real contribution)

- A case is only publishable as a bundle: complete shot brief + canonical creator source + original attribution + direct playable video (or trustworthy preview) + input mode + explicit model evidence + one primary workflow. Still-image-only evidence is rejected; a static thumbnail cannot stand in for a video case.
- **Provenance honesty**: verbatim creator prompt vs completed-from-thread vs source-backed reconstruction must be labelled; reconstructed language must never be presented as a verbatim source prompt; editorial completion must be labelled. (The data does carry `prompt_source` per record — but the README renders reconstructions under the heading "Source prompt", which undercuts this; see §8.)
- **Popularity is not evidence**: "A low-engagement post with a complete prompt and useful video can outrank a viral showcase with no reproducible direction." Featured selection criteria: reproducibility, motion clarity, production usefulness.
- Keep the source's dialogue, timing, camera, audio, subject-count, and continuity constraints *exactly* when the source provides them — don't normalise away the load-bearing details.
- One source post may contain several distinct clips; records are unique only when media URL *and* prompt differ (dedupe key = source + media identity, plus normalised-text fingerprint and optional visual hash).
- Don't invent version numbers, a public API, or general-availability status; keep known model limitations visible (audio sync, fast-motion physics) instead of marketing past them.
- Rights: attribution stays attached to every case; creators can request correction/removal via issue.


## 3. Technique patterns inside the case prompts

The 9 prompts are the worked examples. Patterns below are extracted from their actual phrasing; quoted fragments are verbatim.

### 3.1 Format and duration framing

- Duration up front, in words or figures, tied to a single continuous moment: "one continuous approximately ten-second moment", "Create a bright ten-second tabletop commercial", "Create a 12-second stop-motion educational video", "Create an 8-second photorealistic nature video".
- Durations used: 8s (×2), ~10s (×4), 12s (×1); two prompts state none (panda one-liner, pond walk). No aspect ratio is ever stated — the template's `[DURATION + ASPECT RATIO]` slot is only half-used in practice.
- Medium/register declared early: "photorealistic", "authentic home-video look", "stop-motion", "tabletop commercial", "Photorealistic, natural lighting and physics, believable real-world footage. Not a cartoon, not stylized."

### 3.2 Observable motion and physical consequence

- Action verbs with contact and consequence: elephant "fills the back of the room without breaking the walls or furniture; its trunk reaches forward"; panda "loses balance and rolls naturally… settles on the grass"; courier "vaults a low barrier, and slides to a stop"; lemonade "continuous liquid stream, rising bubbles, realistic refraction… small splashes"; Bernoulli props moved "in small tactile increments".
- Physics nouns named as constraints: "believable contact shadows", "consistent elephant scale", "realistic inertia", "believable contact with the ground", "soft fur motion", "wet-ground geometry", "motion blur", "natural eyelines".
- Reaction beats directed like blocking: guests "notice it and react with restrained surprise, then laughter" — a two-step emotional beat, restrained first, which reads as realism direction.

### 3.3 Locking counts and identities (the strongest repeated pattern)

The duckling prompt is the canonical specimen — count stated four ways in four sentences: "exactly FIVE ducklings" (capitalised), "exactly five ducklings in total — the same five throughout the entire video", "Never add, remove, duplicate, or change the number of ducklings", "keep all five visible and consistent from start to finish". The official short version compresses the same logic: "exactly five ducklings… Never add, remove, or duplicate a duckling."

Generalised pattern: **state the count → state sameness over time → forbid add/remove/duplicate → require continuous visibility**. Variants elsewhere:
- Six guests + "no duplicated guests, no changing table layout" (elephant).
- Counting as action: juggler "juggles three oranges, adds a fourth, drops them all" — the count change *is* the plot.
- Garnish count locked during a pour: "without changing the bottle or garnish count… no duplicate fruit" (Blush Fizz).
- Identity lock: "Keep the panda's facial features, fur pattern, body proportions, and eye line consistent through every movement"; "Keep the same subject, clothing, architecture, lighting, and wet-ground geometry throughout one continuous shot"; "Keep every prop materially consistent".

### 3.4 Beats: beginning / obstacle-or-turn / payoff

- Explicit arc language: "a clear beginning, turn, and payoff" (juggle), "a clear beginning, obstacle, and payoff" (ducklings), "clear beginning, obstacle, and resolution" (editorial description).
- Commercial three-shot structure with cut points named: "Open on… Cut to a side macro shot as… Finish on a close hero shot…" — opening frame, process shot, branded finishing frame. The taxonomy generalises this: commercial brief = product + audience + beat sequence + motion plan + deliberate finishing frame.
- Educational sequence as state changes: wide-spaced arrows "LOW SPEED / HIGH PRESSURE" → channel compresses, arrows faster, cards swap to "HIGH SPEED / LOW PRESSURE" → strips lift → ball hovers. Each beat is a visible prop state, not narration.
- Delayed-action device: the fifth/smallest duckling struggles, then succeeds — one subject's delay creates the whole arc while the group holds still as a continuity reference.

### 3.5 Sound design in the brief

Every prompt except the panda one-liner specifies audio; the pattern is **room tone/ambience bed + specific foley tied to visible actions + one payoff sound**:

- Elephant: "room tone, quiet cutlery, chair movement, and a soft elephant breath" — ambience plus social foley plus the impossible subject's breath as the tell.
- Juggle: "AUDIO: quiet room tone with crisp foley" (labelled clause, minimal).
- Ducklings: "soft webbed footsteps, tiny chirps, room tone, a small scrape at the curb, then a bright chirp when the last duckling succeeds" — foley sequenced to beats, final chirp = payoff marker.
- Pond: "the faint trickle of unfrozen water, a soft breeze through the reeds, distant snow-muffled stillness, and gentle footsteps in the snow" — layered ambience, no music, no dialogue.
- Blush Fizz: "crisp pour and fizz sounds" — product foley only.
- Bernoulli: "gentle tick-and-whoosh Foley" — sound matched to the stop-motion medium.
- Panda (reconstruction): "light wind, grass rustle, small impacts, and a quiet panda vocalization".
- Courier probe: "Sync footsteps, fabric movement, water splashes, and the bell with visible actions" — explicit sync instruction, each sound bound to a visible event; the ringing bicycle bell is planted in the action sentence ("slides to a stop beside a ringing bicycle bell") so the sound has a visible source.
- No case uses dialogue or music, despite the template's `[DIALOGUE + FOLEY + AMBIENCE]` slot and a whole Native Audio/Dialogue category. The only dialogue example in the repo is a synthetic test fixture (see §5).

### 3.6 Camera language

- One continuous shot as default: "One continuous eye-level shot with subtle handheld drift", "one continuous approximately 10-second moment", "one continuous meadow shot", "throughout one continuous shot". Cuts are used only where the format demands them (commercial, educational) and are then named explicitly ("Cut to…").
- Handheld imperfection as realism cue: "subtle handheld drift", "slightly imperfect handheld framing with natural shake", "natural handheld walking camera", "stabilized handheld camera move with believable inertia", "natural handheld gait" (official pond version). Note the paired restraint: handheld but *subtle/slightly* imperfect.
- Framing + move in one phrase: "medium close-up… then follow with a low, slightly wider camera move"; "side macro shot"; "close hero shot"; "locked overhead and close side angles"; "smooth product-camera motion"; "first-person point of view strolling along the edge…".
- POV immersion built from gait + ambience + reflections, not camera moves: the pond prompt has no move verbs at all beyond strolling; immersion comes from footsteps, lamplight on water, falling snow.

### 3.7 Text, labels, and readable graphics

- Exact strings in quotes, locked: 'the exact words "BLUSH FIZZ" and "SPARKLING LEMONADE" readable and unchanged'; "the same fictional logo in the lower right" (position specified); "no warped label, no extra text".
- Educational labels as props: cards marked "LOW SPEED / HIGH PRESSURE" swapped for "HIGH SPEED / LOW PRESSURE"; "clean English labels… no extra equations, no warped text".
- Fictional brand invention to avoid trademark issues: "a fictional sparkling pink lemonade named…".

### 3.8 The Avoid / negative tail

Most reconstruction prompts end with a compact negative list naming the expected failure modes for that shot (full consolidated list in §7). Pattern: positives first (preserve/keep), negatives last, each negative tied to a specific drift risk of that scene — not a generic quality incantation. The exact official prompts are much sparer: the panda one-liner has no negatives at all, which the repo itself frames as a study in how little direction a strong single action needs ("body continuity, contact physics, fur, and natural outdoor camera response" from 11 words).

### 3.9 Minimal vs maximal briefs (the repo's implicit spectrum)

- Minimal pole: "A baby panda tumbling head over heels down a small grassy slope." One subject, one action, one setting — the template's first sentence only.
- Maximal pole: Blush Fizz / Bernoulli / elephant reconstructions (~130–170 words): format, set dressing inventory, count/identity locks, cut structure, camera, light, audio, negative tail.
- The repo's stated method (§2.3) says start at the minimal pole and add clauses only against observed failures; the maximal prompts are best read as *post-hoc constraint inventories* — a checklist of everything that had to stay true in the finished clip — which is exactly how they are useful as templates.

## 4. Workflows, checklists, and quality gates in the docs/code

### 4.1 Contribution / evidence checklist (CONTRIBUTING + issue template + Twitter policy)

Submission fields (submit-prompt.yml): prompt title ("Name the production pattern, not only the subject" — placeholder example: "Low tracking chase with timed tunnel audio"), full prompt ("Include action, camera, timing, audio, and continuity instructions actually used"), description ("what the case teaches and when the pattern is useful"), model version, input mode (text-to-video / image-to-video / video editing / video extension), primary workflow, playable video URL, optional preview image, original author + profile link, canonical source link, source date, prompt provenance (verbatim / completed from thread / source-backed reconstruction), and three required attestations (preserved creator+source; right to submit own additions under CC BY 4.0; reconstructed text identified honestly).

Review gates: traceability, prompt integrity, production value, playable video evidence, workflow fit, duplicate source/text/media. Hard rejects: still-image-only evidence, launch announcements, generic mentions, unrelated models, hidden prompts, duplicate media. Editorial rule: popularity ≠ evidence (§2.6).

Note a real inconsistency: the issue template's six workflow options (Camera Direction & Shot Design; Dialogue, Performance & Native Audio; Product Motion & Commercial Spots; Image-to-Video & Subject Continuity; Stylized Motion & Visual Effects; Video Editing, Restyling & Scene Control) do **not** match the six published categories, and `sync-approved-to-data.ts` maps them to category ids 61–66 with non-matching slugs — an approved submission would fail the validator's id/slug match. The intake taxonomy and the published taxonomy have drifted apart.

### 4.2 X discovery policy (TWITTER_QUALITY_POLICY.md)

X is a discovery surface, not an import source; raw API results stay local/ignored, credentials never enter Git. Search matrix rotates: `Muse Video prompt`, `Muse Video native audio`, `Muse Video camera`, `Muse Video motion`, `Muse Video dialogue`, `Muse Video ad`, plus official-account/thread queries; search replies and quoted posts when the visible post points elsewhere for the prompt. Publication record must keep: source ID, publication date, creator, prompt provenance, model evidence, direct video URL, workflow, curation notes.

### 4.3 Scoring model (scripts/utils/prompt-quality.ts) — encoded editorial judgement

Candidate scoring (accept ≥65, review ≥50, else reject):
- Reusable-prompt signal +30: text matches `prompt:` / "prompt below/in replies", or a labelled directing clause (`camera:|shot:|dialogue:|audio:|duration:|image-to-video:`).
- Length: ≥120 chars +20, ≥50 +12, ≥20 +5.
- Visual result attached +20; none −30 and hard reject. Retweet −30 and hard reject (original source only).
- Engagement is deliberately weak: likes/bookmarks/views together cap at +18 — popularity can support but never carry a case.
- Promotional announcement without a prompt signal −25; generic short model mention −20.
- Missing explicit Muse Video evidence or missing prompt signal caps decision at "review"; naming a different video model (Veo/Kling/Seedance/Sora/Hailuo/Runway/Luma) without Muse Video evidence = reject.

Stored-record scoring (publish gate ≥55, hard failures = reject regardless): honest provenance label, verified model evidence string, canonical X source URL, visual evidence, author attribution, exactly one workflow, prompt ≥10 chars. Points favour direct public prompt provenance (+25) over reconstruction (+15), and longer prompts (≥600 chars +25 … ≥30 +12) — i.e. the code literally rewards constraint-rich briefs, in tension with the start-simple doctrine.

Duplicate discipline: normalised text fingerprint (NFKC, lowercase, URLs stripped, punctuation collapsed), tweet-id set, media-URL set (query string stripped); validator additionally checks duplicate IDs/titles/prompts, shared media URLs, source+media identity, and optionally downloads media for ffmpeg visual-hash comparison. Same post + different media = distinct case; same media = duplicate even under a different post.

### 4.4 Localisation invariants (I18N_QUALITY_REPORT.md + validator)

English is the source of truth; 13 locales, each required to carry title + description + full prompt content for every record; localised pages show the translation and retain the English source prompt collapsibly. Invariants that must survive translation untouched: exact subject counts, dialogue, time cues, aspect ratios, URLs, creator names, bracketed production placeholders, model IDs, timecodes, character names. Validator rejects: missing IDs, empty fields, exact-English fallbacks (title/description/content identical to English), duplicate sources/media. Script-family checks guard against Cyrillic/Arabic/CJK/Kana/Hangul leakage into unrelated languages.

Reality check against the data: for records 3, 8, and 9, all 13 localisations keep the English prompt verbatim behind a localised prefix (e.g. zh: "为保持执行结果一致，标准提示词保留英文；下面是本地化意图摘要：" = "To keep execution results consistent, the standard prompt stays in English; below is a localised intent summary:") — a deliberate keep-English-for-execution choice that the prefix makes honest, but which contradicts the report's "full prompt translation / no English fallback" claim, and record 3's localised *title* in every language ("Official preview: synced audio and fast-motion continuity" and translations) does not match its English title (the orange-juggle case) at all — it appears to be a leftover from an earlier record assignment. Extended-locale titles for record 3 were left in English entirely.

### 4.5 Publication pipeline (LOCAL_DEVELOPMENT.md + workflows)

Reviewed records go in `data/prompts.json`; official cases stay separate in `data/official-cases.json`; READMEs are generated (`pnpm run generate` = validate then generate) and must be committed together with data + generator changes. Release gates: `pnpm run generate`, `pnpm test`, `pnpm run typecheck`, `pnpm run audit:duplicates` for media-level audit. README auto-regenerates every 4 hours via GitHub Actions. Raw API responses belong in ignored `data/research/`; never commit API keys, cookies, proxy config, or bulk search caches.

### 4.6 Known limitations the repo insists on keeping visible

Muse Video is a preview, not generally available, no public API claimed; Meta-acknowledged gaps in audio-video synchronisation and physically accurate fast motion. The courier "capability probe" case (id 9) is explicitly built to test exactly those weak points: prompt adherence, visual fidelity, temporal consistency, audio sync, fast-motion physics in one sprint/vault/slide shot.


## 5. Synthetic example prompts hidden in the test fixtures

Two invented briefs in `scripts/utils/prompt-quality.test.ts` are the repo's only dialogue/performance examples — worth extracting because the case library itself has none:

1. Dialogue + ambience layering + timed sound cue: "Slow dolly toward the performer as she delivers one quiet line. Keep her face stable, place rain ambience behind the dialogue, and time a distant thunder hit to the final glance." (Technique: camera move bound to line delivery; ambience explicitly *behind* dialogue in the mix; one sound effect timed to a facial beat.)
2. Labelled-clause format: "Video prompt: A courier runs through a rain-soaked alley. Camera: low tracking shot, then a sharp orbit at the corner. Audio: footsteps, rain, one passing train. Preserve the red jacket and facial identity." (Technique: Camera/Audio/Preserve labels; two-part camera move with the turn placed at a spatial landmark; one passing-train sound as scene punctuation; wardrobe colour as identity anchor.)
3. Issue-template placeholder title as a pattern-naming example: "Low tracking chase with timed tunnel audio" — title = camera move + action + audio device, not subject.

## 6. Every case

All 9 prompt records, in data order. "Provenance" is the repo's own `prompt_source` label — critical context: only ids 2, 3, 5 are exact official prompts. Format for all: text-to-video, no reference images, English prompt, playable X video linked in README. All sources published 2026-07-07.

### Case 1 — Elephant at an Awkward Dinner Party (featured; Physical Motion)
- Subject/format: full-size photorealistic elephant inside a small formal dinner party; one continuous eye-level shot; comic scale/occlusion/reaction test.
- Provenance: `editorial_reconstruction_from_official_preview` (maintainer-written from the clip, not Meta's prompt).
- Creator: Alexandr Wang (@alexandr_wang), https://x.com/alexandr_wang/status/2074556839782416555
- Prompt:
> A photorealistic elephant stands improbably inside a small, warmly lit dining room during a formal dinner party. Six adults sit around a table with roast dinner, candles, flowers, and wine glasses. The elephant fills the back of the room without breaking the walls or furniture; its trunk reaches forward as the guests notice it and react with restrained surprise, then laughter. One continuous eye-level shot with subtle handheld drift, natural eyelines, believable contact shadows, consistent elephant scale, warm practical lamps, room tone, quiet cutlery, chair movement, and a soft elephant breath. No cuts, no duplicated guests, no changing table layout.
- Why it works / what it teaches: impossible subject disciplined by ordinary continuity — exact guest count, set-dressing inventory, "without breaking the walls or furniture" as a physical-consequence constraint, two-step reaction beat (restrained surprise → laughter), practical-light warmth, social foley + elephant breath, negative tail aimed at the three likeliest drifts (cuts, duplicated guests, layout change).

### Case 2 — Baby Panda Tumbles Down a Grassy Slope (featured; Animals/Counting)
- Subject/format: baby panda tumbling head-over-heels down a grassy slope; animal body-continuity/contact-physics specimen.
- Provenance: `exact_official_prompt`.
- Creator: Meta Superintelligence Labs (@AIatMeta); canonical source is the same Alexandr Wang post as Case 1.
- Prompt:
> A baby panda tumbling head over heels down a small grassy slope.
- Why it works: the minimal pole of the repo's spectrum — one subject, one unambiguous action, one setting, no camera/audio/negative clauses. Editorial note frames it for studying body continuity, contact physics, fur, and natural outdoor camera response. Direct evidence that a single clear physical action can carry a clip without constraint stacking.

### Case 3 — Four-Orange Juggle With a Comic Payoff (featured; Physical Motion)
- Subject/format: man juggles three oranges, adds a fourth, drops all, bows; ~10s continuous, gentle slow motion, morning light.
- Provenance: `exact_official_prompt`.
- Creator: Meta AI (@AIatMeta), https://x.com/AIatMeta/status/2074600027733860758
- Prompt:
> A man juggles three oranges, adds a fourth, drops them all, and takes a bow anyway. Warm natural morning light, gentle slow motion. A single continuous approximately 10-second moment with a clear beginning, turn, and payoff. AUDIO: quiet room tone with crisp foley. Photorealistic, natural lighting and physics, believable real-world footage. Not a cartoon, not stylized.
- Why it works: complete arc in one sentence (competence → escalation by count → failure → performance payoff); count change as plot; duration + continuity + arc named explicitly; labelled minimal audio clause; register lock at the end ("believable real-world footage. Not a cartoon, not stylized.").

### Case 4 — Exactly Five Ducklings Climb a Step (Animals/Counting)
- Subject/format: mother duck leads five ducklings to a curb; the fifth/smallest struggles, then hops up; ~10s continuous home-video look, indoor lamplight.
- Provenance: `official_prompt_completed_from_visible_excerpt` (official excerpt completed by maintainers).
- Creator: Meta AI (@AIatMeta), same source post as Case 3.
- Prompt:
> A mother duck leads a line of exactly FIVE ducklings toward a curb; the fifth and smallest duckling struggles at the step, then hops up to rejoin the others. There are exactly five ducklings in total — the same five throughout the entire video. Never add, remove, duplicate, or change the number of ducklings; keep all five visible and consistent from start to finish. Cozy indoor lamplight, authentic home-video look, slightly imperfect handheld framing with natural shake. One continuous approximately 10-second moment with a clear beginning, obstacle, and payoff. Audio: soft webbed footsteps, tiny chirps, room tone, a small scrape at the curb, then a bright chirp when the last duckling succeeds.
- Why it works: the repo's canonical count-lock (§3.3) plus delayed-subject arc, imperfect-handheld realism cue, and beat-sequenced foley ending in a payoff chirp. Best single specimen of count + continuity + audio-as-storytelling combined.

### Case 5 — Night Walk Beside a Half-Frozen Pond (Camera/POV)
- Subject/format: first-person night stroll beside a half-frozen pond in falling snow; immersive POV, no subject, no dialogue.
- Provenance: `exact_official_prompt`.
- Creator: Meta AI (@AIatMeta), same source post as Case 3.
- Prompt:
> First-person point of view strolling along the edge of a small half-frozen pond in a snowy suburban park at night. Snow-dusted reeds and cattails line the bank; fresh snow falls gently. Warm orange lamplight reflects softly on the dark open water. Serene and peaceful, with quiet nature sounds: the faint trickle of unfrozen water, a soft breeze through the reeds, distant snow-muffled stillness, and gentle footsteps in the snow. Natural handheld walking camera, cinematic, meditative.
- Why it works: POV carried by gait, reflections, and layered quiet ambience rather than camera moves; one warm/cold colour contrast (orange lamplight on dark water); mood words ("serene", "meditative") allowed because the observable details are already specified.

### Case 6 — Blush Fizz Sparkling Lemonade Product Film (featured; Commercial)
- Subject/format: 10s tabletop commercial for a fictional sparkling pink lemonade; three named shots (ice-bed open → side macro pour → hero finish); no people.
- Provenance: `english_production_reconstruction_from_official_preview`.
- Creator: Ishan Misra (@imisra_), https://x.com/imisra_/status/2074600764451041536
- Prompt:
> Create a bright ten-second tabletop commercial for a fictional sparkling pink lemonade named "BLUSH FIZZ". Open on a cold glass bottle lying diagonally in crushed ice with lemon halves, raspberries, mint leaves, pale rose petals, and condensation beads. Keep the cream label and the exact words "BLUSH FIZZ" and "SPARKLING LEMONADE" readable and unchanged. Cut to a side macro shot as the bottle tilts and pours translucent blush-pink lemonade into a clear highball glass filled with ice, lemon slices, raspberries, and mint. Show a continuous liquid stream, rising bubbles, realistic refraction, wet glass, and small splashes without changing the bottle or garnish count. Finish on a close hero shot of the full sparkling glass with a lemon wheel, raspberry, mint sprig, and the same fictional logo in the lower right. Soft pink and mint studio set, high-key diffused light, shallow depth of field, smooth product-camera motion, crisp pour and fizz sounds, no hands or people, no warped label, no extra text, no duplicate fruit.
- Why it works: the commercial template fully instantiated — fictional brand, exact label text locked and positioned, liquid/bubble/refraction physics named, garnish count locked across cuts, deliberate finishing hero frame, product foley, negative tail (hands/people, warped label, extra text, duplicate fruit). Best product-motion specimen in the repo.

### Case 7 — Bernoulli Principle Explained With Stop-Motion Airflow (featured; filed under Physical Motion)
- Subject/format: 12s stop-motion educational tabletop; paper arrows, pressure cards, narrow channel, lightweight ball, two suspended paper strips.
- Provenance: `english_production_reconstruction_from_official_preview`.
- Creator: Ishan Misra (@imisra_), same source post as Case 6.
- Prompt:
> Create a 12-second stop-motion educational video explaining the Bernoulli principle on a handcrafted classroom table. Use paper arrows, labeled pressure cards, a narrow paper channel, a lightweight ball, and two suspended paper strips. Begin with a top-down view of slow airflow and wide-spaced arrows marked "LOW SPEED / HIGH PRESSURE." Compress the channel so the arrows move faster and replace the cards with "HIGH SPEED / LOW PRESSURE." Cut to the two paper strips lifting toward each other as air passes between them, then show the lightweight ball hovering in a rising stream. Keep every prop materially consistent and move it in small tactile increments. Warm desk lamp, paper texture, clean English labels, locked overhead and close side angles, gentle tick-and-whoosh Foley, no hands, no extra equations, no warped text.
- Why it works: abstract concept converted to readable physical props; each beat is a prop state change (spacing, speed, card swap, strips lifting, ball hovering); medium discipline ("small tactile increments", paper texture, locked angles); label text exact; negatives block the usual failure modes (hands, extra equations, warped text). Note: despite being the clearest Stylized/Educational fit, it is categorised as Physical Motion — that category is empty.

### Case 8 — Baby Panda Tumble With Facial Continuity (Physical Motion)
- Subject/format: 8s photorealistic nature video; panda tumbles down a meadow slope, settles, looks to lens; medium close-up opening to low wider follow.
- Provenance: `official_preview_reconstruction` (source-backed reconstruction; the clip is a different media item from Case 2's).
- Creator: Chris (@ChrisGPT), https://x.com/ChrisGPT/status/2074559584560410878
- Prompt:
> Create an 8-second photorealistic nature video of a baby panda tumbling gently down a soft grassy slope in a bright meadow. Keep the panda's facial features, fur pattern, body proportions, and eye line consistent through every movement. Start with a medium close-up as it loses balance and rolls naturally, then follow with a low, slightly wider camera move as it settles on the grass and looks toward the lens. Preserve one continuous meadow geography, stable daylight, believable contact with the ground, soft fur motion, and realistic inertia. Use clean natural ambience: light wind, grass rustle, small impacts, and a quiet panda vocalization. No cuts, morphing, duplicated animals, floating limbs, text, subtitles, or watermarks.
- Why it works: the maximal counterpart to Case 2's one-liner — same action, every continuity surface named (face, fur pattern, proportions, eyeline, geography, daylight), two-stage camera (close → low wider follow), ending eyeline to lens as payoff, ambience bed, full negative tail. Pairing Cases 2 and 8 is the repo's best implicit lesson in what constraint clauses add.

### Case 9 — Official Capability Probe: Native Audio and Temporal Continuity (Physical Motion)
- Subject/format: 8s photorealistic stress test; courier sprints through rain-slick plaza, vaults barrier, slides to stop beside ringing bicycle bell; one continuous stabilized-handheld shot.
- Provenance: `official_capability_reconstruction`.
- Creator: AI at Meta (@AIatMeta), https://x.com/AIatMeta/status/2074577662840832382
- Prompt:
> Create an 8-second photorealistic video that tests prompt adherence, visual fidelity, temporal consistency, audio-video synchronization, and physically accurate fast motion. A courier sprints through a rain-slick urban plaza, vaults a low barrier, and slides to a stop beside a ringing bicycle bell. Keep the same subject, clothing, architecture, lighting, and wet-ground geometry throughout one continuous shot. Sync footsteps, fabric movement, water splashes, and the bell with visible actions. Use a stabilized handheld camera move with believable inertia, contact, and motion blur. No cuts, duplicated limbs, geometry drift, invented captions, or watermarks.
- Why it works: a deliberate probe of the model's stated weak points (fast-motion physics, audio sync); action chain with three distinct locomotion modes (sprint/vault/slide); sound sources planted visibly (bell) then sync instructed per sound; continuity list covers subject, wardrobe, architecture, light, ground geometry; negatives name fast-motion failure modes (duplicated limbs, geometry drift).

### Official Preview Cases (data/official-cases.json) — the 5 short versions

Same clips as Cases 1–5, presented first in the README with shorter prompt text. Only Case 2's text is identical to its prompt record; the others are compressed or differently-worded versions, which is itself instructive — the repo keeps a short "official" form and a long "production" form of the same shot:

1. Elephant: "Editorial reconstruction from the official preview: keep a full-size elephant, six guests, table setting, room geometry, reactions, and warm practical light coherent in one comic dinner-party shot." (Honestly prefixed as a reconstruction.)
2. Panda: identical one-liner to Case 2.
3. Juggle: "A man juggles three oranges, adds a fourth, drops them all, and takes a bow anyway. Warm natural morning light, gentle slow motion, one continuous approximately ten-second moment, quiet room tone, and crisp foley." (Drops the arc/register clauses of Case 3.)
4. Ducklings: "A mother duck leads exactly five ducklings toward a curb; the fifth struggles, then hops up to rejoin the same group. Never add, remove, or duplicate a duckling." (Count-lock core only.)
5. Pond: "First-person night walk beside a half-frozen pond in falling snow, with warm lamplight on dark water, natural handheld gait, footsteps, breeze, reeds, and quiet winter ambience." (Adds "natural handheld gait", compresses ambience.)


## 7. Consolidated negative / Avoid list

Every negative instruction in the repo, grouped by failure mode. Pattern to copy: positives (Keep/Preserve) first, then a short tail of scene-specific negatives — never a generic quality list.

- **Cuts/continuity breaks:** "No cuts" (Cases 1, 8, 9); implied by "one continuous … moment/shot" (Cases 1, 3, 4, 8, 9).
- **Duplication:** "no duplicated guests" (1); "Never add, remove, duplicate, or change the number" (4); "no duplicate fruit" (6); "duplicated animals" (8); "duplicated limbs" (9).
- **Layout/geometry drift:** "no changing table layout" (1); "geometry drift" (9); "without breaking the walls or furniture" (1); "without changing the bottle or garnish count" (6).
- **Identity/morphing:** "morphing" (8); "floating limbs" (8).
- **Text failures:** "no warped label, no extra text" (6); "no extra equations, no warped text" (7); "text, subtitles, or watermarks" (8); "invented captions, or watermarks" (9).
- **Unwanted humans:** "no hands or people" (6); "no hands" (7).
- **Register drift:** "Not a cartoon, not stylized" (3).
- **Editorial negatives (what not to publish/claim):** still-image-only evidence; launch announcements; generic model mentions; unrelated models; hidden prompts; duplicate media; invented version numbers / public API / general availability; reconstructed text presented as verbatim; popularity treated as evidence; credentials or raw API responses in Git.

## 8. Marketing, funnel, and filler — flagged

- **ImagineVid funnel is the point of the repo.** Every case ends with "Use this prompt on ImagineVid" linking to https://imaginevid.io/reference-video (9 CTAs in the English README, 12 imaginevid.io links total per README × 14 languages). The "Build with Muse Video" section is a comparison table (repo = evidence library vs ImagineVid = generation workflow) whose function is conversion. FAQ is honest that these are creation-workflow links, "not a claim that ImagineVid currently serves Muse Video" — i.e. the funnel sells a reference-to-video workflow for a model that is not yet generally available.
- **"Community" framing overstates the contents.** "Featured Community Prompts" / "Community Prompt Cases" contain zero independent community cases: 8 of 9 records are Meta/Alexandr Wang/Ishan Misra official-preview material and the ninth (Chris) is a reconstruction of the same preview. "Creator Credits (4)" pads one @AIatMeta account into three display names.
- **"Source prompt" heading overstates provenance.** Six of nine prompts are maintainer reconstructions/completions, but the README presents all under "Source prompt" / "Official source prompt (English)"; the honest provenance label exists only in `data/prompts.json` (`prompt_source`) and in the descriptions' wording. Anyone copying prompts from the README alone would believe reconstructions are Meta's actual prompts.
- **14-language surface is scale theatre relative to content:** ~49k words of Markdown to publish 9 prompts, with the i18n quality report claiming fuller translation coverage than the data shows (records 3/8/9 keep English prompt text in all 13 locales; record 3's localised title is wrong in every language). Badges, star-history/"Repository Growth" section, Awesome-list badge, and the 4-hourly auto-regeneration are growth machinery, not content.
- **Category theatre:** six workflow families are defined and translated into 14 languages, but two (Native Audio/Dialogue, Stylized/Educational) have no cases, and the one obvious educational case is filed elsewhere. The issue-template taxonomy doesn't match the published taxonomy (§4.1).
- **What is genuinely not filler:** the template + doctrine (§2), the evidence/provenance policy (§2.6, §4), the scoring model's anti-hype weighting, and the case prompts as phrasing specimens — especially the count-lock, audio-beat, and negative-tail patterns.

## 9. Chinese-language internal docs (AGENTS.md files) — translated substance

The per-directory `AGENTS.md` files are internal maintainer maps, mostly in Chinese. Anything technique-bearing, translated:

- Root: repo is ImagineVid's Muse Video official-preview prompt / playable-case / directing-workflow repository. Product boundary: Muse Video = Meta model previewed July 2026, not yet formally open; do not fabricate version numbers, developer APIs, or general availability. Official capability facts only from Meta first-party material; product CTAs must point to the real `https://imaginevid.io/reference-video` and verified language routes — never guess site paths from names. Current public cases come from Meta's official preview posts; one post may contain multiple independent videos, but each record must be distinguished by media URL.
- Content rules: every case keeps full shot brief, canonical source, author, direct playable URL, input mode, one primary workflow. English is the data source of truth; 13 non-English READMEs use human-reviewed translations and retain the English original for verification. X search is for discovery only; raw responses and credentials must not enter Git; static images cannot serve as video-case evidence. Model limitations must be retained truthfully, including Meta's stated audio-sync and fast-motion physics gaps.
- Release gates: run generate + test + typecheck; media-level duplicate audit when needed; README is a generated artifact — data, generator, and all language READMEs in the same commit.
- `data/`: categories = six workflow families with 14-language human-translated names; official-cases = 5 Meta first-party preview cases with official prompts and playable evidence; prompts = (says 8) official-source reusable prompts distinguished by media URL; localizations split core (es/de/fr/ja/ko/zh) vs extended (pt/it/ar/nl/ru/tr/pl); `research/` is an ignored local search cache.
- The remaining AGENTS.md files are file maps (docs, scripts, utils, locales, public, .github) with no additional technique; each ends with a protocol note to update the header and check the parent AGENTS.md when changing files. TS file headers follow the same convention: [INPUT] / [OUTPUT] / [POS] / [PROTOCOL] in Chinese.

## 10. Reusable synthesis for merging (derived, labelled as such)

Distilled from the above; wording is this extraction's, patterns are the repo's:

1. **Brief skeleton:** `[duration + aspect]. [subject + visible action + setting]. Camera: [framing + move]. Beats: [beginning → turn/obstacle → payoff]. Audio: [ambience bed + action-synced foley + payoff sound]. Preserve: [identity/count/layout/text]. Avoid: [scene-specific failure modes].`
2. **Adaptation rule:** swap scene variables (subject, setting, line, product); preserve directing logic (camera path, beat structure, sound plan, continuity rules).
3. **Iteration rule:** start with one action + one camera idea; add timing/audio/preservation clauses only against a visible need; change one variable per generation.
4. **Count-lock formula:** exact count (emphasised) → same N throughout → never add/remove/duplicate/change → all N visible and consistent start to finish.
5. **Continuity inventory:** face/fur/wardrobe, product geometry + exact label text, layout/geography, light, counts — name each surface that must not drift, then mirror the likeliest drifts in a short Avoid tail.
6. **Audio formula:** room tone/ambience bed + foley bound to visible actions (plant the sound source in frame, e.g. the ringing bell) + one payoff sound on the final beat; dialogue (from test fixture) sits in front of ambience, with one effect timed to a facial beat.
7. **Realism cues used:** subtle/slightly-imperfect handheld, natural eyelines, contact shadows, practical light, home-video register, restrained-then-released reactions, believable inertia/motion blur — imperfection dosed with restraint words ("subtle", "slightly", "gentle").
8. **Case-evidence standard:** prompt + playable result + creator + canonical source + model evidence + input mode + one primary workflow (chosen by the removal test) + honest provenance label (verbatim vs completed vs reconstruction); popularity never substitutes for a reproducible brief.

## 11. Reading inventory (what this extraction is based on)

- All 31 Markdown files: English README in full; 13 translated READMEs verified as structural mirrors (same headings/CTAs/fences; zh read for headings and case titles, which surfaced the record-3 title mismatch); 6 docs in full; 10 AGENTS.md maps in full.
- All 5 data JSON files parsed in full: 9 prompt records (all fields incl. provenance, authors, sources, categories), 5 official cases, 7 category entries, 13×9 localisations (titles/descriptions/content checked programmatically; zh contents read, English-fallback prefixes verified across all locales).
- YAML: both issue templates and labels.yml in full; 4 workflow files surveyed (triggers/commands).
- TypeScript where it encodes prompt data/templates/policy: `utils/locales/core.ts` English copy pack (source of the doctrine text), `utils/workflow-copy.ts`, `utils/translation-types.ts`, `utils/prompt-quality.ts` (scoring/gates in full), `utils/prompt-quality.test.ts` (synthetic example prompts), `validate-data.ts` and `sync-approved-to-data.ts` (gates, taxonomy mapping), markdown-generator test names. Pure app/rendering code (markdown-generator body, prompt-repository, media-reference, i18n facade, score/sync plumbing, locale packs beyond English) surveyed by grep/structure, not line-read, as it contains no additional prompt technique.
- LICENSE read in full. `package.json` read. Cover image not examined (editorial artwork).
