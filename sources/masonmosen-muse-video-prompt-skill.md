# Extraction: masonmosen/muse-video-prompt-skill

- **Repo:** https://github.com/masonmosen/muse-video-prompt-skill
- **License:** MIT © 2026 Mason Mosen (standard MIT text in `LICENSE`; reuse with copyright/permission notice retained, no warranty)
- **What it is:** An Agent Skill (SKILL.md + on-demand `references/` + one helper script) — a "battle-tested / production-hardened workflow" for **Muse's built-in video generation ("Muse Video")**, from prompt to final cut: six-part prompt template → generation → multi-segment stitching for >10s → frame-extraction verification → case-card sedimentation. Positioning line: "The hardest part of AI short video isn't hitting 'generate' — it's writing prompts that land, stitching long videos coherently, and keeping characters consistent."
- **Explicit non-goal:** face-lock. "No face-lock promises; work needing face-lock goes to Seedance / third-party video models (this skill will tell you so)." Fits: video prompt experiments, short generation, multi-segment long videos, prompt craft. Doesn't fit: projects needing strong face-lock.
- **Status caveat in README (dated):** text-only demo because Muse built-in video generation was "currently blocked upstream by region (403 `video_not_available`, still blocked as of 2026-12-01)" — so no new demo clip; README quotes the case library instead (Hangzhou 30.04s 9:16 full-chain case; mahjong 30s negative case). [Extractor note: this is the author's region/date claim, not a universal fact.]
- **Lineage / differentiation:** Architectural blueprint borrowed from LuoJiangYong/muse-video-skill (MIT) — "thin center + on-demand loading + deterministic scripts" — and its six-part prompt idea, with fields rewritten for this workflow; all content claimed as original, from the author's own practice. That repo is a *pre-production engine* (script/storyboard/art direction → compiled downstream model calls); this one is a *hands-on closed loop for built-in video* — write prompt, generate, stitch, verify in one place, no downstream tools required. It also slots between the author's two "CueShot" skills: `cinematic-shot-design` (upstream) and `ai-director-video-review` (downstream); see Integration below.
- **Install:** `git clone` then drop into the agent's skills directory (e.g. Claude Code `~/.claude/skills/muse-video-prompt-skill/`).

## Structure (11 markdown files + LICENSE + 1 python helper, ~30KB)

```
muse-video-prompt-skill/
├── SKILL.md                  # Entry: workflow + operating rules (Agent Skills format)
├── CONSTITUTION.md           # Design constitution: honesty / final cut / short loop / compound / lean
├── README.md                 # Bilingual EN + 简体中文 (same content both halves)
├── LICENSE                   # MIT
├── references/               # On-demand domain knowledge
│   ├── prompt-template.md    # Six-part prompt template + three variants
│   ├── model-notes.md        # Built-in Muse Video capability limits (measured 2026-10-05)
│   ├── consistency.md        # Character-consistency tactics
│   ├── dialogue.md           # Dialogue conventions (Taiwan-accented Mandarin default)
│   ├── stitch-workflow.md    # Segment → stitch → verify
│   ├── integration.md        # CueShot chain: shot-design → this → video-review
│   └── cases/                # Case library (INDEX.md + dated case cards)
│       ├── INDEX.md
│       └── cases-2026-10-05.md
└── bin/
    └── extract_frames.py     # Frame-extraction self-check script (~30 lines)
```

Note on internal consistency: the case file and README contain *later corrections* that some older reference files/INDEX rows have not caught up with — most importantly the mahjong/snapshot verdict (see Consistency + Cases). The corrected version is: **snapshot does not lock faces**. `consistency.md` item 5 and the INDEX mahjong row still carry the pre-correction claim ("three segments coherent"); treat those as superseded. INDEX also lists only 8 cases; the case file actually contains 11 (Hangzhou, face-lock four-test, Wes Anderson added later, not yet indexed).

---

## 1. Design constitution (CONSTITUTION.md) — five principles

1. **HONESTY — state the boundary before talking about results.** Hard limits of built-in video: ~10s per clip, weak face-lock, reference likeness not guaranteed, the agent cannot see the finished film or hear audio. Tell the user *before* starting; never dress limits up as "prompt technique" capability promises. Case cards record "lessons learned," not only successes.
2. **FINAL CUT — whoever finalizes the prompt owns it.** The prompt passed to the model is the user's finalized version, passed verbatim — no unauthorized rewriting, expanding, or polishing. Standing defaults (Taiwan-accented Mandarin dialogue) are the user's long-term instruction, not agent improvisation, and are labeled separately when appended.
3. **SHORT LOOP — write → generate → verify, every round shippable.** No "plan for half a month, then generate" pipeline; each round is a verifiable 10s. Each round's delivery = video file + frame-check conclusions + items awaiting user final check.
4. **COMPOUND — every experiment becomes a case.** Every experiment gets a case card: prompt points, result, drift, lesson. The case library is the skill's core asset and grows with use; "sediment new cases first, talk about optimizing the template after."
5. **LEAN — SKILL.md only routes.** SKILL.md ≤3000 characters; detail lives in `references/`; mechanical work in `bin/`. Only extract a template when a pattern is used in 3+ places; don't abstract prematurely.

## 2. Workflow (SKILL.md, 6 steps) + operating rules + output contract

**Workflow:**
1. **Shot design (optional upstream):** complex shots first go through `cinematic-shot-design` for director-style matching and shot decisions; its executable prompt becomes this workflow's prompt material. Simple requests skip it.
2. **Write the prompt:** per the six-part template in `references/prompt-template.md`; shot-design output is slotted into template fields. After user sign-off, pass verbatim to `media.generate_video` — no unauthorized rewrite/expansion. User's standing default (Taiwan-accented Mandarin dialogue) is labeled separately and appended.
3. **Generate:** text-only first/preferred. If using a reference image, first confirm the file exists and its filename is ASCII (Chinese filenames are rejected upstream with 400).
4. **Long video (>10s):** split by beats into segments, one independent prompt per segment; each later segment continues via the previous segment's `resume_from_snapshot_id` for character/scene continuity; finally ffmpeg-stitch.
5. **Verify:** every segment frame-checked with `bin/extract_frames.py` (local ffprobe/ffmpeg only, no network/credentials; manual frame extraction per template if scripts unwanted). Formal review via `ai-director-video-review` (single / variants / sequence modes; evidence chain + four-level release verdict + minimal rework). Audio, lip-sync, motion continuity: the agent cannot see/hear them — must say so explicitly and hand to user for final check.
6. **Sediment:** every experiment becomes a case card in `references/cases/` (prompt points, result, drift, lesson).

**Output contract:**
- Finished video file(s) in `workspace/prompt-experiments/<date>/`; long videos additionally deliver the stitched version, segment files retained.
- Frame-check conclusion: what landed from the prompt, what drifted, hypothesized cause of drift.
- Explicit list of items needing user final check (audio, lip-sync, motion detail) — no vagueness.

**Operating rules (7):**
1. All replies in Simplified Chinese. [Author's personal setting.]
2. Prompt is governed by user's finalized version; agent-written versions are shown to the user first, run only after confirmation.
3. No promise of face-lock, no guarantee reference likeness — model capability boundary; state it before starting.
4. ~10s per clip is a hard cap; if user wants longer, proactively offer the segment-and-stitch plan, don't just hand over one 10s clip.
5. Reference images: ASCII filenames only; `/tmp` is temporary — confirm file exists before sending.
6. After every generation, extract and actually look at frames before delivering; never call an unviewed clip "fine."
7. Never fabricate picture/sound detail under any circumstances — unverified is stated as unverified.

## 3. The six-part prompt template (references/prompt-template.md)

"Six-part" in name; the written template has a header line plus 8 labeled slots (character / setting / beats / camera / audio / dialogue-language / reference-scope / restrictions). Idea borrowed from LuoJiangYong/muse-video-skill's six-part prompt, fields rewritten. After writing, user finalizes; finalized text goes verbatim into `media.generate_video`.

### General template (verbatim, with translation)

```
[时长/画幅] [一句话场景]
人物：年龄 / 性别 / 外貌特征 / 服装 / 发型（精确到颜色款式）
场景：地点 / 时间 / 光线 / 氛围
剧情/节拍（带时间轴）：
  0-2秒：...
  2-5秒：...
镜头语言：机位 / 运镜 / 景别 / 手持或稳定 / 禁止的运镜
声音：环境音 / 拟音 / 台词（注明）
对白语言：（默认台湾腔国语，见 dialogue.md；无对白则删）
参考图说明：（只参考人物/服装/场景中的哪部分；文件名须为 ASCII）
限制：不要……（逐条列出禁止项：穿模、变形、磨皮、特定内容等）
```

```
[Duration / aspect ratio] [one-sentence scene summary]
Character: age / gender / appearance features / clothing / hairstyle (precise down to color and style)
Setting: location / time / lighting / atmosphere
Story / beats (with timeline):
  0-2s: ...
  2-5s: ...
Camera language: camera position / movement / shot size / handheld or stable / forbidden movements
Sound: ambient sound / foley / dialogue (note which)
Dialogue language: (default Taiwan-accented Mandarin; delete slot if no dialogue)
Reference image note: (which part only to reference — character/clothing/setting; filename must be ASCII)
Restrictions: no... (list forbidden items one by one: clipping/interpenetration, deformation, skin-smoothing/beauty filter, specific content, etc.)
```

Slot-by-slot intent:
- **Header** — duration + aspect ratio first, then the whole scene in one sentence (the model's global anchor).
- **Character** — demographics + appearance + wardrobe + hair, specified to color/style precision. This block is the unit that must be reused verbatim across segments (see Writing discipline).
- **Setting** — place, time of day, light, mood.
- **Beats with timeline** — action broken into second-ranges (0-2s, 2-5s, …), never one undifferentiated action blob; timeline written per 10s segment only.
- **Camera language** — position, movement, shot scale, handheld-vs-stable, *and explicitly forbidden movements*.
- **Sound** — ambience / foley / dialogue, each noted.
- **Dialogue language** — separate slot (default Taiwan-accented Mandarin; delete if no dialogue). Kept separate so a standing user default is visible/labelled, not smuggled into the creative text.
- **Reference scope declaration** — declares *which part only* the reference image governs (character / clothing / setting); filename must be ASCII.
- **Restrictions list** — itemized prohibitions, one per item (see philosophy below).

### Variant A — POV lifestyle （生活流）

- Opening declaration (verbatim): `全程严格第一人称：镜头就是（男友/朋友）的眼睛，本人绝不入镜，只允许手或前臂偶尔出现在画面边缘。`
  = "Strict first person throughout: the camera is the (boyfriend's/friend's) eyes; the person themselves must never enter frame; only a hand or forearm may occasionally appear at the frame edge."
- If "the person must not appear" is required, write it as a **strong constraint in its own separate paragraph** — weak constraints get ignored by the model (2026-10-05 rooftop experiment: under a weak constraint the boyfriend's shoulder filled a large part of frame).

### Variant B — Talking head （口播）

- Character faces camera, gaze into lens; state explicitly "非自拍，画面中不出现相机/手机" ("not a selfie; no camera/phone appears in frame").
- Lines in quotation marks; specify tone, sentence-final intonation/tail sound, and lip-sync requirement.

### Variant C — Multi-segment long video (>10s)

- One independent prompt per segment. Segment-opening declaration (verbatim pattern):
  `本段为 30 秒短片的第 N 段（X-Y 秒），延续上一段的同一人物/场景/光线/质感，人物服装发型面容严格保持一致。`
  = "This segment is segment N (X–Y seconds) of a 30-second short film, continuing the same character / setting / lighting / texture as the previous segment; the character's clothing, hairstyle and face must remain strictly consistent."
- Each segment writes **only its own 2-3 shots**, not the whole film.
- Generate with the previous segment's `resume_from_snapshot_id` as continuation.

### Writing discipline (the three rules)

1. **Verbatim character description rule:** the character description is reused **character-for-character across every segment of the film** （逐字复用）; rewriting/paraphrasing it is the #1 trigger of face change （改写是变脸第一诱因）.
2. **Timeline discipline:** write the timeline per 10-second segment; never write a 15s/30s long axis — the model compresses it into 10s anyway (story beats get squeezed or cut).
3. **Restrictions-list philosophy:** **err on the side of more, not fewer** （限制清单宁多勿少）; anything that has failed before (clipping/interpenetration 穿模， unwanted person entering frame 入镜， skin-smoothing 磨皮） gets explicitly listed. The list is an accumulated scar-tissue inventory, grown from case failures.

## 4. Character consistency (references/consistency.md)

Opening honesty line: "No prompt technique can force the platform to lock a face. Consistency is 'discipline + probability', not a guarantee."

**Effective measures, ranked by measured effectiveness:**
1. **Verbatim reuse of character description** — paste the identical character block into every segment prompt; rewriting is the #1 face-change trigger.
2. **Reference image (weak)** — built-in video reference images help face-lock only limitedly (2026-10-05 Yiqing experiment: strong face-lock instruction still didn't look like her). Usable, but don't count on it. [Later case verdict strengthens this to: reference images "use less or not at all; generate text-only" — see face-lock four-test.]
3. **Strong face-lock incantation** ("better than nothing" 聊胜于无； attach at the *start* of the prompt), verbatim:
   ```
   视频中的人物必须是参考图中的同一人。脸型、五官、眉眼间距、鼻唇比例、
   脸部轮廓与参考图严格一致，全程不得漂移、不得变成另一张脸、不得网红脸化。
   以参考图的人脸身份为最高优先级。
   ```
   = "The person in the video must be the same person as in the reference image. Face shape, facial features, brow–eye spacing, nose–lip proportions, and facial contour must strictly match the reference image; no drift at any point, must not become a different face, must not be beautified into an influencer face （网红脸化）. The reference image's facial identity is the highest priority."
4. **Reference scope declaration** — reference only the declared part, e.g. `只参考面部特征，不参考服装配饰发型背景` ("reference only facial features; do not reference clothing, accessories, hairstyle, or background"), to stop the model copying the wrong things.
5. **Snapshot chaining** — multi-segment films generated in a chain via `resume_from_snapshot_id`. [⚠️ This file's parenthetical "(mahjong 30s test: three segments' characters coherent)" is the **pre-correction** claim. The corrected case card + README: snapshot only passes context/style-continuation probability; it does **not** guarantee identity/face/clothing; in the mahjong film all three segments used different people. See Cases.]
6. **Negative anchoring** — put into the restrictions list: `不要面部漂移、不要身体比例变化、不要衣服变形、不要手指畸形` ("no facial drift, no body-proportion change, no clothing deformation, no malformed fingers").

**Escalation path (not done by this skill; tell the user):** serious face-lock → Seedance 2.0 omni-reference / third-party video models; long-term character → LoRA / FaceID (heavyweight, evaluate separately).

**Pre-flight script (say before starting), verbatim:**
> 内置视频的人物一致性是弱项：跨段可能换脸，参考图可能不像。我会用逐字复用 + snapshot 接续 + 强锁脸指令尽量稳，但不承诺 100%。要锁脸的话走 Seedance。
> = "Built-in video's character consistency is a weak point: faces may change across segments, and the reference image may not come out looking like the person. I'll stabilize as much as I can with verbatim reuse + snapshot chaining + strong face-lock instructions, but I can't promise 100%. If you need face-lock, we go Seedance."

## 5. Dialogue conventions (references/dialogue.md)

- **Standing default (user's long-term instruction, 2026-10-05):** all videos default to **Taiwan-accented Mandarin dialogue** unless user specifies otherwise. Written as its own paragraph at the end of the prompt: `对白语言：所有对白为台湾腔国语，语调柔软自然。` ("Dialogue language: all dialogue in Taiwan-accented Mandarin, tone soft and natural.") When the user specifies English lines (e.g. "Hello!" / "Happy Friday!"), the default doesn't apply; follow the user's lines.
- **Line writing:** lines in Chinese quotation marks with tone specified, e.g. `她轻声说："……怎么现在才回来呀。"尾音上扬又拖软` ("She says softly: '…why are you only back now?' — sentence-final tone rising and drawn out soft"). State lip-sync requirement: `（声音与画面同步，口型与台词对齐，无文字叠加）` ("audio in sync with picture, lip movements aligned to the lines, no text overlay"). Tone particles/attitude specified separately: `语气随意平静，像对朋友说话，不刻意强调不表演` ("tone casual and calm, like talking to a friend, no deliberate emphasis, no performing").
- **Blind-spot declaration:** the agent cannot hear audio — whether lines were spoken correctly, accent right, ambience suitable **must be user-final-checked**; delivery explicitly lists "audio pending verification," no vagueness.

## 6. Model notes — measured capability limits (references/model-notes.md, measured 2026-10-05)

**Hard limits:**
- ~10s per clip, duration not controllable. User wants 15/30s → must segment-generate then stitch.
- Input: text-only or image+text sequence; **no audio input accepted** — "use this song / dub this audio" is impossible.
- Built-in synthesized sound effects; describe ambience in words ("rooftop wind" 天台风声， "quiet air-conditioner room tone" 安静的空调底噪） and the model will score it.
- Aspect ratio: declare 16:9 / 9:16 in the prompt; model roughly obeys (Tokyo metro 9:16 ✓, mahjong 16:9 ✓).

**Reference images:**
- Confirm file exists before sending; `/tmp` is temporary and may be cleaned — recreate before sending if needed.
- **Filename must be ASCII**: Chinese filenames are rejected upstream with 400 (measured 2026-10-05: same image passed after renaming to English).
- In the prompt payload, pass `{kind: image}` + `{kind: text}` in order; image first, text after.

**Consistency:**
- `resume_from_snapshot_id` continues the same generation context, used for multi-segment continuity.
- Built-in face-lock is weak: even with explicit strong face-lock instructions, the reference person may not resemble themselves (Yiqing experiment).
- Need face-lock → Seedance third-party; this skill makes no promise.

**Agent blind spots (must tell user):** cannot see the finished film, only extracted frames; cannot hear audio — lines/accent/sound effects need user final check. Motion continuity (action frame-skips, sword-blade deformation, etc.) is only partially detectable from stills; final judgment is the user watching the film.

## 7. Stitch workflow (references/stitch-workflow.md)

**Segmenting:** split by beats; each segment ≤10s, 2-3 shots per segment; each segment prompt opens with the continuation declaration (Variant C above).

**Generating (snapshot chaining):**
- Segment 1 generated normally; record returned `snapshot_id`.
- Segment N+1 passes `resume_from_snapshot_id = segment N's snapshot_id`; do **not** re-send the reference image.
- Confirm all segments have identical dimensions (ffprobe width/height); if inconsistent, don't stitch yet.

**Stitching (verbatim commands):**
```bash
cd <experiment-dir>
printf "file 'seg1.mp4'\nfile 'seg2.mp4'\nfile 'seg3.mp4'\n" > concat-list.txt
ffmpeg -y -loglevel error -f concat -safe 0 -i concat-list.txt -c copy <name>-full.mp4
ffprobe -v error -show_entries stream=duration -of default=noprint_wrappers=1 <name>-full.mp4
```
- Same codec + same dimensions → `-c copy` lossless fast concat. If any segment's dimensions differ, transcode to unify first, then stitch.
- **ffprobe verification:** after stitching, ffprobe the full film's stream duration to confirm total length (and ffprobe width/height per segment before stitching).

**Verification (frame method):**
- Per segment: `bin/extract_frames.py <segment-file> 3` — extract 3 frames, check whether character/clothing/setting "ate" （吃进 = absorbed/landed) the prompt.
- Whole film: extract frames at **±1s around every segment junction** and at **every key beat point** — check for face change, clothing jump, scene break.
- Write the conclusion: landed items / drift items / hypothesized drift cause; audio and motion detail go under "pending user final check."

**Delivery:** keep segment files (user may want to view one segment alone); stitched film is the primary deliverable. All under `workspace/prompt-experiments/<date>/`, named `<topic>-segN.mp4` / `<topic>-full.mp4`.

## 8. The python helper (bin/extract_frames.py)

~30 lines, stdlib only (`subprocess`, `sys`, `os`). Usage: `extract_frames.py <video> [n=4] [out_prefix]`; outputs `<out_prefix>-f1.png … <out_prefix>-fN.png` (prefix defaults to video basename without extension). Mechanism: runs local `ffprobe` (`-show_entries format=duration`) to read duration, then for i in 0..n-1 computes evenly-spaced midpoint timestamps `t = dur * (i + 0.5) / n` (i.e. centers of n equal slices, avoiding first/last frame), and runs `ffmpeg -y -loglevel error -ss <t> -i <video> -vframes 1 <out>` per frame, printing each output filename. No network, no downloads, no credential reads, writes only the requested PNGs. README security note: if the agent asks confirmation before installing/running third-party code, that's its normal check and safe to approve; the skill works fine without the script (template + manual frame checks need no scripts).

## 9. Integration chain (references/integration.md)

```
cinematic-shot-design (pre-generation)
  scene/emotion → director-style match → shot decisions → executable prompt
  (single shot default; 2-3 shots only for reveal-reaction-action chains,
   confrontation, meaningful environment reveals, location/time changes)
        │
        ▼
muse-video-prompt-skill (generation) ← this skill
  six-part template slotting → media.generate_video → multi-segment snapshot chain → ffmpeg stitch
        │
        ▼
ai-director-video-review (post-generation)
  single / variants / sequence modes
  → technical completeness + continuity + generation-artifact checks
  → release verdict (ready / post_fix / regenerate_segment / reject)
  → minimal rework plan (pinpointed to timestamps, e.g. "using 00:03.2 as reference,
    regenerate 00:04.2–00:05.8")
```

Handoff rules: shot-design's output prompt is slotted into the six-part template fields, then user-finalized. For review, give the reviewer prompt + storyboard + reference images + creative intent together, so intentional narrative changes aren't misjudged as continuity errors. If review verdict demands local regeneration, return to this skill's generation step and re-run only that segment (snapshot-chaining from that segment's predecessor). Separate observation from inference in review reports: unconfirmable items are marked "to confirm," never written as fact.

## 10. Case library — format and every case

**Case-card format:** INDEX table row (date | case | type | key lesson) + card in `cases-<date>.md` with fields: prompt points （提示词） / process （过程， when relevant) / result （结果） / lesson （教训）. Adding a case: copy a row into INDEX, append card to the dated file. Seed cases all from a 2026-10-05 built-in-video prompt experiment session (side chat); library grows by appending. INDEX lists 8; file contains 11 cards (last three unindexed).

### Case 1 — Boyfriend-POV entryway （男友视角玄关） [POV lifestyle]
- Prompt: first-person boyfriend POV, night apartment entryway, 0-10s four beats (enter door → hook collar → move close → whispered line "怎么现在才回来呀" "why are you only back now?"), iPhone handheld feel, large restrictions list.
- Process: first image+text attempt (reference image of Yiqing) rejected upstream 400; diagnosed as Chinese-filename problem; passed after renaming to English. Text-only version ran through first.
- Result: v1 opening door-opening logic wrong; v2 opening smooth (door pushed open → warm-lit entryway → she turns around). Audio (Taiwan accent) passed user check.
- **Lessons:** reference filenames must be ASCII; "action logic" like door-opening needs causal order spelled out in the prompt.

### Case 2 — Yiqing strong-face-lock talking head （以晴强锁脸口播） [reference-image talking head]
- Prompt: night bedroom, character seated on sofa facing camera delivering lines, plus strong face-lock instruction (face shape/features/proportions strictly consistent, no drift throughout).
- Result: face closer to Yiqing than the no-instruction version, but user still judged "doesn't look like her"; Taiwan accent mediocre.
- **Lesson:** weak face-lock is a model boundary; instructions can improve, not solve. Switching to text-only + renamed character ("Xiaoxiao") was actually more natural.

### Case 3 — Xiaoxiao text-only talking head （晓晓纯文本口播） [text-only talking head]
- Prompt: same scene, text-only, character renamed "Xiaoxiao" （晓晓）, line "大家好，我是晓晓……" ("Hi everyone, I'm Xiaoxiao…").
- Result: natural face, no skin-smoothing, setting correct. User did not condemn it.
- **Lesson:** when you don't need to lock a specific real person, text-only generation consistency is actually better (model free-associates without fighting a reference).

### Case 4 — Tokyo metro （东京地铁） [photoreal 9:16]
- Prompt: 15s 9:16, passengers opposite on Tokyo metro, precise to seats offset by 40cm, clothing/accessory inventory, 5 eye-contact beats, large avoid-list.
- Result: 9:16 correct, but 15s compressed to 10s (hard cap); composition mostly landed (mask + black shirt, crossed legs, watch, leather bag, jeans knee); floor bluish-purple vs requested dark grey.
- **Lessons:** write the timeline axis as 10s; color words must be absolutized ("深灰，无蓝调" = "dark grey, no blue cast").

### Case 5 — Bamboo-grove sword dance （竹林舞剑） [cinematic style]
- Prompt: ancient wuxia film texture, full sword routine (flourish → horizontal slash → spin → flick-up → thrust → body spin → leap → diagonal flick) + camera moves (dolly-in → tracking → orbit → slow-motion → tilt → push-in).
- Result: excellent texture; opening stance / spin / low stance frames all correct; grade teal-grey low saturation.
- **Lesson:** model holds up even at high action density; cinematic style is built-in video's strength.

### Case 6 — Rooftop sunset POV （天台落日 POV） [POV lifestyle]
- Prompt: strict first person, "boyfriend himself must never enter frame, only hand/forearm occasionally at frame edge."
- Result: opening composition excellent; but at 5s/8s the boyfriend's shoulder (denim jacket) entered frame over a large area, violating the constraint.
- **Lesson:** key constraints must be written as strong constraints in their own paragraph; weak constraints get ignored by the model. (Origin of Variant A's strong-constraint rule.)

### Case 7 — Beijing hutong Friday morning v1/v2 （北京胡同周五早晨） [reference-image photoreal]
- Prompt: Yiqing reference image (declared: reference character only, not clothing/accessories), 30s DV home-video texture, Friday-morning storyline (leave home → wash face → buy candy → "Hello" → buy newspaper → "Happy Friday").
- Result: v1/v2 both 10s, storyline compressed; v1 opening walking *out* of home correct, v2 opening walking *into* the door — direction reversed; v2 got further (to buying newspaper). Face closer to Yiqing than earlier versions.
- **Lessons:** long storylines inside 10s inevitably compress or get cut; direction words ("walk out / walk in" 走出/走进） must be nailed down explicitly.

### Case 8 — Qipao mahjong 30s （旗袍麻将 30 秒） [multi-segment stitch] — THE NEGATIVE CASE
- Method: 8 shots split into 3 segments, each an independent prompt + `resume_from_snapshot_id` chaining, ffmpeg concat lossless-stitched to 30s 1280x720.
- Result (corrected verdict): **Mason's final check: the three segments' people are completely different; the ensemble cast changed entirely.** Snapshot can only pass context / style-continuation probability; it cannot guarantee character identity, face, or clothing consistency. The earlier "three segments' characters coherent" judgment was a frame-extraction misjudgment and has been corrected. (README demo section repeats this: "snapshot does not lock faces; the three segments used different people.")
- **Lessons:** snapshot ≠ face-lock; multi-person ensemble scenes are the disaster zone （重灾区） for long-film consistency; a Muse-only long film must use fixed character descriptions reused verbatim + reduce headcount + continuity checks + accept re-rolling （重抽卡， gacha-style re-generation).

### Case 9 — Hangzhou National Day trip 30s （杭州国庆游 30 秒， CueShot full-chain first run) [full chain]
- Chain: `cinematic-shot-design` storyboard (three-segment arc: arrival → experience → closing) → this skill's six-part template prompts → snapshot-chained generation → `ai-director-video-review`-style review.
- Prompt: character description locked verbatim across three segments ("22岁中国男大学生 Mason，短黑发，牛仔外套+白T+黑双肩包" = 22-year-old Chinese male university student Mason, short black hair, denim jacket + white T + black backpack); seg1 morning-mist Broken Bridge (35mm slow push), seg2 Longjing tea garden tea-tasting (40mm lateral move), seg3 sunset Leifeng Pagoda + Taiwan-accent line "杭州，下次见。" ("Hangzhou, see you next time," 50mm slow push).
- Result: 30.04s 9:16 finished film; 12-frame check: character/clothing across three segments look like the same person (single character + verbatim description + gacha luck acting together — does **not** prove snapshot guarantees face-lock); timeline morning→noon→dusk advances intentionally; seg3 distant crowds fit National Day atmosphere and aren't in front of camera — not a continuity break.
- Review verdict: picture `ready`; dialogue audio / Taiwan accent / lip-sync unverifiable by agent, handed to Mason's ears/eyes for final check.
- **Lesson:** full chain runs end-to-end; **single character + simple shots + verbatim reuse is currently the most stable multi-segment consistency combination.**

### Case 10 — Face-lock four-test （锁脸四连测： Yiqing / Mason / "own-born face" / multi-frame reference)
- External photo of Yiqing + strong face-lock instruction → doesn't look like her.
- Mason's front-facing ID photo + face-lock highest priority → face shape/features completely changed (round face, thick brows → narrow long face, thin brows).
- Hypothesis "external photos fail because out-of-distribution": used a Muse-generated front portrait as reference → still doesn't look like it (round face thick brows → narrow face thin brows, mole gone too). Hypothesis falsified.
- Hypothesis "multiple video frames as reference can clone identity": tool explicitly doesn't support video-to-video; downgraded test with 4 frames of same person at different moments as reference images → generated yet another face. Multi-frame can't save it either.
- **Conclusion:** the problem is the video model's own identity-preservation ability, not reference pose (single/multi, external/self-generated). The model redraws an "average face" for the demographic description ("young Chinese male university student"); the reference image contributes only hairstyle and rough vibe.
- **Boundary drawn:** on built-in video, "looking like a specific person" does not exist. Reference images henceforth used little or not at all — generate text-only; fixed characters always go to Seedance; stitching solves duration and narrative, not character consistency.

### Case 11 — Wes Anderson travel short 10s (director-skill first run)
- Process: `cinematic-shot-design` in named-director mode → read wes-anderson.md profile → single shot (10s default) → prompt-workflow phrasing converted to executable prompt.
- Prompt: 35mm frontal wide shot, camera parallel to wall, strict central-axis symmetry (pink arch + teal-green shutters + central sea horizon), extremely slow axial push-in; pastel palette limited to four colors (peach pink / teal-green / mustard-yellow suitcase / cream-white dress); beats 0-3s static tableau → 3-7s turn head to camera (slight asymmetric small movement) → 7-10s pick up suitcase, step forward.
- Result: 5 frames all correct — symmetry, pastels, frontal camera, axial push, head-turn beat all present; one-shot success, no rework.
- **Lesson:** the director profile's "prompt conversion" section is the essence — it directly gives executable phrasing; the more strongly stylized the director (symmetry, limited palette), the higher the model's reproduction fidelity, **because the constraints are more specific.**

## 11. Honesty / limits summary (consolidated)

- ~10s/clip hard cap, duration uncontrollable; longer = segment + stitch, and stitching solves duration/narrative only, **not** identity.
- Face-lock weak-to-nonexistent: strong instructions improve slightly, never solve; reference likeness not guaranteed; model redraws demographic average face, reference gives hairstyle/vibe. Multi-frame references don't help; video-to-video unsupported. Fixed identity → Seedance/third-party; long-term character → LoRA/FaceID.
- Snapshot chaining passes context/style probability, not identity/face/clothing; ensemble/multi-person scenes are the worst case; even single-person success (Hangzhou) is partly luck — accept re-rolls.
- Consistency = discipline + probability: verbatim character block, fewer people, simple shots, negative anchoring, continuity frame checks.
- No audio input; built-in synthesized audio from text description only.
- Aspect ratio roughly obeyed when declared; colors drift unless absolutized; direction words flip unless nailed; weak constraints ignored — key constraints strong + own paragraph; action causal order must be spelled out; long storylines compress/cut inside 10s.
- Reference images: ASCII filename or upstream 400; confirm existence (`/tmp` ephemeral); image-before-text ordering; scope-declare what to copy.
- Agent blind spots, stated upfront and at delivery: can't watch the film (frames only), can't hear audio (lines/accent/ambience = user final check), motion continuity only partially visible in stills. Never fabricate unverified picture/sound detail; never call an unviewed clip fine.
- Prompt governance: user's finalized prompt passed verbatim; agent drafts shown before running; standing defaults labeled separately.
- Region availability caveat as of 2026-12-01 per README (403 `video_not_available` upstream) — author's environment claim.
