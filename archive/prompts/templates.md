# Prompt Templates & Structures — Merged from Eight Muse Video Repos

Every prompt template, skeleton, formula, and reusable structure found in the eight source extractions, merged into one reference. Fill-in slots are shown as `[brackets]`. Each template says **when to use it** and carries **source attribution**. Prose is paraphrased; templates and functional prompt fragments are quoted (bilingually where the Chinese is the functional text).

**How to read this file.** §1 is a chooser: match your job to a template family. §§2–9 give every template repo by repo, so provenance stays checkable. §10 resolves the conflicts between repos (describe the face or not; negatives or positive-first; one long prompt or segments; dialogue written once or twice) and says which side to pick when. Companion file: `negative-prompts.md` for the avoid-lists that plug into the restriction/avoid slots below.

**A note on durations.** The repos disagree about clip length because they were written against different surfaces: masonmosen and realyoking assume ~10 s per generation; dichenxiang assumes 4–30 s single generations; liangdabiao Mode C assumes 15 s generations containing multiple shots; apimodels' vendor section claims 4–20 s. Treat every duration number below as *that repo's assumption*, and re-base it to the surface you are actually generating on. The structures survive the re-basing; the arithmetic does not.

---

## 1. Chooser — which template for which job

| Your job | First choice | Also consider |
|---|---|---|
| One portrait photo → one realistic moving clip (blink, micro-turn, speak) | liangdabiao 7-part skeleton (§3.1) | museaigen T4/T5 fragments (§7.4–7.5) |
| Talking-head / 口播 UGC, one person to camera | aprilwu talking-head sales (§9.2) or masonmosen Variant B (§2.3) | realyoking selfie vlog (§5.3); museaigen T1 (§7.1) |
| Product UGC: hook → demo → verdict | aprilwu talking-head sales + demo/before-after (§9.2, §9.5) | realyoking product hero (§5.3) for no-person shots |
| Live-selling / livestream clip | aprilwu live-selling beat (§9.3) | — |
| Selfie vlog, phone in hand | museaigen T1/T2 (§7.1–7.2); aprilwu selfie camera spec (§9.4) | apimodels MV075 minimal selfie (§6.6) |
| Boyfriend / first-person POV | apimodels boyfriend POV (§6.3); masonmosen Variant A (§2.2) | aprilwu POV camera spec (§9.4) |
| >10 s, same person across segments | museaigen T2 two-segment binding (§7.2); masonmosen Variant C (§2.4) | realyoking chaining (§5.7); dichenxiang seam anchor (§4.6) |
| Multi-shot mini-story in one generation | dichenxiang Mode A (§4.1); liangdabiao Mode C storyboard (§3.4) | apimodels reference-sheet beat cut (§6.1) |
| One continuous long take, no cuts | dichenxiang Mode B slot chain (§4.2) | liangdabiao Mode A (fixed camera) |
| Beat-cut / music-synced montage | apimodels reference-sheet (§6.1) + tempo lock (§6.5) | museaigen T3 storyboard (§7.3) |
| Dance / choreography | apimodels tempo lock (§6.5) | museaigen dance pattern (§7.8) |
| Long scripted piece, several clips, dialogue | apimodels Format lock / Master / Clip (§6.2); realyoking script table + per-clip formula (§5.2, §5.1) | dichenxiang Mode A per segment |
| Meme / reaction one-beat clip | realyoking meme/reaction (§5.3) | imaginevid minimal brief (§8.3) |
| Product-only hero shot, no person | realyoking product hero (§5.3) | imaginevid commercial three-shot (§8.4) |
| Exact counts / objects must not duplicate | imaginevid count-lock (§8.2) | — |
| Edit / restyle / extend an existing clip | dichenxiang edit & extend fragments (§4.5) | liangdabiao Mode B surgery (§3.3) for prompt rewrites |
| Seamless join between two generations | dichenxiang seam anchor (§4.6) | realyoking last-frame chaining (§5.7) |
| Character you will reuse across many videos | realyoking character sheet + continuity bible (§5.4–5.5) | apimodels series continuity (§6.7) |
| Quick first draft / testing an idea | imaginevid shot template (§8.1) or minimal brief (§8.3) | apimodels one-liner (§6.8) — app only |
| Retro / era-camera look | museaigen T6 (§7.6); apimodels era flaw list (§6.6) | — |
| Outfit-change / transition trick | museaigen T7 (§7.7) | — |

---

## 2. masonmosen — six-part template and variants

Source: [masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) (MIT). An agent skill for Muse's built-in video generation: write → generate (~10 s clips) → stitch segments → verify frames. Its constitution is honesty-first: it makes **no face-lock promise** and says so before starting. That stance shapes its templates — they are disciplined, compact, and built to be finalised by the user and then passed to the model verbatim.

### 2.1 The six-part general template

**When to use:** the default skeleton for any single ~10 s clip, especially text-only generation with no reference image, and as the per-segment skeleton for longer pieces. "Six-part" in name; as written it is a header line plus eight labelled slots.

```text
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

```text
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

Slot intent, paraphrased:

- **Header** — duration + aspect first, then the whole scene in one sentence: the model's global anchor.
- **Character** — demographics, appearance, wardrobe, hair, specified to colour/style precision. This block is the unit reused verbatim across segments (see writing discipline below). Note this repo *does* describe appearance in text — it is primarily a text-only workflow; see the conflict discussion in §10.1.
- **Setting** — place, time of day, light, mood.
- **Beats with timeline** — action broken into second-ranges (0–2 s, 2–5 s, …), never one undifferentiated action blob; the timeline is written per 10 s segment only.
- **Camera language** — position, movement, shot scale, handheld-vs-stable, *and explicitly forbidden movements*.
- **Sound** — ambience / foley / dialogue, each noted.
- **Dialogue language** — its own slot, kept separate so a standing user default (here Taiwan-accented Mandarin) is visible and labelled rather than smuggled into the creative text. Delete the slot if there is no dialogue.
- **Reference scope declaration** — declares *which part only* the reference image governs (character / clothing / setting); filename must be ASCII (Chinese filenames were measured to be rejected upstream).
- **Restrictions list** — itemised prohibitions, one per item.

**Writing discipline (the repo's three rules):**

1. **Verbatim character description.** The character block is reused character-for-character across every segment; rewriting/paraphrasing it is named the #1 trigger of face change （改写是变脸第一诱因）.
2. **Timeline discipline.** Write the timeline per 10-second segment; never write a 15 s/30 s long axis — the model compresses it into 10 s anyway and beats get squeezed or cut.
3. **Restrictions philosophy: err on more, not fewer** （限制清单宁多勿少）. Anything that has failed before gets listed. The list is accumulated scar tissue, grown from case failures. (Full treatment in `negative-prompts.md`.)

### 2.2 Variant A — POV lifestyle （生活流）

**When to use:** first-person clips where the camera is a person (boyfriend/friend) who must not appear.

Opening declaration, verbatim:

```text
全程严格第一人称：镜头就是（男友/朋友）的眼睛，本人绝不入镜，只允许手或前臂偶尔出现在画面边缘。
```

"Strict first person throughout: the camera is the (boyfriend's/friend's) eyes; the person themselves must never enter frame; only a hand or forearm may occasionally appear at the frame edge."

Key lesson: if "the person must not appear" is required, write it as a **strong constraint in its own separate paragraph** — weak constraints get ignored (in the repo's rooftop experiment, under a weak constraint the boyfriend's shoulder filled much of the frame).

### 2.3 Variant B — Talking head （口播）

**When to use:** a character speaking to camera in a non-selfie setup (tripod/operator framing).

- Character faces camera, gaze into lens; state explicitly `非自拍，画面中不出现相机/手机` ("not a selfie; no camera/phone appears in frame").
- Lines in quotation marks; specify tone, sentence-final intonation/tail sound, and the lip-sync requirement.
- Dialogue conventions from the same repo: tone particles/attitude specified separately, e.g. `语气随意平静，像对朋友说话，不刻意强调不表演` ("tone casual and calm, like talking to a friend, no deliberate emphasis, no performing"); lip-sync clause `（声音与画面同步，口型与台词对齐，无文字叠加）` ("audio in sync with picture, lip movements aligned to the lines, no text overlay"); a line written with its delivery, e.g. `她轻声说："……怎么现在才回来呀。"尾音上扬又拖软` ("she says softly: '…why are you only back now?' — sentence-final tone rising and drawn out soft").

### 2.4 Variant C — Multi-segment long video (>10 s)

**When to use:** anything longer than one generation on a ~10 s surface. Split by beats; one independent prompt per segment; each segment writes **only its own 2–3 shots**, not the whole film; generate each later segment continuing from the previous segment's snapshot/context where the surface supports it, then stitch.

Segment-opening declaration, verbatim pattern:

```text
本段为 30 秒短片的第 N 段（X-Y 秒），延续上一段的同一人物/场景/光线/质感，人物服装发型面容严格保持一致。
```

"This segment is segment N (X–Y seconds) of a 30-second short film, continuing the same character / setting / lighting / texture as the previous segment; the character's clothing, hairstyle and face must remain strictly consistent."

Generalised with slots:

```text
本段为 [总时长] 秒短片的第 [N] 段（[X]-[Y] 秒），延续上一段的同一人物/场景/光线/质感，人物服装发型面容严格保持一致。
[六段式模板的其余槽位，仅写本段的 2-3 个镜头；人物描述逐字复用]
```

Honesty caveat from the repo's own case library: snapshot/context chaining passes style-continuation probability; it does **not** guarantee identity — in the repo's mahjong 30 s case all three segments came out as different people. Treat the declaration as probability-raising, not a lock.

### 2.5 Face-lock incantation

**When to use:** a reference image is attached and identity matters, on a surface with weak reference adherence. The repo calls it "better than nothing" （聊胜于无） and places it at the **start** of the prompt:

```text
视频中的人物必须是参考图中的同一人。脸型、五官、眉眼间距、鼻唇比例、
脸部轮廓与参考图严格一致，全程不得漂移、不得变成另一张脸、不得网红脸化。
以参考图的人脸身份为最高优先级。
```

"The person in the video must be the same person as in the reference image. Face shape, facial features, brow–eye spacing, nose–lip proportions, and facial contour must strictly match the reference image; no drift at any point, must not become a different face, must not be beautified into an influencer face （网红脸化）. The reference image's facial identity is the highest priority."

Measured context: even with this, the repo's reference person did not reliably resemble herself; its later case verdict is that reference images for face-lock should be used "less or not at all" on that surface, generating text-only instead, and serious face-lock should go to a model with omni-reference. Use the incantation as one layer among several (verbatim character block + reference-scope line + negative anchoring), never as the only layer.

### 2.6 Reference-scope line

**When to use:** whenever a reference image is attached, to stop the model copying the wrong things from it. Declare the governed part and explicitly exclude the rest:

```text
只参考面部特征，不参考服装配饰发型背景
```

"Reference only facial features; do not reference clothing, accessories, hairstyle, or background."

Slot form:

```text
参考图说明：只参考[人物面部 / 服装 / 场景]，不参考[其余部分逐项列出]
```

Negative anchoring that pairs with it, for the restrictions slot: `不要面部漂移、不要身体比例变化、不要衣服变形、不要手指畸形` ("no facial drift, no body-proportion change, no clothing deformation, no malformed fingers").

---

## 3. liangdabiao — 7-part skeleton, identity lock, Mode C storyboard

Source: [liangdabiao/realistic-portrait-video](https://github.com/liangdabiao/realistic-portrait-video) (MIT). A skill that turns a portrait photo or a story into prompts "like real camera footage": no face-swap, no "AI look". Its first move is routing, because its two task families have almost opposite methodologies:

| User wants | Mode | Consistency source | Prompt genre |
|---|---|---|---|
| One portrait photo → one moving clip | **A · direct from image** | first-frame image | construction-grade physical facts (7-part) |
| Own portrait + someone else's viral prompt | **B · surgery rewrite** | first-frame image | same as A |
| One story → one multi-shot short | **C · storyboard short** | asset images (character/scene/prop) | film novel — fluent story sentences |

Mixing the two genres is named as a documented cause of failure: applying construction-checklist writing to a narrative short produced a result judged "stiff, stupid, clumsy" （死板、愚蠢、笨拙） with fractured scenes. Mode A/B prompts are checklists with percentage coordinates and a standalone negative section; Mode C prompts are stories with **no** coordinates, **no** standalone negative section, and consistency carried by asset images rather than prohibitions.

Core rule of Mode A/B: **脸交给图，文字只管动作** — "the face is handed to the image; the text only governs the action." It is a methodological starting point, not a hard ban: performance needs win, and if the user explicitly wants a look or expression, write it.

### 3.1 The 7-part prompt skeleton (Mode A), slot by slot

**When to use:** one first-frame portrait → one continuous clip where identity and realism are the whole game: blinking, micro-turning, speaking to camera from a still. Body = 7 parts + standalone negatives; each part heading on its own line, blank line between parts, for direct copy-paste. Parts may be added/removed/merged as the performance needs.

**Part 1 — Master-control opening paragraph (no heading).** Template, quoted:

```text
以首帧图为第一帧，生成一条时长为 {时长} 秒的真人质感视频。{画幅}，{fps} fps，共 {总帧数} 帧，画幅以 {基准分辨率} 为基准。{镜头方式，如：一镜到底，固定机位}，拍摄首帧中这位{仅含发型与衣着等非五官识别标签}的{景别}。全片人物就是首帧里的同一个人，脸、发型、{真实可见配饰}、衣服和背景都从首帧延续。
```

"Using the first-frame image as the first frame, generate a real-person-texture video of {duration} seconds. {aspect}, {fps} fps, {total frames} frames in all, framed on a {base resolution} basis. {camera method, e.g. one continuous take, fixed camera}, filming this {shot size} of the person in the first frame, {identifying label containing only hairstyle/clothing and other non-feature tags}. Throughout, the person is the same person as in the first frame; face, hairstyle, {really visible accessories}, clothes, and background all continue from the first frame."

Immediately follow with 2–3 sentences summarising the whole action arc (e.g. opening posture → gaze moves first → head micro-turns toward the visible side → gaze lowered / slow eye-close → gaze lifts back → head returns to opening angle → ending cut). Lip movement and expression follow the dialogue/emotion; amplitude follows the work.

**Part 2 — `开场构图与镜头` (Opening composition and camera).**

- ¶1: composition follows the first frame entirely — the person's region in frame, orientation, nose-tip direction, near-eye/far-eye relation, visible ear/accessories/neck-shoulders/collar positions. If proportions can be reasonably estimated from *this* frame, write "about [X]% horizontally, [Y]% vertically"; if unsure, use clear relative spatial description or `构图完全沿用首帧` ("composition follows the first frame entirely"). **Never copy another image's coordinates.**
- ¶2: camera method per performance (fixed camera: state no push/pull, no pan) + the face's natural offset within frame during the turn, naming the change at the "deepest micro-turn moment" and the "return to first-frame angle moment" + focal-plane position and frame-edge softness.
- ¶3: background follows the first frame (material, colour, brightness gradient, objects/dividing lines or none); declare the background holds the same position and perspective throughout, changing only in what the person's occlusion reveals/hides.

**Part 3 — `人物面貌与近摄细节` (Appearance and close-up detail).**

- ¶1: the **identity-lock sentence** (§3.2), followed only by marks really visible in this first frame (parting and strand-fall direction, neutral brow/eye baseline, a real mole's fixed position and in/out-of-light behaviour). **Zero feature-beautifying adjectives** — no melon-seed face, high nose bridge, almond eyes; text wins fights against the photo.
- ¶2: skin texture via the preserve-don't-invent sentence (§3.2) + lip state per performance (static shot: naturally lightly closed; with dialogue: articulation, opening/closing amplitude).
- ¶3: **anatomical blink mechanism**, written out: blinking is driven mainly by the upper lid descending, lower lid only slightly rising to meet it; the lid crease gradually flattens on closing and re-folds on opening; just after closing a dark edge with thickness remains between the lids, lashes merging into a fine line, the eyeball's bulge under the lid still faintly visible in the light; at the first instant of reopening only a small lower portion of the iris is revealed first; a shallow blink closes to a narrow slit with pupil colour still visible; both eyes always look at the same target. (This kills the "eyelid sliding over the eyeball like a sticker" fake.)
- ¶4: neck/collarbone/clothing material and neckline drape-sheen detail, visible parts only.

**Part 4 — `光、色彩与清晰度` (Light, colour, and sharpness).**

- ¶1: **one light source, derived everywhere** — its direction and quality plus the concrete lit planes and soft shadows it leaves on forehead, nose bridge, near cheek, under the chin, side of neck, collarbone. If window light throws a patch across neck/collarbone/chest, state it is **fixed in its original spatial position**, deforming slightly on the skin as she breathes and micro-turns, not moving with the person （光斑固定在原空间位置，人物呼吸与微转时它在皮肤上随身体起伏轻微变形，不跟着人移动）. Catchlight loop: a small soft reflection of the main light/window in the eye, moving slightly across the iris as the eyeball rotates, continuously covered by the upper lid when the eye closes. On the turn, the near cheek and ear take slightly more light; the bright line on the nose bridge moves with the turn.
- ¶2: white balance locked to the first frame, with per-region colour relations spelled out (e.g. "neutral slightly-warm daylight, skin white with a hint of warmth, lips a soft pink, background a cooler grey-green"); exposure, light direction, colour temperature continuous and stable; real portrait-photography sharpness, with slight motion softening only during the turn's few frames, lashes/strands/fabric texture clear again once stopped.

**Part 5 — `头发、呼吸与动作幅度` (Hair, breathing, and action amplitude).**

- ¶1: secondary micro-motion decomposed **only from really-existing first-frame elements** — pick 2–4: backlit flyaways drifting extremely lightly; face-side long hair whose roots follow the head while tips slide half a beat late across cheek/shoulder with residual inertia after stopping (kinking finely where a strand touches skin, recovering an open arc once off it); a thin earring's slight sway and highlight change; satin sheen flowing slowly with breath, strap staying in place; knit texture stable. **Zero-invention rule:** no earring in the photo → no earring in prompt or negatives.
- ¶2: breathing amplitude per performance (restrained: pressed down until visible only in collarbone, neck-side tendon line, and neckline micro-rise; agitated: more visible) + restate the **lag chain**: gaze gives the direction first → head follows lagging ~0.15–0.29 s → hair tips and accessories a further ~0.2–0.3 s late → residual overshoot settling over ~0.35–0.54 s after the head stops. Simultaneous movement reads as marionette. Lip movement and expression per dialogue/emotion.

**Part 6 — `逐秒表演` (Second-by-second performance).**

- Expand along derived segments and precise **integer-frame time points** (`frame = seconds × fps`; at 24 fps, 1 frame = 0.0417 s; every time point lands on an integer frame, written to two decimals, e.g. 1.62 s = frame 39), as fluent, restrained, all-physical-fact paragraphs: `约 X.XX 秒（第 N 帧）：……` ("at about X.XX s (frame N): …").
- Segment heading format: `{起}-{止} 秒 | {本段动作主线}` — "{start}–{end} s | {this segment's action through-line}", e.g. `1.54-2.58 秒 | 视线垂向画面左下方` ("1.54–2.58 s | gaze drops to lower frame-left").
- **Blink intervals must be unequal** — real intervals distribute roughly 1.3–2.6 s (examples: 1.96 / 1.33 / 1.38 / 2.58), never 1.5 / 3.0 / 4.5 arithmetic spacing. Mix three blink types: short blink (closure 0.12–0.18 s), shallow blink (incomplete closure, slit of pupil colour visible), slow eye-close (0.4–0.6 s, lid sinking).
- **The closing segment heading echoes the opening posture** to form a closed loop — if the opening is "side-eye looking at camera," the closing segment is also called "side-eye looking at camera." Ending style is free choice; cutting during the recovery rise after the final blink (lid lifting from mid-close, not fully open, so it feels clipped from a longer real take) is one option, not mandatory.
- **Safe turn geometry:** use frame coordinates （画面左侧/右侧）, never "her left/right". Three-quarter profile with nose tip toward frame-left → turn slightly further toward frame-left, chin tucking, exposing more of the already-visible near cheek/ear, zero unknown territory; never turn far toward frame-right, which flips out the unexposed half-face the model can only invent as a "default face". Mirror for nose toward frame-right. Near-frontal → prefer the side with more even light or less hair occlusion, ~3°–5° micro-deflection or a slight chin tuck. Default: end back at roughly the first frame's angle. Large turns for performance are allowed, controlled with anti-drift negatives rather than banned.

**Part 7 — `连续性` (Continuity, closing part).** One short paragraph stating the whole-clip continuity contract item by item: segment ends join into one continuous motion; each blink's speed and dwell differ; lag chain (gaze first, head next, hair tips and earring last); the person is the first frame's person throughout (face shape, features, mole, hairstyle, accessories consistent); light obeys the one source and the light patch is fixed in its original spatial position; camera movement coherent front to back, real-time speed; lip movement and expression coherent per performance.

**Part 8 — `负面提示词` (Negative prompt).** From the fixed anti-collapse base (~50 items), dynamically added/removed strictly per the first frame's actual elements. Full list and assembly method in `negative-prompts.md`.

Before writing any of this, the repo requires a **first-frame inspection**: check the image for phone status bars, platform buttons, like bars, a small avatar (a second face in frame — severe interference), play buttons over features, black bars, watermarks — and have the user crop clean first (default 9:16). Then inventory only what the image has: shot size/composition, hairstyle and strand fall, real visible marks and accessories, skin and lip state, the single light source and background. Final output format: (1) inspection and generation advice, 3–5 lines; (2) body prompt as one copyable block; (3) customised negatives as one copyable block.

### 3.2 Identity-lock sentence and preserve-don't-invent sentence

**When to use:** Part 3 ¶1 of the skeleton above, and anywhere a first frame owns identity. The identity-lock sentence is mandatory, quoted verbatim:

```text
用首帧锁定同一张脸的骨相、脸型、眼距、眉形、眼型、鼻形、唇形和原有的小痣，五官比例全程不变，不重新设计长相。具体特征全部以首帧为准。
```

"Use the first frame to lock the same face's bone structure, face shape, eye spacing, brow shape, eye shape, nose shape, lip shape, and the original small mole; feature proportions unchanged throughout; do not redesign the appearance. All specific features follow the first frame." (If no visible mole, delete `和原有的小痣`.)

Skin, same principle — preserve, don't invent:

```text
保留首帧的皮肤质感和细小肌理，不额外添加首帧没有的粗毛孔、斑点或痣
```

"Preserve the first frame's skin texture and fine grain; do not additionally add coarse pores, spots, or moles that the first frame does not have." A mole that really exists gets its position, size, and darkness locked unchanged, e.g. `近侧脸颊在眼睛下方偏外处有一颗小深色痣，全程固定在同一位置，随脸颊转动进出光线，大小和深浅不变` ("on the near-side cheek, below and slightly outside the eye, a small dark mole, fixed in the same position throughout, moving in and out of the light as the cheek turns, size and darkness unchanged").

Allowed objective anchors (all from currently visible first-frame fact): composition position; hairstyle structure (colour, length, straight/wavy, parting, which strands fall where, backlit flyaways or not); real visible marks and accessories (material, colour, position); neutral baseline (approximate iris colour; double/inner-double/single lid *only* to drive fold physics, not to beautify; natural lip colour and moist-highlight state); neck/shoulders/clothing (neck length, collarbone visibility, neckline style, material, colour, sheen).

Default do-not-write (risk warnings, not prohibitions — write them if the user explicitly asks): face-shape adjectives （瓜子脸 melon-seed face, 鹅蛋脸 goose-egg face, 小 V 脸 small V face…), feature-morphology words （高挺鼻梁 high nose bridge, 杏仁眼 almond eyes, 樱桃小嘴 cherry mouth…), generic persona/aesthetic words （绝美 peerlessly beautiful, 精致 refined, 高级感 premium feel, 电影感 cinematic feel), copied coordinates and flaws from someone else's prompt, and words that change focal length/shot size away from the first frame (change the camera distance and feature proportions necessarily deform).

### 3.3 Mode B — viral-prompt "surgery" rewrite

**When to use:** you have your own portrait and someone else's long viral prompt. Operation: **keep how it moves, excise what it looks like** （保留怎么动、删掉长什么样）.

1. **Keep** the motion layer: irregular blink time points and types; lag chain; anatomical blink description; catchlight physics; hair/accessory lag and breathing micro-motion; camera, lip movement, expression, ending written per *your* performance need (the original's "mouth closed / fixed camera" are historical settings, not mandatory).
2. **Excise** the appearance layer completely: the other person's feature descriptions, measured composition coordinates, moles/pores/peach-fuzz, camera-distance words, light direction, colour temperature, background description.
3. **Replace** with your first frame's real assets: features uniformly replaced by the identity-lock sentence; only marks really visible in your frame; light, background, composition, camera distance rewritten from your frame.
4. **Mirror the safe turn** if the original turns the opposite way from your frame's exposed side.
5. **Mouth and negatives:** dialogue → articulation and lip amplitude spelled out; emotion → lips tightening/loosening. Forcing "mouth closed" is wrong. Keep the original's glitch negatives, complete the anti-face-swap base, add/remove per your frame; no mouth-opening/expression bans.
6. **Keep the segmented structure**, each heading on its own line, output the complete copyable version.

### 3.4 Mode C — storyboard template （分镜短片）

**When to use:** one story → one multi-shot short with cross-shot consistency. Pipeline: **Script （文） → Assets （资） → Video （视） → Edit （剪）**. The load-bearing ideas: generate **one video containing multiple shot segments inside it** (independent clips have no cross-shot constraint at all, even sharing a reference — seams, posture jumps, prop changes, and ambience jumps are the predictable result), and carry consistency with **asset images**, not text prohibitions.

**Assets first.** Character asset: derived by image-to-image from the target photo (never text-to-image-regenerate a face — that *is* a face-swap), pure white background, full body facing camera, neutral expression, holding nothing, real proportions, skin/hair/fabric imperfection spelled out; optionally a face close-up asset against drift on push-ins. Scene asset: text-to-image, **no people** (a person in the scene image becomes the frame's subject and ruins identity), front/reverse/side wides, ground material, light direction, background layering, the concrete spot where a person can lie or lean. Prop assets: pure white background, shown alone. **One image, one job**; assets reused across episodes, never regenerated per episode.

**Script format （文）:** each episode 15 s; shots begin with `△ `; dialogue written `角色名（情绪）：台词` ("CharacterName (emotion): line"); scene breakdown `1-1 日/夜 内/外 场景名` (episode-scene, day/night, interior/exterior, scene name) listing props and appearing characters; arc in one sentence — from… to… finally… — with every segment serving only it.

**Storyboard prompt template （视）**, quoted:

```text
生成一段15秒的[题材]短片，[画幅]，[真人实拍质感]，[摄影观感]。
故事围绕[主角与处境]展开：从[起点]，到[转折动作]，[关键事件]，最后[落点]。
整体画面：[低饱和色名]、[色名]、[光位质感]；[皮肤与材质细节]；[颗粒/高光/运动模糊]。

人物与空间：[角色A外貌/年龄/服装/皮肤毛发]，在画面[左/右]、面向[右/左]；
[角色B同上]，[两者相距与中间隔了什么]；两者之间没有其他人或障碍。
镜头始终在这条关系线同一侧。[贯穿项：同一道具/某束光始终在某侧，一句带过。]

[00.0-03.0s][流畅短句写画面：角色怎么动、表情怎么变、动作怎么完成，有接触与停顿。
不贴机位/因果标签。角色说话时在他开口那一刻写：他[语气]说："逐字台词"。]
[03.0-06.0s][先用一句承接上段结束时的状态，再写本段新画面。每段一到两个动作。]
[06.0-09.0s][同上。]
[09.0-12.0s][同上。]
[12.0-15.0s][收尾：镜头怎么运动、最后停在什么画面，一两句话写出，别用"切空镜"了事。]

[声音散文：一整段散文，不是音效清单也不需要精确到秒。]
无旁白、无字幕、无水印。
```

Slot translation: line 1 "Generate a 15-second [genre] short, [aspect], [real-person live-action texture], [photographic feel]"; line 2 the arc; line 3 overall image — "[low-saturation colour], [colour], [light-position texture]; [skin and material detail]; [grain/highlights/motion blur]" (protocol version: `细腻胶片颗粒，克制的柔和高光，自然运动模糊，近景轻微手持呼吸感` — "fine film grain, restrained soft highlights, natural motion blur, slight handheld breathing feel in close shots"). The **people-and-space** paragraph states blocking in plain words — who is frame-left/right facing which way, distance between them and what sits between, nobody else between them, camera staying on the same side of the relationship line (the axis honoured in the writing, never named as terminology), plus one through-line item. Then timed segments in fluent short sentences; then the sound paragraph; then the fixed ending `无旁白、无字幕、无水印。` ("No narration, no subtitles, no watermark.")

Rules that make it work:

- **One shot size per segment, one to two actions per segment, adjacent segments must change shot size** (e.g. close → medium → close → extreme close-up → pull-back wide). A 15 s generation runs about 4–5 segments. Closing segment has camera movement and stops on a stable picture — never "cut to empty shot" （切空镜）.
- **Each segment after the first opens with one sentence carrying over the previous segment's ending state**, then the new picture.
- **No terminology labels in the body** — no `镜头一` (Shot One), no camera-rationale, no "obey the 180-degree axis", no percentage coordinates, no standalone negative section, no `全程一致 / 禁止换脸` ("consistent throughout / no face-swap") prohibitions. A concrete cross-shot state that must persist ("the chalk is now broken") is written into the timeline segment it belongs to. Each piece of information written once; any label or empty adjective whose deletion makes things clearer gets deleted.
- **Purity:** only the pure prompt body goes to the model. Title, configuration, arc table, dialogue table, check records, reference list, separators are never fed in. Reference images attach via the interface, not written into the body.
- **Multi-episode:** episode 2 onward can extend the previous episode (`将@视频1延长15s`, "extend @video1 by 15 s") with the same asset set reused; if independent clips must be concatenated, crossfade audio at joins or ambience jumps.

### 3.5 Dialogue and sound rules (Mode C, and generally)

**Dialogue red line.** The model natively generates voice and lip movement, therefore:

- **Dialogue is written verbatim at the moment the character speaks**, inside the timeline segment at the instant of opening the mouth: `他[语气]说："逐字台词"` ("He says [tone]: 'verbatim line'").
- The sound section uniformly declares: `对白均由本人同期开口说出、口型与台词同步、声线清晰可辨、不抢话` — "all dialogue is spoken on-camera by the person themselves, lip movement synchronized with the lines, voice clear and distinguishable, no talking over each other." Short form: `同期声、口型同步、声线清晰` ("sync sound, lip-sync, clear voice").
- **Dialogue is never copied a second time** — not in the sound section, not in a table fed to the model. (Contrast apimodels' clean-line repetition, §6.3; see §10.4.)
- **Writing only sound effects is forbidden** — it produces a completely mute film. If there is dialogue, there must be "opens mouth and says" plus the lip-sync declaration.
- **Dialogue only in shot sizes where the mouth is visible** (close-up / medium / extreme close-up). Wide shot or back view: move the line or tighten the shot; never write "mouth visible" to fight the wide shot.

**Speech-rate budgeting — the only number that must be exact.** Unfinishable lines get swallowed characters or acceleration. Slow recitation estimates 3–3.5 Chinese characters per second (measured baseline 7 characters in 1.98 s = 3.54 chars/s); a 14-character line with inhalation and resonance needs ~5–6 s, not 3. Rough formula: **segment seconds ÷ 3.5 ≥ dialogue character count + 1** (one second of trailing resonance). If it doesn't fit: lengthen, split, or delete — **宁可少念，不要念不完** ("rather say less than fail to finish saying it"). Budget per segment, not per film. (Chinese-character figures; no English words-per-second given. realyoking's rule of thumb, §5.2, is 2–3 s per short line.)

**Sound-as-prose （声音散文）.** The sound section is four to six prose sentences following the picture, not an effects ledger:

1. **Sound hangs on the picture's physical events**, not environment names. Bad: "wind and birdsong pressed into a thin base layer, occasional footsteps." Good: `纸团砸地的闷响与粉笔落槽的脆响，紧跟着一声压着的叹息` — "the dull thud of the paper ball hitting the floor and the crisp click of chalk dropping into its groove, followed closely by a suppressed sigh." Method: list the physical contact points in the picture, then assign them sounds.
2. **Sound swells and recedes with the picture.** Opening foregrounds near sounds → during action contact sounds hug the picture → closing lets distant sounds open up. `进入对话后，日午的安静退成薄薄一层底` — "once the dialogue begins, the midday quiet recedes into a thin base layer"; when speech stops, ambience rises back.
3. **Pauses between lines have a concrete sound occupying them** — `句间停顿里能听见远处课桌被碰动的一下轻响` ("in the pause between sentences, a light knock of a distant desk being bumped"). A pause is not blank.
4. **Deliberately not made precise:** no per-character breath control points, no "X seconds between two sounds", no per-line score alignment — use reference instead (`从她开口之前` "from before she opens her mouth", `末句落下才又响一下` "sounds once more only after the last line lands"). Layer order in sentences: dialogue first, score second, ambient action third.
5. **Score judged by genre, never blanket no-score:** dialogue-led slice-of-life → extremely light piano touches or none; action-led → usually none, contact sounds and breathing form the rhythm; emotional arc → definite score developing across shots, not restarting at each cut; ad/beat-cut → definite beat and instrumentation, effects yield to key beats. Specify instrument, entry moment (by reference: `从她第一次开口那一刻`, "from the moment she first opens her mouth"), development, ending resolution, volume below dialogue.

---

## 4. dichenxiang — Mode A timeline, Mode B slot chain, tag grammar, seam anchor, edit/extend

Source: [dichenxiang/muse-video-prompt](https://github.com/dichenxiang/muse-video-prompt) (no licence stated — paraphrased here; short functional fragments quoted). A "director" skill for Muse Video 2: interview → design → complete Chinese **and** English prompts, each independently copyable. Assumed parameters: 4–30 s single generations, 720p/24 fps, six aspect ratios, native synced dialogue/ambience/foley/music, up to 20 image + 5 video + 5 audio references. Its honesty caveat, worth keeping: actual capability depends on the interface in use; timecodes do not guarantee exact execution; repetition/percentages are prompting strategies, not compliance guarantees.

**Length strategy** (attributed to official guidance): ≤12 s single generation (sweet spot ≈10 s); 13–29 s without dialogue single generation, do not hard-split; 13–30 s with dialogue generate once, check every line, repair a decaying second half by cutting at a natural speech pause and extending; >30 s generate a 20–30 s opening, then join with 8–10 s extensions. Defaults when unspecified: single-shot action 10–15 s; complete arc or dialogue story 15–30 s.

### 4.1 Mode A — Multi-shot timeline

**When to use:** 4–30 s pieces with cuts, best for 15–30 s complete mini-stories and dialogue. Global header first (aspect/duration/style/language/reference division), then numbered timecoded beats, then a closing global soundscape `Sound:` line.

```text
[全局头：30秒 16:9 写实电影质感，普通话对白。林溪来自 @Image1，整个场景发生在 @Image2 的雨夜面馆。]
1. [0–8s] 景别与机位 + 主体动作 + 说话神态与精准台词："……" + 触碰拟音
2. [8–18s] 切镜/推进 + 人物反应与动作变化 + 台词："……"
3. [18–30s] 收尾构图 + 情绪落点与镜头余韵
Sound: 贴近干爽的人声对白、具体环境声与拟音，无背景音乐（或明确音乐风格）。
```

```text
[Global header: [duration] [aspect] [realistic texture], [language] dialogue.
[Name] comes from @Image1; the whole scene takes place in [place] in @Image2.]
1. [0–8s] [Shot size + camera position] + [subject action] + [speaking expression
   and exact line: "……"] + [contact foley]
2. [8–18s] [Cut / push-in] + [character reaction and action change] + [line: "……"]
3. [18–30s] [Closing composition] + [emotional landing point and lingering shot]
Sound: [close, dry dialogue voice], [specific ambience and foley], [no background
music / or state the music style explicitly].
```

Shot-count guidance: each shot **≥3 s**; don't fragment cuts inside one generation — **15 s → 2–4 shots; 30 s → 3–6 shots**; each shot carries one clear core action/narrative beat. Multi-segment delivery: the global timetable uses cumulative timestamps with no gaps/overlaps, but each segment's own prompt uses **local time starting at 0** and is complete and independently copyable — never an outline, never "same as above", never the whole plot re-performed per segment. Each segment opens with duration and highest-priority items (exact shot size, camera position/orientation, relative distance, subject's frame proportion, invariant character/costume/scene/props) and gets a static first-frame state, a target last-frame state, and a local action timeline.

### 4.2 Mode B — Single continuous long take (slot chain)

**When to use:** FPV aerial, mood/atmosphere pieces, or extension continuations — anything that must not cut. Expand in linear visual order through this slot chain:

```text
[画幅与时长，明确 one continuous shot, no cuts]
→ [主体与可观察细节]
→ [单一主线连续动作/阶段演变]
→ [环境与光源]
→ [镜头路径与焦段]
→ [声音与对白]
→ [胶片/色调质感]
```

```text
[Aspect ratio + duration, explicitly "one continuous shot, no cuts"]
→ [Subject + observable details]
→ [Single mainline continuous action / staged evolution]
→ [Environment + light source]
→ [Camera path + focal-length feel]
→ [Sound + dialogue]
→ [Film stock / colour-grade texture]
```

One-take protection: above ~20 s the model may insert its own jump cuts, so write it explicitly — `单镜头一镜到底，全程无切镜 / one continuous shot, no cuts`. Single-scene ≠ single-shot: one location can still have multi-camera cuts; if the user demands single-shot, staged timeline beats must not become cuts, and conversely never force cuts onto a requested one-take because reference examples were multi-shot. If a one-take exceeds the generation cap, keep the visual design but split production into segments with seam handover (§4.6); do not promise seamlessness.

### 4.3 Reference tag grammar and division of labour

**When to use:** any prompt with attached reference media on a tag-supporting surface.

- **Tag grammar:** case-sensitive, numbered from 1 per media type — `@Image1`…`@Image20`, `@Video1`…`@Video5`, `@Audio1`…`@Audio5`. Only write tags actually attached. First mention is **name + tag + purpose**, afterwards the name alone: `林溪（来自 @Image1）走进 @Image2 的咖啡馆` / `Maya from @Image1 walks into the café in @Image2`. **Never use a bare tag as a noun/subject** — do not write `@Image1 倒茶` ("@Image1 pours tea").
- **Division of labour (the "iron rule"):** **外观交给参考图，动作/镜头/声音交给文本** — appearance belongs to the reference images; action, camera and sound belong to the text. Don't re-describe in text what the reference already owns. References must not contradict each other or the text; image weight usually beats conflicting text. For fine detail, keep independent subject references to **≤10** even though the cap is 20, and explicitly name accessories, patterns and props that must be retained.
- **Scene images must be declared as the environment:** `整个场景发生在 @Image2 中 / The whole scene takes place in @Image2` — otherwise the model renders the reference as a poster on a wall or a picture on a screen inside the scene.
- **Character/prop sheets:** multi-view sheet (front/side/back/three-quarter) beats a single photo; multi-angle sheet for important props. Separate identity/styling/pose references; an independent face close-up panel helps; record stable traits vs changeable costume state; if panels confuse the model, crop a single view. Reference binding is a target, never an identity guarantee, and is not model training.
- **Keyframe designation:** distinguish temporal anchors explicitly — `Open on @Image1`; `reaching @Image2 around 5 seconds`; `ending on @Image3`; `Shot 2 opens on @Image4`. Sheets and keyframes both consume the image budget; plan it.
- **Reference-role hygiene:** for every asset state what it contributes (identity, costume, scene, style, composition, first frame, last frame, tone, action, sound) **and what it does not contribute** (background/pose/lighting not inherited; screenshot borders/watermarks/UI are not scene elements). First frame ≠ character sheet: a first frame preserves opening scene, shot size, positions and action start-point; a character sheet is identity only. Reference image, first frame, last frame and video continuation are different features — verify what the interface supports and provide a fallback.

### 4.4 Dialogue discipline, voice cloning, silence guards

- **Declare language and accent in the global header** — `自然普通话` (natural Mandarin), `四川方言` (Sichuan dialect), `American English`. Don't leave language to inference.
- **Each line exactly once**, bound to speaker + tone/expression, exact words in double quotes: `林溪低头搅拌咖啡，语气平淡地说："我把车卖了。"` ("Lin Xi looks down, stirring her coffee, and says flatly: 'I sold the car.'") Never write the same line twice — the model may speak it twice; that includes not repeating it in a summary/`Sound:` layer. (Direct conflict with apimodels; §10.4.)
- **Silence guards:** the model may make people speak even with no lines written. No speech wanted → `无对白 / no speech`; no score wanted → `无背景音乐 / no music`. But don't pile up unneeded prohibitions.
- **Foley locked to visible physical contact:** `重重放下玻璃杯，发出清脆磕碰声` ("sets the glass down hard with a crisp clink"); the closing `Sound:` line summarises the ambient bed. State source, distance, sync relationship; don't invent dialogue/narration/music unrequested; user-given lines and on-screen text preserved verbatim.
- **Voice cloning via `@Audio1`:** best sample 10–12 s. Binding phrasing: `林溪（来自 @Image1）使用 @Audio1 的声音说："欢迎回来。"` / "Lin Xi (from @Image1) speaks in the voice of @Audio1: 'Welcome back.'" **Do not stack voice-descriptive adjectives** on a cloned voice — the model follows the adjectives and ignores the reference. Two speakers of the same gender easily cross-contaminate; generate single-speaker segments separately or adjust reference order.
- **Strict lip-sync to an existing track:** put this sentence **alone on the last line**: `Copy the audio from @Audio1 as is.` (or `@Video1`). Optionally precede with timestamped lines (`0.0–2.4 s: ...`) to assist lip-sync and cut points.

### 4.5 Edit / extend fragments

**Local editing (restyle/swap), based on `@Video1`:**

- Say plainly what to change; do not stack "100% keep everything else unchanged" — piling that up makes the model likely to return the **unmodified video as-is**. Fragments: `把主角的外套改成深红色` ("Change the lead's coat to deep red"); `把城市街景替换成薄雾松林` ("Replace the city streetscape with a misty pine forest").
- Reference video + reference images together: prevent misreading as extension — `重绘/编辑 @Video1，不要续写它 / restyle @Video1, do not continue it`.
- Change picture only, keep sound: append `Preserve @Video1's original audio unchanged.`

**Extension (`previous_video`):**

- Call the video being extended `前一段视频 / the previous video` — **not** `@Video1`, which is only for an attached reference video.
- **Re-attach the character reference sheet every extension segment** to prevent face/costume/voice drift.
- Continuous action: open with `无缝延续前一段视频 / Continue seamlessly from the previous video ...` — and in this case do **not** re-attach the previous last frame as a reference image; rely on extension to carry light, motion and sound field. Cut/transition: open with `硬切至…… / Hard cut to ...`.
- **Only write what happens next.** Do not re-narrate plot the previous segment already performed. Length pattern: 20–30 s opening + 8–10 s extensions.
- Caveat: some bridges return a **cumulative video containing the earlier part** — don't splice it again as an independent segment, and don't equate session continuation with strict first-frame input. Verify output length, original retention, and the actual seam; one step at a time.

### 4.6 Seam anchor template (last-3-frames method)

**When to use:** multiple generations must join as **one continuous shot** (same time-space, same action). Hard cuts and deliberate time-skips don't get this treatment. The premise: one last frame aligns composition only; it cannot tell you whether the camera is panning at constant speed, decelerating, or stopped, whether light is brightening or recovering, or which phase of its swing hair is in. The last three decoded frames (N-2, N-1, N, sampled **by frame index from the actual decoded count**, never estimated from nominal duration × fps; widen to N-6/N-3/N for fast camera/low fps) are the minimum usable time dimension.

Method in brief: extract the three frames as lossless PNGs; fill a difference table with observed facts only (wall colour temperature, window-light direction/intensity, weather, ground wetness/reflectance, smoke density, vanishing point/horizon, architecture positions, costume fold direction, hair direction/flutter phase, hand position/contact point, expression phase/gaze landing, camera displacement/subject frame-share, speed trend/deceleration, highlight position/overexposure, shadow-edge hardness/colour cast), each row verdicted **stable / slowly changing / fast changing / indeterminate** — "indeterminate" is an honest entry, never invent a value. Then:

- Only **stable** items enter the lock list, quantified where possible ("colour temperature 4300K", "right hand gripping lower third of umbrella handle", "camera ≈4 px/frame rightward").
- **Slowly changing** items lock direction and rate, not endpoint ("smoke density increasing from thin toward medium, about one step per segment").
- **Fast changing** items get trend, rhythm and ceiling only — never a fixed value; pinning an accelerating pan to "constant speed" freezes the next segment or jumps it to the end state.
- **Indeterminate** items stay out, flagged for recheck at the next segment's first frame.
- **Always also list allowed-change variables** with direction and range. An anchor with no variable list freezes the whole next segment.

Compress into one paragraph pasted at the head of the next segment's prompt (after highest-priority, before the action timeline), readable in one screen:

```text
接缝前 3 帧锚点：<稳定项 1>、<稳定项 2>、<稳定项 3>、<运动趋势>。以上在 S0X 首 <时长> 内保持；仅允许 <变量项> 继续 <方向>。
```

"Seam anchor from the last 3 frames: [stable 1], [stable 2], [stable 3], [motion trend]. Hold the above for the first [duration] of S0X; only [variable] may continue [direction]."

Worked example from the repo: `接缝前 3 帧锚点：左侧窗光 4300K 偏暖、地面湿反射率约 30%、女主右手仍握伞柄下 1/3、镜头以约 4px/帧向右平移并开始减速。以上在 S03 首 1.5 秒保持；仅允许雨丝密度继续增加。` ("…left window light 4300K warm, wet-ground reflectance ≈30%, the lead's right hand still gripping the lower third of the umbrella handle, camera panning right ≈4 px/frame and beginning to decelerate. Hold for the first 1.5 s of S03; only rain density may keep increasing.")

Supporting fragments:

- No stable items: `本段无稳定项，仅继承运动趋势与角色连续性` ("no stable items this segment; inherit motion trend and character continuity only") — don't fabricate anchors. If anchor and body conflict, fix the anchor first.
- Strict head-to-tail join: the next segment's first-frame condition must be the previous segment's **actually generated, decoded true last frame**, strictly sequential (finish S01 → extract N/N-1/N-2 → difference table → watch the last ~1 s → that frame as S02's first-frame input + anchor at S02's head → generate and verify → repeat). Suggested lock wording: `第一帧必须是所上传的上一段实际末帧图片本身；不重画、不换角度、不换脸或服饰、不重构场景，不改变构图、地平线和透视；保持人物、道具和位置状态。第一帧之后再按下列动作持续运动。` ("Frame 1 must be the uploaded actual last-frame image of the previous segment itself; do not redraw, change angle, change face or costume, rebuild the scene, or alter composition, horizon or perspective; keep character, prop and position states. After frame 1, continue moving per the action below.") Only write "uploaded/bound" if the user actually uploaded it; if the previous segment isn't generated yet, label segments as awaiting the true last frame — never pass a planned frame off as real.
- Fixed-camera join: same position/orientation/focal feel/aspect/composition across segments; subjects/rain/light inside the frame still move; zero speed stays zero. Moving join: starting position continues the previous actual end state, then keeps moving along the confirmed path; first ~2 s inherit direction, relative speed and motion phase — if decelerating, keep decelerating to rest, don't snap back to full speed. Never demand segment 1's starting composition for the whole film.
- Verification: new segment's frame 0 side-by-side against the previous true last frame, row by row (composition/aspect; camera position/orientation/displacement; vanishing point/horizon; light direction/colour temperature; exposure/highlight position; shadow hardness/colour cast; ground wetness/reflection; weather/atmosphere density; identity/costume/hair; prop contact/hand position; subject position/frame share; motion direction/speed trend; allowed-change bounds), each pass/drift/unjudged with drift stated in magnitude ("colour temperature ~300K cooler", "grip slid from lower third to mid-shaft") — never "basically consistent". Plus acceleration direction over the first 1–2 s, audio seam (no click/pop or ambience cliff), bilingual anchor parity. PSNR is a heuristic only (>30 dB preliminary pass; <20 dB scrutinise; ∞ proves pixel equality of compared images, not motion continuity).
- Failure fix order, one layer at a time: constraint text → reference-frame weight/selection → model/parameters → storyboard change (leave ~0.5 s near-still before the seam, convert to hard cut, or post dissolve/stabilisation — with user agreement, no silent downgrade). Re-verify after each fix.
- Splice arithmetic: remove a later segment's first frame only when truly duplicated; unify aspect/fps/encoding/timebase/colour first; check audio trim/alignment; recompute duration from actual frames/timestamps (e.g. 24 fps, 240 frames/segment, drop 1 frame per later segment ⇒ 3 segments = 718 frames ≈ 29.9167 s).

### 4.7 Constraint architecture and prompt architecture

**When to use:** wrapping Modes A/B in a full director's prompt, and deciding what to constrain at all.

- **Pick 3–5 most important observable constraints**, scope each (whole film vs specified span), put them prominently at the prompt head in natural language describing the visual result — not bare labels like "premium / must be accurate". Shot size ≠ visual importance: never sacrifice a user-specified wide shot to guarantee facial clarity.
- **Per-object, per-stage constraint table (internal, before writing):** for each item — object, action/attribute, spatial/frame position, time range, change start→end, visibility, result — across six categories: (1) subject structure & detail (parts, counts, connections, proportions, silhouette, material); (2) visibility & entrance order (exists / in-frame / partly occluded / out-of-frame / unresolvable-in-wide / nonexistent; what reveals first and why); (3) action, physics, continuous state (initial position, grip/connection, path/direction/speed, trigger, contact feedback, result, end state; props don't change hands or duplicate without plot cause); (4) things needing special description, emphasised consistently at opening + relevant stage + ending within their true time span, no synonym padding; (5) unwanted/prohibited content, each scoped (whole film / span / subject / region), distinguishing "absent at opening, allowed later" from "banned throughout" — "no on-screen text" does not imply "no music"; if something must be zero, say so directly; (6) write it into the copyable prompt, not only an external checklist; the other-language version mirrors it item by item.
- **Ordering:** highest priority / key constraints → whole-film overview → output form (duration, aspect, style, speed, single/multi-shot, sound choice) → reference division → character/key-object appearance → spatial structure → camera + segmented timeline + action → light/colour/material → audio → continuity/exclusions. Key requirements restated consistently at the opening control section, in the relevant timeline beat, and at the end.
- **Single-scene 13 delivery sections** (merge/omit inapplicable; never invent people/lines to fill one): 1 highest priority; 2 whole-film overview; 3 output form; 4 reference assets & scope; 5 scene/space/frame layers (fg/mg/bg); 6 subjects/appearance/props; 7 performance/action/emotion; 8 camera & composition; 9 continuous action timeline (3–5 stages; stages are not cuts); 10 light/colour/style; 11 environmental dynamics & materials; 12 sound & text; 13 continuity & targeted restrictions.
- **Positive-first wording:** describe what should be seen ("wearing a deep-blue suit"), not what should not ("not wearing a white coat") — naming an unwanted object can summon it. Few, scoped, failure-mode-linked exclusions where genuinely needed. Full treatment in `negative-prompts.md`.
- **Production-notes ban:** never write "add title card in post here" / "leave this for narration" / "cut here" inside the copyable prompt — the model will draw them into the picture or speak them aloud. Settings/assumptions/usage advice and source links live outside the code block.
- **On-screen text:** any readable in-frame text exact, character-for-character, in quotes, with surface and layout/line-breaks, plus a declaration it was **already printed before the shot begins and stays unchanged during camera movement** （镜头开始前已印好、运镜过程中保持不变）. Don't invent lines/logos/brands/subtitles unrequested; never write a require-and-forbid conflict into the prompt.
- **Dark scenes:** the model auto-adds fill light; to lock extreme-dark silhouette or low-key feel, generate a reference keyframe first and lock it via `@Image1`. Describe exposure as visible effect, not estimated parameters.
- **Default length:** Chinese prompt body ≈1500 Han characters (target 1400–1600) as a user preference, not a model parameter; if short, add subject/expression/micro-action/scene-layer/light/space/material detail tied to this shot — never repeat sentences or fabricate reference content to pad.

---

## 5. realyoking — per-clip formula, ready templates, script table, character sheet, continuity bible, voice profile

Source: [realyoking/Better-Muse-Video-Generate-Skill](https://github.com/realyoking/Better-Muse-Video-Generate-Skill). A directed-generation skill built on one principle: **leave nothing important open** — but the user's request overrides the skill's defaults, always, and unclear-and-result-changing means ask immediately, never generate on a guess. Assumes ~10 s generations chained by image-to-video; longer videos are parts merged, never "max 10 seconds" as a stopping point. Captions only if asked, burned in post, never rendered by the generator.

### 5.1 Per-clip prompt formula (one beat per clip)

**When to use:** every individual generation in a multi-part piece, and as a complete skeleton for a single dialogue clip. Each clip = **one beat**; generation mode is image-to-video + text (input image locks who/where; text directs action, dialogue, timing, camera). Quoted verbatim:

```text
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

Slot reading: opening line pins shot size + angle, protagonist *with continuity anchors attached*, setting, aspect (first 20–30 words pin the subject — concrete anchors up front stop morphing later); timing line beat-maps the clip with the end state named in the last window; speech line carries language + accent, verbatim voice profile, exact lines in 「」 quotes, pronunciation guide inline; camera line is **one** movement with speed and start→end framing; lighting is a specific light, never vague; style is the look anchor; ambient sound is the bed under dialogue; must-keep lists anchors the user did not ask to change; intentional-change lists only user-requested changes (omit if none); avoid carries negative anchors. Companion rules: no text in generation (clean frames; captions/titles burned afterwards); exact lines in quotes with language + accent named every time; state what must not change, not only what should happen; describe how the clip ends (freeze, look at camera, walk off) so the last frame is usable for chaining.

Condensed base variant (image-to-video + text):

```text
[Shot size + angle] of [protagonist + continuity anchors] in [setting], [aspect].
Timing: 0–3s [action + line], 3–6s [action + line], 6–10s [action + line, end state].
Speaks [language + accent] in [voice profile], natural speed, says exactly: 「…」
Camera movement (運鏡): [one movement, speed, start → end framing].
Lighting: [specific light]. Style: [look anchor]. Ambient sound: [sound bed].
Must keep: [anchors]. Avoid: [unintended changes, text, extra characters].
```

Header instruction for the ready templates: "Fill the brackets. First 20–30 words pin the subject. Repeat continuity anchors and voice profile verbatim in every part."

### 5.2 Script table (whole script first)

**When to use:** before generating anything, for any multi-beat piece. Never generate part 1 while part 2 is "we'll see". The script is a timed shot list; every beat gets a time window, an action, exact dialogue, and a camera movement （運鏡）.

```text
| Time | Shot / 運鏡 | Action | Dialogue (exact) | Sound |
|---|---|---|---|---|
| 0:00–0:03 | [Selfie close-up, handheld, slight sway] | [Protagonist grins at camera, street behind] | 「[exact line]」 | [Street noise] |
| 0:03–0:06 | [Slow push-in on face] | [He looks around, smile fades] | 「[exact line]」 | [Noise gets louder] |
| 0:06–0:10 | [Whip pan to the side, then static wide] | [Kids rush in, surround his shoes] | [Kids:]「[exact line]」 | [Shouting] |
```

Rules: beat durations sum to total runtime, each ~10 s part a slice of the timeline, with **0.5 s breathing room at part boundaries** for clean chaining; dialogue fits its window — roughly **2–3 seconds per short line**, cut the line or extend the beat, never cram; lines sound like a real person (reactions, interruptions, punchline at the end), never NPC filler narration or explaining the scene aloud; **every shot has camera direction** — shot size, angle, one movement, speed stated in words, start→end framing, static only by choice; captions planned here word-for-word only if requested. Show the whole script for approval when the user hasn't given exact lines.

### 5.3 The four ready templates

**Selfie vlog comedy** — when to use: handheld to-camera comedy/vlog beats with a payoff reveal.

```text
Handheld selfie close-up of [character, glasses on, same outfit] on a busy
street, slight natural sway. 0–3s: grins at camera, says 「…」. 3–7s: looks
around, smile fades. 7–10s: whip pan to [payoff], ends looking back at camera,
deadpan. Bright daylight, soft shadows. Natural skin texture, 35mm look.
Ambient street noise, distant traffic.
```

**Cinematic / natural** — when to use: one slow action arc, real-footage feel, minimal dialogue.

```text
Medium shot, eye-level. [Character] slowly [single action arc], fabric and
hair moving naturally. Camera slow push-in to medium close-up. Golden hour,
warm amber light, long shadows. 35mm film look, shallow depth of field,
realistic skin texture, warm grade. Quiet ambient sound, soft wind.
Micro-expressions: blinks, breathes, small glance away before speaking.
```

**Meme / reaction** — when to use: a single reaction beat; trigger off-screen, punch-in, freeze on the reaction.

```text
Close-up on [character] face, static camera. 0–2s: neutral, blinks.
2–4s: [trigger happens off-screen, sound cue]. 4–6s: quick punch-in,
expression changes to [shock/deadpan], says exactly: 「…」. Ends frozen
on the reaction. Flat indoor light, phone-camera look.
```

**Product / object hero** — when to use: product-only shot, no person, premium finish.

```text
Macro close-up of [object] on [surface], slow orbit 90 degrees, light
sweeping across the surface, shallow depth of field, premium commercial
grade, soft reflections, no text, no hands unless scripted.
```

Natural-look formula behind all four: **Subject + Action + Camera + Lighting + Style (+ ambient audio)** — lighting and style are the two most-skipped, highest-leverage parts; never leave them as vague "cinematic". Slow continuous motion, one action arc per clip, gradual verbs, 2–3 shots max per generation (too many/fast actions is named the #1 reason AI video looks fake); micro-life (blinking, breathing, wind in hair/clothes, glances away, slight handheld sway); physics cues (cloth drapes, footsteps land with weight, inertia, nothing teleports); ambient bed under dialogue; don't over-direct every second — leave natural gaps. Lighting vocabulary, specific: golden hour (warm amber, low angle, long shadows, soft glow), blue hour (cool dusk, city lights coming on), soft window light, overcast daylight, harsh noon sun, neon night (coloured practicals, wet reflections), practical indoor (warm lamp, mixed temperatures). Style anchors — pick one, repeat verbatim:

```text
35mm film look, shallow depth of field, natural skin texture with pores, realistic hair strands, warm colour grade
Phone-camera realism, slight handheld sway, natural colours, everyday lighting, no beauty filter
Cinematic commercial, clean grade, soft highlights, premium finish
Found-footage / CCTV feel, timestamp-free, slight noise, fixed angle
```

### 5.4 Character sheet spec

**When to use:** a recurring/main character with no provided image. Ask first — suggested wording 「想唔想我整張角色圖先？」 ("Do you want me to make a character sheet first?") — don't generate a character out of thin air without offering; if an image was already provided, don't ask unless the angles clearly won't cover the script. Sheet: **front / side / back, full body, neutral pose, clean plain background, identical outfit/hairstyle/accessories in all views**, with character info written as text beside the image, **not baked into it** (generated text garbles). Show for approval and fix the look before any video generation is spent. Use: front view cropped clean = image-to-video input for part 1; whole sheet = continuity reference for every part and the end check. If declined, proceed with a locked text description (same info list minus image) repeated verbatim in every prompt.

```text
Generate one image: front / side / back, full body, neutral pose, clean plain background,
identical outfit and hairstyle in all views. Write the info below as text beside the image
(not baked into it).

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

The last two fields feed the continuity bible/avoid-list and the intentional-changes list respectively.

### 5.5 Continuity bible

**When to use:** any multi-part piece. List the anchors that must stay identical in every part and **repeat them verbatim in every generation prompt**. Anything the user explicitly wants to change goes on an **intentional-changes list** instead — planned per part, prompted explicitly, checked at the end that the intended change happened and nothing else drifted.

Bible contents: **identity** (face from reference photo, hairstyle, glasses stay ON in every clip — name any accessory explicitly, generators drop glasses/hats/ties); **voice** (the voice profile, §5.6); **wardrobe** (exact outfit, colours, no costume changes between parts); **setting** (place, time of day, lighting, background elements); **camera** (framing, who is in frame, protagonist never pushed out); **cast size** (keep it small — a crowd cannot all share one reference face; offer one featured character + generic crowd). The last frame alone does not hold glasses/wardrobe/place, so the full bible is re-stated in each part anyway.

### 5.6 Voice profile and pronunciation engineering

**Voice profile — when to use:** every speaking character, written into the script and repeated **verbatim in every part's prompt**; changing the description wording between parts is how voices drift. Slot formula: **age + gender + pitch + timbre + accent + speed + energy** (+ catchphrase/speech habit). Example: "teenage boy, medium-high bright voice, Hong Kong Cantonese accent, fast and cheerful, slight nasal tone". Different characters get clearly distinct profiles so lines don't come out in the wrong voice; emotion can change, identity cannot (excited → scared → deadpan is fine; boy → man, one accent → another, is not, unless asked). Dubbing route: same synthesised voice/settings across all parts. End check includes voice; if audio can't be verified, say so and ask the user to listen — never claim consistency unverified.

**Pronunciation — "write for the mouth, not the page":** short simple lines, one idea each, everyday words; spell numbers as spoken （一百蚊 "a hundred dollars", not $100); no abbreviations, tongue-twisters, rare words, or mixed-language mashups unless the joke needs them; **name language AND accent every time** ("natural Hong Kong Cantonese （廣東話）, not Mandarin"; "American English, casual teen voice"; "standard Japanese, casual speech") — accent unspecified = wrong accent; add a pronunciation guide for risky words (Jyutping for Cantonese, pinyin with tones for Mandarin, kana/romaji for Japanese, plain respelling for English names — "Keis, pronounced 'keys'"), always for names, places, and the punchline word; direct delivery (speed natural not rushed, emotion, volume, pauses marked …… in the line); one speaker per beat, crowd shouts kept to 2–4 repeated words; verify by transcription if possible, else flag unverified; mispronounced key line = regenerate that part with a simpler line/stronger guide. Dubbing fallback when exact wording matters more than lip-sync: generate silent-ish, dub a separately synthesised track, caption from that track.

### 5.7 Chaining parts and loop ending

**When to use:** total runtime beyond one generation. Slice the script at natural beat boundaries (end of a line, camera move completing, a reaction), never mid-line or mid-action. Every part after the first is image-to-video from the **last frame of the previous part** + text — never continue with pure text-to-video, which re-invents character and location. Extract the chaining frame from the raw part **before captions are burned in**; pick the last sharp frame, stepping back a few frames if the final frame is mid-blink/motion-blurred. Check each part before generating the next; never build part 3 on a broken part 2; never merge a failed part hoping nobody notices. Merge in order after normalising resolution/fps/audio; trim duplicated seam frames; crossfade background sound or lay one continuous track under the whole video; deliver one merged file with final duration and part count.

**Loop ending:** ask at script stage when feasible, don't assume either way. If wanted: final beat returns to the opening (same place, framing, pose/expression as frame 1; ideally the last line/action connects into the first); prompt the final part with `ends exactly where the video began: [opening framing/pose]`; trim the duplicated seam frame; end-check first vs last frame side by side, and say plainly if the loop will visibly jump.

Brief-locking checklist that precedes all of the above: format (duration, aspect — 9:16 for Shorts/Reels unless told otherwise — one clip or parts); protagonist (+ reference photo, name); spoken language for **every** part, consistent across parts, never forced; captions only if asked; tone (funny/meme/cinematic/real-footage), searching any meme/trend referent rather than guessing it. "Just make it" = sensible defaults, still write the script, skip the approval stop.

---

## 6. apimodels — reference-sheet order, boyfriend POV, format-lock/Master/Clip, tempo lock

Source: [apimodels/muse-video-prompts](https://github.com/apimodels/muse-video-prompts) (curation CC BY 4.0; individual prompts belong to their creators — reuse techniques with attribution). A curated anthology of 205 creator prompts across 13 categories, not a manual: the templates below are the recurring structures the extraction verified across the files. There is **no e-commerce/product-UGC category** — product technique must be transplanted from portrait/selfie/POV formats. The vendor API section's stated limits (720p only, 4–20 s, 4,000-character prompt cap, first-frame vs character-references mutually exclusive) are vendor claims; treat the resolution/fps language inside prompts (1080×1920, 4K, 30 fps) as quality-direction language, not literal parameters.

### 6.1 Reference-sheet template and section order

**When to use:** multi-shot beat-cut shorts (31 entries, the repo's most-copied structure) and any piece where one composite reference must govern identity across shots. The asset is one composite image with two zones, addressed separately:

- Face zone: `参考图的左侧头像` — "the headshot on the left of the reference image" governs face shape, features, skin tone, hairstyle, hair colour.
- Body/outfit zone: `右侧三视图` — "the three-view sheet on the right" governs outfit style, colour, material, accessories, shoes, body proportions.
- **Fallback outfit in text** for the no-reference case: `如果没有服装参考，采用以下默认穿搭` ("if there is no outfit reference, use this default outfit"), itemised garment by garment including shoes and jewellery. Reference owns identity; text owns a complete fallback so a missing/failed reference still produces a coherent person.
- Optional second, tighter face anchor: character sheet + a face close-up cropped from the left headshot （脸锚裁图， "face-anchor crop"), unaltered, explicitly *not* via a first frame; prompt text then says facial features and makeup detail follow the close-up.
- Consistency restated as its own line, not assumed: `8 个镜头里人物的脸和服装不能变` ("across all 8 shots, face and outfit must not change").

Canonical section order (headings with translations):

```text
人物 (person/character) — identity lock, fallback outfit, consistency rule
道具 (props) — itemised, sometimes conditional removal ("if the reference already has a hair accessory, drop this item")
场景 (scene) — location, set dressing, sometimes per-shot scene variants
光线 (light) — source, direction, colour temperature, shadow behaviour
机位 (camera position) — height, angle, shot size, handheld vs locked
分镜 (shot list / storyboard) — the timed choreography
风格 (style) — platform genre, grade, depth of field, skin treatment
音频 (audio) — music type or explicit silence/dialogue rules; cut points listed against beats
参数 (parameters) — aspect, duration, fps, resolution, realism flag
负面提示词 (negative prompt) — comma list
用法 (usage, optional) — how to feed references, post-production notes
```

Not every prompt uses all sections; the invariant core is **person → scene → shots → style → audio → parameters → negatives**, identity first, negatives last.

**Choreography granularity** inside 分镜： sub-second steps. Typical: 4–8 shots over 10 s (shots of 0.7–1.5 s), each subdivided into 0.2–0.6 s sub-beats specifying hand position, gaze target, mouth state; transitions are themselves timed entries — `转场｜1.47–1.67秒：镜头快速横向甩动，画面完全动态模糊` ("transition: fast horizontal whip, frame fully motion-blurred") — and the audio section lists exact cut timestamps to align to beats (1.47, 2.37, 3.40, 4.30, 5.33, 6.10, 7.20). Boundaries go to two decimals when derived from a source video, round numbers when invented. A "hold" beat is written explicitly (`姿势不变，看着镜头`, "pose unchanged, looking at camera") rather than left as dead time; the final beat is usually a settle/hold; whip-blur and hard cut are the two sanctioned transitions, named per boundary; camera instruction (height, angle, subject position — `人物在画面中间偏左`, subject centre-left) attaches per shot, not only globally. Priority statement worth copying: identity consistency first, then outfit, then realistic motion/camera continuity; `真实摄影机运动逻辑，不出现瞬间移动` ("real camera-movement logic, no teleporting").

### 6.2 Format lock / Master / Clip

**When to use:** long scripted pieces built as several clips (dance, period, fantasy, long-form; longest run to six clips, ~60 s), where per-clip prompts must share an unchanging core. Structure:

```text
Format lock: Aspect ratio [9:16] (source [720x1280], [30] fps; generate at [1080x1920], [30] fps) — the output MUST use exactly this [9:16] vertical ratio; no cropping, no reframing, no letterbox change.
Total runtime: about [N] seconds in [K] clips.
[Concept paragraph: one or two sentences of premise + governing conceit, e.g. "THE CAMERA IS THE MAN. He is never seen; only his voice is heard."]
Identity — [CHARACTER NAME]: [identity block, pasted unchanged into every clip generation]
[World & scenes: lettered locations (A)/(B)/(C)… so clips reference "scene A" instead of re-describing]
[Music and sound — global block]
[Camera — global block]

CLIP [k] of [K] — source [0:00-0:09.5]. [scene + beat title]
Sound (this clip): [...]
THE RHYTHM & FORCE (this clip): [pace/energy rule, often as a failure condition]
EMOTION ARC (this clip): [...]
Dialogue — [speaker] (~[0:06-0:09], into the lens): "[exact line]"
[[0.0-5.5s] Shot 1 — [POV wide, slow creeping drift, scene A]: ... Avoid: ...]
Whole-clip Avoid: [...]
```

In dance prompts the identity block is labelled `Character (use verbatim in every clip): …`. Dance variant adds **measured composition** taken from a source video: subject fills ~85% of frame height, face centre at 50% width / 14% height, face ~13% of frame height, body axis within 44–58% width — highly transferable to any remake-a-reference task.

Two stylistic devices worth stealing: **negative definition of performance** — "Nothing is conducted, nothing is crisp. If the pointing looks like an orchestra conductor — stiff arm, straight lines, on-the-nose timing — it is wrong." Naming the wrong version concretely beats adjectives for the right version. And **causality of expression** — "The expression causes the gestures, not the other way round." One-line motivation beats a list of facial actions. Caution: several archived long prompts appear truncated mid-clip; do not assume the archived text covers the full stated runtime.

### 6.3 Boyfriend POV structure

**When to use:** strict first-person intimacy/POV clips (39 entries, the repo's most formulaic series), and by transplant any talking-to-camera UGC where distance-to-lens is the emotional arc.

Premise lock, verbatim pattern:

```text
严格第一人称男友POV（镜头=男友眼睛，男友绝不入镜）。竖屏9:16，约10秒，一镜到底无剪辑。
```

"Strict first-person boyfriend POV (camera = boyfriend's eyes, boyfriend never enters frame), vertical 9:16, ~10 s, one take, no cuts."

Structure with slots:

```text
[Premise lock: strict first-person POV, camera = [person]'s eyes, [person] never in frame;
 9:16, ~[10]s, one take, no cuts]
[Camera identity: iPhone main camera, normal video mode, real handheld shake, slight
 auto-exposure and focus breathing; no gimbal feel, no big push/pull, no orbit, no slow motion.
 The camera moves through space as the person: door opens, he enters, she approaches]
[Beats: 0–2s establish/notice → 2–5s approach + eye contact held on lens → 5–8s closer,
 touch/gesture, gaze path specified (eyes → lips → eyes) → 8–10s one whispered line +
 final lean-in, ending mid-approach with natural focus change]
人物表现 (performance): [emotional thesis in one sentence] + [gaze behaviour: locks onto
 lens, slow blink, eye-tail lift] + [restraint clause: intimate but not exaggerated]
环境动态 (environment dynamics): [small physical truths — fabric and flyaway hair moving
 with the approach, keys/phone catching real reflections, warm light stable]
声音 (sound): [itemised diegetic list — door, keys rustling, air-conditioner noise floor,
 bare feet on wood, fabric friction, breath at close range; the single line "clear,
 breathy, with a trailing upturned ending"]
限制 (limits): [negative list tailored to the format]
```

Character-lock evolution: early episodes describe the heroine in text only; later ones name her and bind her to a reference — `人物锁定角色参考图：[name]` ("character locked to reference image: [name]") followed by a fixed description repeated across episodes, with dialogue-delivery spec (standard Mandarin, professional voice-actor level, slowed pace, `严禁机械腔` "no mechanical tone", lip-sync frame-accurate) and the clean line repeated separately as `干净台词："…"` ("clean line: '…'"). Repeating the exact line twice — once in the beat, once as a clean isolated quote — is a recurring trick in this series. (dichenxiang and liangdabiao forbid exactly this; see §10.4.) Transferable core: define whose eyes the camera is, forbid that person appearing, choreograph distance-to-lens as the arc, give exactly one line late in the clip, itemise diegetic sound.

### 6.4 Series continuity systems

**When to use:** episode-after-episode production with the same character(s). Four systems recur:

1. **Named character + reference + fixed paragraph:** "Use [name]'s provided character reference for her identity and body proportions. Never alter her identity." Outfit/hairstyle/makeup re-specified per episode; identity never re-described differently.
2. **Unchanging couple/duo paragraph, rotating location:** same characters and costumes, new set/plot beat per episode.
3. **Verbatim character/scene cards** (documentary template MV167): person card and scene card pasted character-for-character into every shot prompt (`一个字都不要改`, "don't change a single character"); only the bracketed action changes — `Motion only: [the shot's one action]`. Two character-lock stills （定妆图） generated first (exterior main scene + interior/completed state) as first-frame references for all shots; `不要每镜用文字重建人物` ("don't rebuild the person from text every shot"). QA rule: generate shots 1–2 first, check face/outfit drift side by side, only then batch the rest; regenerate only the drifting shot. Subtitles/logos added in post, because AI text blurs. Shot-script structure from the same template: 6 shots ≈60 s — shot 1 hook with conflict in 3 s (POV + danger + rhetorical question), shots 2–5 problem→visible-solution chain, one thing per shot, shot 6 contrast ending; one action + one camera move per shot (multi-action blurs, hands deform first); narration added separately over muted generated audio, one spoken line per shot starting at second 1.
4. **Screenshot chaining:** part 2's image input is a clear frontal screenshot from the end of part 1, with face-shape constraints restated (`脸不得变长变窄`, "face must not become longer or narrower") because the model drifts toward a narrower face in dance motion. Variant: chain clips with the keyword "continue" plus a repeated character bible; shared structure stated by its author as format+style first, character bible + action + audio in the middle, "no cartoon, no text" at the end.

### 6.5 Tempo lock (dance)

**When to use:** choreography that must land on music. Exemplar, quoted:

```text
TEMPO LOCK: 126 BPM, one beat = 0.48 seconds, downbeats at 0.1s, 2.0s, 3.9s, 5.8s. Every point lands ON a beat; the hips keep bouncing between beats and never stop. Real-time speed throughout — no slow drift, no pose holds.
```

Slot form: `TEMPO LOCK: [BPM] BPM, one beat = [60/BPM] seconds, downbeats at [t1, t2, …]. [What lands on the beat; what keeps moving between beats]. Real-time speed throughout — [banned tempo failures].` Supporting devices: **anti-metronome rule** ("no two points in a row land with the same energy; alternate sharp and lazy"); **counter-motion** (hips answer each point half a beat later; shoulder–hip counter-rotation — "shoulders follow the finger, hips refuse"); **support leg named per phrase** ("Support: right leg loaded, pelvis level"), anatomical left/right specified against mirror confusion; per-second phrase names tying choreography to musical bars ("Phrase 1 'Point & Pop', Bar 1, beats 1-2"); per-beat Avoid items ("Avoid: a still opening frame; both hands rising"). Simpler Chinese form: divide 10 s into eight ~1.3 s beats each ending `背景不变` ("background unchanged"), with global rules — real-time 1× speed, `严禁升格慢放` ("slow motion strictly forbidden"), motion blur on fast hands, hair trailing, eye contact throughout; or specify a BPM range (`BPM约100-108`) with the pickup moment landing on the drum hit.

### 6.6 Phone-realism flaw stack, minimal selfie template, era flaws, flawed-still method

**When to use:** selfie/vlog/POV realism — the repo's most transferable layer. Ask for phone flaws *by name*: handheld shake （手持轻微晃动 / 呼吸晃动感 breathing-like sway; "only slight natural shake, no violent jitter"); focus breathing / AF hunting （对焦呼吸， 自动对焦来回寻找焦点）; exposure/white-balance pumping （曝光白平衡泵动， 自动曝光轻微漂移）; rolling shutter （滚动快门）; noise-reduction smear （降噪涂抹）; platform compression blocks retained （平台压缩块保留； 移动端低码率压缩感）; sensor/ISO noise （手机ISO噪点， 暗部细小随机颗粒与少量彩噪 fine grain + slight colour noise in shadows); motion blur/trailing on fast moves （动态拖影）; wide-angle edge distortion （画面边缘轻微广角畸变）; 720p as a deliberate ceiling. Defining bans: `禁止全程锐利` (no sharpness throughout), HDR, `影棚精修` (studio retouching), `电影级浅景深` (cinematic shallow depth of field), `商业广告写真感` (commercial-ad portrait feel), `影楼感/写真感` (photo-studio feel).

Two schools on beauty filter, both present, always stated explicitly: included-but-bounded (`抖音网红美颜滤镜的真实手机前置视频；美颜柔和提亮肤色`, "Douyin influencer beauty-filter front-camera look; filter gently brightens skin" — realism as "real platform selfie") vs banned entirely. Densest stack example: one sentence combining beauty filter + shadow grain/colour noise + slight motion trailing + focus breathing + rolling shutter + exposure/WB pumping + NR smear + compression blocks + 720p, then `禁止：文字水印、全程锐利、HDR、影棚精修`.

Minimal fill-in selfie template (MV075, quoted in full because it is a template):

```text
Smartphone selfie, 9:16, arm's length, handheld shake, autofocus breathing, wide-angle distortion. [Character: age, ethnicity, skin detail, hair, outfit]. She [action]. Window light from left slightly blown out, real skin no filter, iPhone-type noise. Blurred bedroom background. Audio: room tone, breathing. NEGATIVE: airbrushed skin, CGI, cartoon, perfect symmetry, studio light, text, watermark.
```

**Era flaw lists:** pick the capture device, enumerate its failure modes. Early-2000s DV: handheld shake, imperfect composition, AF hunting, exposure changes, soft digital quality, slight noise, natural motion blur, occasional clumsy zoom.

**Flawed-still → animate (two-stage):** stage 1 generate a still — front-camera snapshot with no subject intent, slight motion blur, uneven light, slight overexposure, awkward slightly-low angle, messy composition, cluttered setting; stage 2 animate that still — same person/setting/outfit, half-face to lens, shy smile, hair touch, look out window, real ambient sound and voice. Generate the flawed *frame* first, then animate it, rather than asking video to invent flaws and motion simultaneously.

Talking-vlog script structure (MV096) for transplant: concept + character reference lock; location; outfit; hair/makeup; timed segments alternating selfie and rear camera (intro walking with line → discovery, off-camera line → product moment, sip + reaction line → small accident beat: glance down, laugh, brush off, "spontaneous and slightly embarrassed, not exaggerated" → ending walk + sign-off + turn phone outward); closing blocks for filming style, performance ("never like a model performing for a commercial"), lighting per location, audio (language + lip-sync + ambience list, no artificial narrator), realism/continuity, Avoid list. Dialogue discipline across the repo: one line placed late and quoted exactly; voice-casting spec (language/dialect, age/gender, delivery, lip-sync stated separately from the line); audio-replacement instruction for swaps (replace the source track completely; if the tool cannot, generate silent and add voice + lip-sync separately); diegetic sound lists instead of "ambient sound"; music spec as genre + BPM + instrumentation + where hits land, or explicit `AUDIO — NO MUSIC` / `AUDIO — STRICTLY NO MUSIC` (the model defaults to adding a track); narration warning — unspecified language often gets English voiceover added by itself, so mute and add narration separately.

### 6.7 Beat-grid story, transition spec, shot-state spec

- **Hook/goal/escalation/punchline grid** (MV158 bracket template): format line, `Story: [simple visual comedy with reversal]`, beats 0–2 hook / 2–6 goal / 6–11 escalation / 11–15 punchline, visual style, camera (reaction close-ups + wide for physical comedy), `Audio: [ambience/effects/voice/music]`, avoid list. Transfers directly to short UGC.
- **Concealed-hard-cut transition** (MV127): grip a vertical frame/edge; frame passing close to lens + forward motion blur conceals one hard cut at ~[t]; match central screen position and downward head angle across the cut; same room geometry, changed look/light; explicitly no morph/dissolve/flash/particles, no transformation whoosh, no music; continuity block (exactly one cut, identity and layout consistent, believable hand contact); failure-derived negatives (duplicated prop, residual garment after reveal, floating jewellery, changing geometry).
- **Shot-state specification** (MV177): each shot written as start state → process → end state, fixed camera repeated per shot; useful for expression-arc talking heads.
- **Skin/close-up spec** (fashion portrait): "refined but not perfect" （精致但不完美）; itemised flaws (visible pores, slight texture, slight foundation caking 卡粉， faint acne marks, very shallow acne pits, under-eye fine lines, nose-wing/cheek undulation, lip lines, flyaway hairs); flash logic (2–3 brief on-camera flashes, each behaving like a real event photographer's — instant, face not blown out, skin detail survives, no strobing); slow arc micro-camera; extreme close-up controls (25–40 cm distance, face 80–90% of frame, 85 mm f/2.0 look, 3 s beats, iris size stable, eyelid mechanics, lip texture preserved while parting, breath only slight shoulder/neck change).

### 6.8 One-liners / chat instructions

**When to use:** only inside an agentic app that can open links and write its own shot list — these do not port to a raw video API. Form: delegate the work ("Based on this [benchmark] video's style and shot content, remake [N] videos in the same style"; send the share link first, then the sentence, publish the best of the ten). Transferable lesson: in an agentic product the prompt can delegate shot-list writing, link-opening, and variant generation. Quality varies from clever workflow to content-free; treat as a delegation pattern, not a prompt template.

---

## 7. museaigen — T1–T7 templates

Source: [museaigen/awesome-muse-prompts](https://github.com/museaigen/awesome-muse-prompts) (MIT). A harvested corpus of 117 prompts (108 video) with no tutorial prose — the value is the prompt text itself, in English (expanded) and Chinese (generally the original, shorter; Chinese shows which phrases were load-bearing, English shows explicit specification). Three tiers: **A** short harvested prompts (100–2,000 chars; identity-lock opening + selfie-arm/POV geometry + failure-specific Avoid); **B** structured production prompts (2,000–8,000 chars; headed sections, per-beat timing, explicit optics/audio/negatives — the most directly reusable tier); **C** reverse-engineered mega-prompts (10,000–40,000 chars; frame-accurate reconstructions — mine for fragments, do not paste whole). Product/talking-head coverage is thin (one stub, one strong talking-head); supplement from aprilwu/realyoking.

Underlying reference discipline, stated once for all templates: **never say "use the reference" — assign each reference a job, and forbid it the other jobs.** Split sheet (face strictly follows left headshot; clothing/body strictly follow right three-view; text outfit explicitly demoted to fallback); character reference vs first-frame image (identity vs scene/composition/pose/light); numbered multi-reference with expression keyframes (identity image sole basis, first-frame image fixes composition/distance/light, keyframes govern expression change); appearance-only reference explicitly *not* first frame; second image for facial detail with a named distinguishing mark assigned to it; `@Image1` first-frame lock; video-reference alignment at 00.00 s. First-frame-as-identity openings, weakest to strongest: "Maintain exact facial consistency with the [source/original] image throughout: same face, unchanged facial features, face shape, makeup and hairstyle, [named locked items enumerated]" → "Use the earliest original vertical first frame generated in this chat as frame zero and as the character identity reference" → "Feed the reference image as the actual starting frame for image-to-video, locking subject silhouette, wardrobe, framing, exposure, background layers, and initial focus" — with named imperfections (freckles, mole) inside the lock so they cannot drift or vanish. Frame 0 already mid-action/already posed ("Open directly in the cheek-resting pose"; "The first frame is already in motion") kills the static-opening habit.

### 7.1 T1 — Tier-A selfie/POV (short)

**When to use:** quick selfie/POV clips leaning on a reference image for identity and model priors for the rest.

```text
Maintain exact facial consistency with the [source/original] image throughout: same face, features, face shape, makeup, hairstyle, [locked items]. [Front-facing phone camera selfie / Strict first-person POV: camera is boyfriend's eyes, he never appears, only hand/forearm at edge]. [Arm geometry / distance / angle / shake]. Opening: [already-posed action]. Then [beat]. Then [beat with glance target + pause]. Finally [return + faint smile held]. Slow, natural, continuous movements, like a casual [context] vlog. [Hair/props micro-motion]. [Setting props]. [Background extras + recession/bokeh]. [Light]. Realistic front phone camera look, slight grain, photorealistic. Avoid: [mirrored failure list].
```

Supporting mechanics: selfie arm logic (which arm, where in frame, for how long — "one arm fully extended holding the phone, that arm always at the left edge of frame… She gestures only with her free hand"; distance changes caused by elbow extension/flexion, never zoom — "The focal length remains consistent throughout"; free hand gets one job per beat; walking = slight vertical bob + random wrist drift + background parallax with named passing objects); glance anatomy (eyes first, head follows, hair lags; targets are named objects, not directions; screen-gaze vs lens-gaze choreographed as different beats; smile starts only once gaze returns); raw front-camera spec (`Ordinary phone front-camera direct output, 24–26mm equivalent wide angle, 720P, 30fps.` 普通手机前置直出，24—26mm等效广角，720P，30fps。) or the opposite filtered pipeline specified just as explicitly (beauty-filter smoothing, overexposure on close approach, low-light colour noise, compressed shadows — pick one phone pipeline and specify its artifacts; "realistic" alone specifies neither); shared-exposure rule ("The subject and environment share exposure, color temperature, and light source direction." 人物与环境共享曝光、色温和光源方向 — the anti-compositing clause, with `no separate facial fill light`); background extras unposed, occupied, not looking at camera, moving independently, used as foreground depth/framing.

### 7.2 T2 — Tier-B two-segment identity binding

**When to use:** >10 s UGC built from segments — the corpus's best template for it. Quoted structure:

```text
[Character Consistency Lock]
Use the same character reference image for both segments. Strictly maintain consistent
facial bone structure, eye spacing, nose-to-lip ratio, hairline, and body proportions.
The first-frame image defines the scene, composition, pose, and ambient lighting.
[one-paragraph character description: age, face, brows, eyes, nose, lips, makeup, skin, hair, outfit, demeanour]

[Segment 1 | 8 seconds | <location> <shot type>]
Bind the heroine's identity to the character reference image and use the <location>
first-frame image as the opening frame.
Scene: …
Camera: 9:16 vertical, phone front-facing wide-angle selfie, one-handed, at arm's
length, slightly above eye level, chest-up medium close-up, one continuous take. …
0–2s: … 2–5s: … 5–8s: … (ends on near-frontal face)

[Segment 2 | 7 seconds | <location> <shot type>]
Continue using the same character reference image, start from the <location>
first-frame image, and carry over the facial features, makeup, outfit, and hairstyle
from the previous segment.
Scene: … Camera: … 0–2s / 2–5s / 5–7s …

[Realism and Cinematography Constraints]
Ordinary phone front-camera direct output, 24–26mm equivalent wide angle, 720P, 30fps.
Subject and environment share exposure, color temperature, light source direction. …
Preserve natural pores, slight redness around nostrils, light shadows under eyes,
realistic skin diffuse reflection, fine grain in shadows, slight motion blur,
phone compression texture.
No face drift, facial feature reshaping, oily shiny skin, porcelain-white smoothing,
separate facial fill light, mechanical blinking, stiff smiling, extra limbs,
digital zoom, or gimbal floating feel.
Match the two segments with a hard cut at a similar frontal framing.
No on-camera speaking, no subtitles, no music; only ambient location sound.
Voiceover and background music are added in post.
```

Key moves: (1) identity binding sentence repeated at the head of *each* segment, not only the preamble; (2) each segment gets its *own* first-frame image for scene/composition/pose/light while identity stays global; (3) segment 1 ends and segment 2 begins on similar near-frontal framing so the hard cut matches （两段以相近的正脸景别匹配硬切）; (4) carry-over list explicit (features, makeup, outfit, hairstyle); (5) audio policy global (ambient only, VO/music in post — 全程无口播、无字幕、无配乐，仅保留现场环境音。旁白与背景音乐后期添加）. Note this template *does* include a one-paragraph character description inside the lock — see §10.1 for when that helps vs hurts. Variants: multi-shot (5 shots, hard cuts on music beats, "face and outfit must remain unchanged across all 5 shots", supplement beat filling to 10.00 s); stitched-segment ("31.4s, generated in four segments then stitched" with segment list); dance (identity locked from first frame, choreography in 1.5 s blocks, "each sequence performed once without looping previous moves", feet planted/pelvis stable).

### 7.3 T3 — Tier-B storyboard

**When to use:** multi-shot pieces with a split reference sheet and music-beat cuts.

```text
Character [split-sheet roles + fallback outfit] / Scene [set + extras direction] /
Lighting / Camera [device, height, orientation] /
Storyboard Shot [N] | [t–t]s | [title] [Camera; sub-second beats] /
Style / Audio [music + cut-on-beat or ambient only] /
Parameters [duration, ratio, resolution, fps] / Negative prompt: [...]
```

Timing granularities: beat timing (0–2 / 2–5 / 5–8 s blocks, each = one gaze target + one head/body action + one camera state; cut points to two decimals when landing on music, e.g. shots at 0.00–1.97 / 1.97–3.37 / 3.37–5.33 / 5.33–7.27 / 7.27–8.73 + supplement 8.73–10.00); sub-second action timing inside each shot (0.40 s-scale sub-beats, one verb each, hand/foot/gaze tracked separately); labelled supplement/extension tail filling duration without inventing new action ("(Supplement) Shot 5 continuation | 8.73–10.00"; the end is a hold, not a new gesture). Anti-mechanical-timing clause for talking heads: "The time frame is only a rhythmic reference; prioritize delivering the lines completely and fluently. Avoid mechanically timing the shots, deliberately slowing down, and avoiding leaving several seconds of silence after finishing too early." Timing serves speech, not vice versa.

### 7.4 T4 — Tier-B sectioned portrait/selfie

**When to use:** single-take portrait/selfie with explicit optics and composition. Two sectionings:

```text
[Subject Appearance & Makeup] / [Hairstyle & Clothing] /
[Setting, Lighting & Smartphone Look] / [First Frame & Camera Position] /
[N-Second Continuous Action beats] / [Audio & Character Consistency]
```

```text
[Base] / [First-Frame Composition] / [Subject, Makeup/Hair, Wardrobe] /
[Light, Color, Lens] / [timed beats] / Continuity / Negative
```

Composition geometry in percentages/fractions instead of "close-up": face share ("face occupies about 70-75% of the frame… face midline at about 48% of frame width, eyes about one-third down from top edge"); landmark coordinates tracked across a push-in; headroom fractions ("one-fifth headroom", "~1/7 headroom, eyes around upper third"); diagonals and thirds; cropping as style (crown cropped by top edge; eyes cropped out in final extreme close-up with "Do not pull back to a full face at the last moment"; deliberate imperfections kept — "Keep the two moments her face drifts to the edge of frame, the one where the hand blocks the view… no auto-centering"). Optics: front camera 24–26 mm equivalent, arm's length, named distortion limits ("nose tip and chin slightly enlarged by close perspective"; "avoid touching the lens or creating exaggerated wide-angle distortion"); fps as part of the spec (24 fps film/reconstruction with total frame count, 30 fps phone, 60 fps where focus travel must be smooth); resolution as realism spec (540×960 deliberately low, 720×1280 phone, 1080×1920 storyboard), not quality boast; focus behaviour scripted (rack focus by time, focus breathing allowed, brief drift on quick turns, focus order specified, "constant sharp focus" listed as a *failure* for phone footage). Skin as inventory, never "realistic skin" alone: canonical list "clearly visible pores, subtle skin texture, slight makeup creasing, faint blemish marks, very shallow acne scars, fine under-eye lines, natural contour variation around the nostrils and cheeks, lip lines, and a few stray baby hairs and wispy hair edges"; short inventory "Preserve natural pores, slight redness around the nostrils, light shadows under the eyes, realistic skin diffuse reflection, fine grain in the shadows" （保留自然毛孔、鼻翼微红、眼下浅阴影、真实皮肤漫反射、暗部细颗粒）; skin optics (semi-matte base, soft diffuse reflection, highlights not blown, warm skin kept inside cool environment). Per-second micro-expression scripts: only eyelids/lips/brows/finger position change, one state per second with half-second waypoints, framing locked; smile life-cycle scripted as onset → peak → decay with anatomy; mouth state specified per beat.

### 7.5 T5 — Tier-C reconstruction

**When to use:** reverse-engineering a specific existing clip, or mining micro-techniques (how to describe a blink, a glance, a focus pull, a hair lag, an exposure change). Do not paste whole for new work — over-fitted to one source clip.

```text
Generate [duration 2dp]s, [ratio], [fps], [total frames, first 0 last N-1], timing from frame 0.
[First-frame identity/composition lock].
[Continuous Timeline beats at 0.01–0.3s granularity] /
[Character, Fabric and Action Details — simultaneous with timeline] /
[Space, Lighting and Phone Imaging] /
[Phone-Holding Path and Frame Continuity] /
[Sound and Action Rhythm] /
[Small Variations Between Key Frames] /
[Negative Prompt | can be placed in separate negative field — grouped by system]
```

Frame timing form: "10.00s, 600 frames (first 0, last 599), timing from frame 0"; beats like "[00.90–01.80] Focus Reaches Eyes — ~00.90 eaves edge and scarf texture lose sharpness. ~01.05 forehead and eye sockets separate; 01.15 eyes/nose bridge discernible; 01.30–01.33 stable clarity on pupils…" Grouped negatives by system (hair group, outfit group, hands group, background/geometry group, skin group, text/UI group), each banning the specific wrong alternatives the model might substitute. Arm-driven arc fragment: "Simulate an arm-driven 3D arc with depth variation: Segment 1 drops from high selfie height while moving inward to minimum distance at the jeans; Segment 2 pulls back at steady height, sweeping from front waist to side waist to restore beach depth; Segment 3 lifts from side waist back to face, overshooting wrist roll to tilt sideways before easing upright. Transitions happen mid-motion. Body motion is far smaller than camera travel."

### 7.6 T6 — Retro nostalgia

**When to use:** era-camera pieces (80s/90s, CCD, DV).

```text
[Year, time, place]. [Prop inventory]. [Film stock/grade/grain/halation].
[One slow camera move]. [3–4 ambient micro-motions]. No garbled text.
```

Device specs: CCD compact — "direct flash, color grain noise, cool cyan tint, JPEG compression feel"; old DV — "low resolution, slightly blurred dreamy soft focus"; 35 mm film grain for retro/blue-hour.

### 7.7 T7 — Transition

**When to use:** outfit-change/makeover tricks with a concealed cut.

```text
CORE [mechanism + concealed cut time] / IDENTITY [same across change] /
FIXED SET [geometry preserved] / SCENE 1 beats /
CONCEALED HARD CUT AT ~[t]: match position + head angle, delete scene-1 props /
SCENE 2 beats / LIGHT/TEXTURE / AUDIO /
NEGATIVE [morph, residual props, geometry change]
```

### 7.8 Dance and documentary patterns

Dance: 9:16, 10 s, 24 FPS, [138] BPM, static eye-level, one-fifth headroom, first-frame lock, 1.5 s choreography blocks, feet planted/pelvis stable, no looping previous moves, no music/dialogue/subtitles/watermarks in generation. Documentary portrait: "[Genre] documentary photography. [85mm] portrait prime, shallow depth of field. Close-up of [subject]; ultra-detailed skin texture, [gaze], [age detail], very subtle natural breathing and eye micro-movements. Background: slightly blurred [setting] under [light]. Side backlight outlines the facial contour, deep restrained shadows, low-saturation film grade, authentic film grain. [16:9], [10] seconds, locked-off camera with slight micro-shake, one continuous take; strictly no AI over-smoothing or plastic sheen, retain raw gritty documentary texture." (Grade superlatives are filler; lens/skin/motion/negative are functional.)

Audio direction across the corpus: default Tier-B policy ambient-only with VO/music in post, or music kept with cuts on beat; named ambient inventories ("quiet room ambience, soft slipper footsteps, faint clothing rustle, light glass-door sliding, subtle jewelry sounds"); dialogue discipline (exact lines quoted, language/accent specified, "Do not swallow words, omit words, repeat words, or add extra dialogue… only brief natural pauses between sentences", voice character, single consistent voice, lip-sync, no other voices/VO/music/subtitles); off-camera voice as character (boyfriend never seen, "only his voice and laughter can be heard"); music spec as BPM + genre + instrumentation + sync points. Camera-operator character: handheld is never just "shake" — wrist drift, walking bob, lagging recentering, imperfect distance adjustment creating brief soft focus, chasing a hand then catching up ("Keep the brief lag between her reaching out and the camera chasing after"), nodding subtly at a whispered line; negatives "gimbal floating feel", "perfectly stabilized camera movement", "violent camera shake". Light events: 2–3 brief flashes ("quick bright pulse that immediately subsides, face never blows out, skin detail stays intact", no continuous strobing), sunlight sweeping across cheek at a shade boundary + squint, neon scanning across face, exposure settling after too-close approach, brief overexposure preserved as realism; light source count/direction continuity-locked.

---

## 8. imaginevid — shot template, count-lock, audio formula

Source: [imagineVid/Awesome-muse-video-prompts-and-skills](https://github.com/imagineVid/Awesome-muse-video-prompts-and-skills) (editorial text CC BY 4.0; case prompts remain their creators'). A small evidence-disciplined case library: 9 prompt records, only 3 labelled exact official prompts, the rest maintainer reconstructions — keep provenance labels attached if reusing case text. Its reusable value is one formal template, a short directing doctrine, and phrasing patterns for counts, continuity, and audio. No case contains dialogue or music, and no prompt states an aspect ratio despite the template having a slot for it; the dialogue example below is a synthetic test fixture, labelled as such.

### 8.1 The shot template

**When to use:** first draft of any single shot; the minimal complete brief. Slot order is the technique.

```text
[DURATION + ASPECT RATIO]. [SUBJECT] performs [VISIBLE ACTION] in [SETTING]. Camera: [FRAMING + MOVE]. Beats: [TIMED ACTIONS]. Audio: [DIALOGUE + FOLEY + AMBIENCE]. Preserve: [IDENTITY / PRODUCT / LAYOUT]. Avoid: [FAILURE MODES].
```

Format first, then subject-action-setting as one sentence, then labelled directing clauses — Camera, Beats, Audio, Preserve, Avoid. Doctrine around it:

- **Separate scene variables from directing logic.** Scene variables (subject, setting, spoken line, product) get swapped; directing logic (tested camera path, beat structure, sound plan, continuity rules) gets preserved. Reuse = replace the variables, keep the logic. This is the repo's central claim about what makes a prompt a "skill" rather than a one-off.
- **Start simple, add constraints only against a visible need, iterate one variable.** Verbatim rule: "Begin with one action and one camera idea. Add timing, audio, and preservation constraints only when they solve a visible production need; then change one variable at a time between generations." (The case prompts themselves are mostly maximal constraint stacks — reconstructions written after seeing results, best read as post-hoc inventories of everything that had to stay true.)
- **Six directing principles:** (1) start from text or a frame — input mode (text-to-video / image-to-video / editing / extension) is a first-class field; (2) direct observable motion — blocking, momentum, object interaction, physical consequence, weight/contact/acceleration/balance, not mood adjectives; (3) write beats, not a synopsis — beginning, turn/obstacle, payoff inside ~10 s; (4) generate sound with the scene, synchronised to visible actions; (5) lock exact counts and identities; (6) protect continuity explicitly — a Preserve clause, not a hope.
- **Classify by the production problem** with a removal test: "Choose the category whose defining instruction would most change the result if removed." Naming what a prompt is actually testing tells you which clause to protect when adapting it. Families: physical motion & temporal consistency; animals/counting/subject continuity; native audio/dialogue/foley; camera language & immersive POV; commercial story beats & product motion; stylized animation & educational motion.
- Format framing in practice: duration up front tied to a single continuous moment ("one continuous approximately ten-second moment", "Create a bright ten-second tabletop commercial"); medium/register declared early ("photorealistic", "authentic home-video look", "Photorealistic, natural lighting and physics, believable real-world footage. Not a cartoon, not stylized."); one continuous shot as default, cuts named explicitly where the format demands them; handheld imperfection dosed with restraint words ("subtle handheld drift", "slightly imperfect handheld framing with natural shake", "stabilized handheld camera move with believable inertia").

### 8.2 Count-lock formula

**When to use:** exact numbers of subjects/objects must survive motion — extras, products, props, garnish, fingers-by-proxy. The strongest repeated pattern in the repo. Canonical form, stated four ways in four sentences: "exactly FIVE ducklings" (capitalised), "exactly five ducklings in total — the same five throughout the entire video", "Never add, remove, duplicate, or change the number of ducklings", "keep all five visible and consistent from start to finish". Generalised:

```text
exactly [N] [subjects]. exactly [n] [subjects] in total — the same [n] throughout
the entire video. Never add, remove, duplicate, or change the number of [subjects].
Keep all [n] visible and consistent from start to finish.
```

**State the count → state sameness over time → forbid add/remove/duplicate → require continuous visibility.** Variants: six guests + "no duplicated guests, no changing table layout"; count change as plot ("juggles three oranges, adds a fourth, drops them all" — the count change *is* the story, with "a clear beginning, turn, and payoff"); garnish count locked during a pour ("without changing the bottle or garnish count… no duplicate fruit"). Identity lock in the same grammar: "Keep the panda's facial features, fur pattern, body proportions, and eye line consistent through every movement"; "Keep the same subject, clothing, architecture, lighting, and wet-ground geometry throughout one continuous shot"; "Keep every prop materially consistent". Continuity inventory to name each time: face/wardrobe, product geometry + exact label text, layout/geography, light, counts — then mirror the likeliest drifts in a short Avoid tail. Delayed-action device: one subject struggles, then succeeds, while the group holds still as a continuity reference — delay creates the arc.

### 8.3 Minimal brief and labelled-clause variants

**When to use:** testing whether a strong single action needs direction at all. Minimal pole: "A baby panda tumbling head over heels down a small grassy slope." One subject, one action, one setting — the template's first sentence only; the repo frames it as a study in how little direction a strong action needs. Official short forms compress the same logic: "A mother duck leads exactly five ducklings toward a curb; the fifth struggles, then hops up to rejoin the same group. Never add, remove, or duplicate a duckling."; "First-person night walk beside a half-frozen pond in falling snow, with warm lamplight on dark water, natural handheld gait, footsteps, breeze, reeds, and quiet winter ambience." (POV immersion built from gait + ambience + reflections, no move verbs beyond strolling.)

Synthetic fixture examples (the repo's only dialogue/performance specimens, invented for tests): "Slow dolly toward the performer as she delivers one quiet line. Keep her face stable, place rain ambience behind the dialogue, and time a distant thunder hit to the final glance." (Camera move bound to line delivery; ambience explicitly *behind* dialogue in the mix; one effect timed to a facial beat.) And: "Video prompt: A courier runs through a rain-soaked alley. Camera: low tracking shot, then a sharp orbit at the corner. Audio: footsteps, rain, one passing train. Preserve the red jacket and facial identity." (Two-part camera move with the turn placed at a spatial landmark; one passing-train sound as punctuation; wardrobe colour as identity anchor.) Pattern-naming example for titles: "Low tracking chase with timed tunnel audio" — camera move + action + audio device, not subject.

### 8.4 Commercial three-shot and text-lock

**When to use:** product films with a deliberate finishing frame. Commercial brief = product + audience + beat sequence + motion plan + finishing frame. Three-shot structure with cut points named: "Open on… Cut to a side macro shot as… Finish on a close hero shot…" — opening frame, process shot, branded finishing frame. Observable-motion phrasing: "continuous liquid stream, rising bubbles, realistic refraction… small splashes"; physics nouns as constraints ("believable contact shadows", "consistent elephant scale", "realistic inertia", "believable contact with the ground", "natural eyelines"); reaction beats directed like blocking ("notice it and react with restrained surprise, then laughter" — restrained first, which reads as realism).

Text/label lock: exact strings in quotes, locked — 'the exact words "BLUSH FIZZ" and "SPARKLING LEMONADE" readable and unchanged'; "the same fictional logo in the lower right" (position specified); "no warped label, no extra text". Educational labels as props: cards marked "LOW SPEED / HIGH PRESSURE" swapped for "HIGH SPEED / LOW PRESSURE"; "clean English labels… no extra equations, no warped text". Fictional brand invention avoids trademark issues: "a fictional sparkling pink lemonade named…".

### 8.5 Audio formula

**When to use:** every brief — sound is part of shot design, specified in the brief, synchronised to visible actions. Formula: **room tone/ambience bed + foley bound to visible actions + one payoff sound** on the final beat; dialogue (fixture) sits in front of ambience, with one effect timed to a facial beat.

```text
Audio: [ambience bed] + [foley tied to each visible action] + [one payoff sound on the final beat].
```

Specimens: "room tone, quiet cutlery, chair movement, and a soft elephant breath" (ambience + social foley + the impossible subject's breath as the tell); "AUDIO: quiet room tone with crisp foley" (labelled clause, minimal); "soft webbed footsteps, tiny chirps, room tone, a small scrape at the curb, then a bright chirp when the last duckling succeeds" (foley sequenced to beats, final chirp = payoff marker); "the faint trickle of unfrozen water, a soft breeze through the reeds, distant snow-muffled stillness, and gentle footsteps in the snow" (layered ambience, no music, no dialogue); "crisp pour and fizz sounds" (product foley only); "gentle tick-and-whoosh Foley" (sound matched to medium); "Sync footsteps, fabric movement, water splashes, and the bell with visible actions" — explicit sync instruction, each sound bound to a visible event, with the ringing bicycle bell planted in the action sentence ("slides to a stop beside a ringing bicycle bell") so the sound has a visible source. Plant the sound source in frame.

Evidence discipline worth importing into any prompt library: a case is publishable only as a bundle (complete brief + canonical source + attribution + playable video + input mode + model evidence + one primary workflow); verbatim vs completed vs reconstructed must be labelled, reconstructed language never presented as verbatim; popularity is not evidence; keep the source's dialogue, timing, camera, audio, count, and continuity constraints exactly; don't invent version numbers, APIs, or availability; keep known model limitations visible.

---

## 9. aprilwu1988 — master structure, talking-head sales, live-selling, camera specs, placeholders

Source: [aprilwu1988/muse-video-prompts-plus](https://github.com/aprilwu1988/muse-video-prompts-plus) (MIT). A Chinese library of 366 paste-ready prompts in 41 categories, each with Chinese + English prompt, negative field, aspect/duration/reference flags, shots/camera/lighting/sound/grading decomposition, three restyle variants, and three `fix` troubleshooting recipes. Quality is stratified by production block: MP001–050 (e-commerce/tech/food) and the beauty/drama blocks are entry-specific and most trustworthy; later blocks reuse identical negatives/fixes/camera across whole categories, and MP303–366 English is an untranslated template (use Chinese only there). Net assessment from the extraction: treat this repo as the **skeleton and the failure list**, not the skin — its default face is polished commercial realism (centred, smiling, evenly front-lit, slight smoothing, freeze-frame endings), so realism texture must be layered in from elsewhere. Its e-commerce/talking-head material is, however, the best sales structure in the eight repos.

### 9.1 Master structure

**When to use:** the default skeleton for commercial/UGC prompts, especially reference-locked person/product work. Canonical order, verified against the data:

```text
画幅 + 时长 → 主体（参考图锁定）→ 场景 → 光线 → 运镜 → 分镜动作（按秒写节拍）→ 风格质感 → 声音（环境音 / 台词 / 音效）→ 避免项
Aspect + duration → subject (locked by reference image) → scene → lighting → camera movement → shot-by-shot action (beats written by the second) → style/texture → sound (ambience / dialogue / effects) → avoid-list.
```

Slot form with the library's working details:

```text
画幅[9:16]竖屏，时长[N]秒[，全片锁定同一主体、同一场景，不换人、不换产品、不跳背景]。
主体：[人物/产品]，以参考图为准，[锁清单：长相、发型、服装 / 颜色、色号、尺寸、材质]，[动作定位]。
场景：[地点]，[背景处理]，[台面/画面内只留什么]。
光线：[主光类型与位置]，[色温K]，[眼神光/肤色要求]，[背景压暗档数]。
运镜：[焦段]mm f/[光圈]，[机位高度相对身体/家具]，[运动方式]，[手持感程度]。
分镜动作：0-[a]秒[动作+台词]；[a]-[b]秒[动作]；[b]-[N]秒[动作+台词，定格/收尾]。
风格：[氛围定位]，[语速]，[色调：温度族+饱和克制+高光不过曝+暗部不死黑+肤色守护+轻微颗粒]。
声音：[人声优先/无台词]，环境音[轻/极轻底噪]，[动作音效逐项]，音乐[垫底不抢台词]。
避免：[top 3-5 失败项]。
[执行要点：全程锁定白平衡与曝光，主体始终居中构图，关键动作放慢一档并停留半秒，成片逐帧检查产品完整与文字清晰。]
```

Three structural commitments: **parameters first** (aspect + duration open the prompt, before any content); **beats by the second** (3–4 timed beats tiling the full duration, each one action plus one camera behaviour — the single most transferable habit in the library); **avoid-list twice** (a short 避免 clause naming 3–5 top failures inside the prompt, then the separate negative field expanding to 8–12 items — in-prompt is the curated top-3, the field is the full list). The bracketed opening lock (`全片锁定同一主体、同一场景，不换人、不换产品、不跳背景`, "lock the same subject and same scene for the whole film; no changing person, no changing product, no background jumps") and closing execution-points sentence come from the most disciplined block (MP001–050); 30 of those 50 append a final-check sentence (replay and verify no product deformation, no garbled text, complete fingers, clear sound layers; re-shoot the offending shot per the fix recipes).

Reference discipline inside the subject slot: `以参考图为准` ("the reference image is authoritative"); enumerate what is locked — 长相、发型、服装 (face, hairstyle, outfit) for people, colour/shade/size/material plus `完好无损` (intact) for products; fashion locks 面孔、发型、妆容、身材 (face, hairstyle, makeup, build), beauty locks 长相、妆容、发型， outfit locks 身材、服装、发型 — each category names its own lock-list. Pair the lock with its negation (`不换人、不换产品、不跳背景`; `全片同一人物、同一服装、同一场景，不跳变、不闪烁`, "same person, same outfit, same scene throughout; no jumps, no flicker"). Two-reference division of authority exists once (face follows reference 1, makeup look follows reference 2) — rare here, valuable.

Craft defaults to fill slots with: focal length by format — 24mm f/2.0 front-camera selfie equivalent, 28mm f/2.0 POV "close to real vision", 35mm f/1.8–2.0 general vertical workhorse, 50mm product/portrait, 85mm f/1.4–1.8 beauty/fashion close-up, 100mm macro texture; camera height relative to body or furniture （机位与眼睛齐平 eye level, 与桌面齐平 table level, 贴近地面15厘米 15 cm from the floor) rather than abstract angle; lighting as key/fill/rim with positions (45° side-front key, reflector/LED fill, rim for hair/shoulders), named Kelvin (5600K/3200K/5500K/5000K most common), background one/two stops darker, bounce board under product, dark cloth against metal reflections, backlight to make steam/mist/rain visible （逆光显形）, symmetric equal-brightness face lights for before/after, white balance/exposure locked so skin and product colour cannot drift; grade formula = temperature family + saturation restraint + soft highlights no blow-out （高光柔和不过曝） + shadows not crushed （暗部不死黑） + skin-tone guard （肤色红润自然/暖而不黄， ruddy-natural / warm-but-not-yellow) + slight grain, product entries adding colour-truth guards （白色机身不死白 white body not blown to dead white; 黑色有层次 black with layering; 红色不溢出 red not overflowing); sound in four layers (ambience very light and explicitly below action sound; action sounds = exact foley of the beats; music underneath, low, not stealing dialogue; dialogue policy by genre — demo entries mostly 无台词， talking entries one or two short lines, selfie entries "keep only one or two short spoken lines; bridge the rest with ambience and music"). Known weakness: almost no voice description (no accent/age/timbre/distance-to-mic) — voice realism must come from realyoking/dichenxiang/masonmosen.

### 9.2 Talking-head sales structure

**When to use:** UGC product talking-heads — the core template for selling to camera (MP014–016). Strict three-beat structure, 9:16, reference-locked, 8–12 s:

```text
9:16, [12]s. [Person] holding [product] (match reference; [shade/spec]), talking to camera,
natural makeup. [Home setting], blurred background, only product + one tool on surface.
Frontal soft light [4800K], catchlights clear. 35mm f/2.0 front/selfie angle, slight
handheld, eye height.
0–4s raise product, hook line (audience call-out + personal-use claim / verdict first);
4–8s demo on camera (apply / press play / assemble);
8–12s show result, verdict line (one spec number + audience + CTA), hold product, smile.
Friend-sharing style, natural pace. Clear voice first, light room tone, action sounds
distinct, music underneath. Avoid lip-sync mismatch, face distortion, product deformation.
```

Beat logic: **0–4 s hook + product in hand** — greet, name the find, verdict first ("Girls, I found a gem of a blush"; "I've used this speaker for two weeks — verdict first: worth it"; "Renters, look at this — this organizer is genius"): audience call-out + personal-use claim + verdict in one short line. **4–8 s demo on camera** — apply it, press play and show the bass vibration, snap the organizer together and load it: the claim is shown, not repeated. **8–12 s verdict + CTA + freeze** — one spec number maximum, audience named again, product raised, smile held ("Brightening and so natural — go get it"; "30-hour battery, dorm essential"; "No drilling, rock solid, link bottom-left"). Camera: 35mm f/2.0, eye or chest height, static medium shot with slight handheld feel, push in only for the demo beat, pull back for the verdict. Light: frontal soft light (ring light 4800K beauty, daylight + warm desk lamp tech, warm 3500K home lifestyle) with catchlights named （眼神光清晰）. Sound: clear voice first, room tone light, action sounds distinct, music underneath. Fixes: shorten lines to ≤8 Chinese characters, record-then-sync or segment-and-splice, lavalier close-mic, lock colour temperature for shade truth.

Best single entry (MP014, blush) in English form: "Vertical 9:16 video, 12 seconds. Subject: a young woman holding a [blush] (match the reference image; shade [peach]) and talking to camera. Setting: a bedroom vanity, soft blurred background. Lighting: gentle ring light, bright face. Camera: front-facing selfie angle with a slight handheld feel. Timeline: 0-4s, she raises the product and greets: 'Girls, I found a gem of a blush'; 4-8s, she applies it on her cheek, blending with a finger; 8-12s, she shows the finish: 'Brightening and so natural, go get it', holding a smile. Style: best-friend sharing vibe, real and warm. Audio: clear voiceover-style speech, quiet ambience, light music. Avoid: lip-sync mismatch, distorted face, warped product."

### 9.3 Live-selling structure

**When to use:** livestream-commerce clips (MP303–310: opening hook, flash-sale countdown, detail demo, co-host Q&A, raffle, clearance, talent-plus-product, after-sales Q&A). Each has exactly one written line inside a three/four-beat structure ending by pointing at the screen （指向屏幕下方/左下角小黄车， point below the screen / at the cart icon).

```text
9:16, [10–12]s. Host centre-frame in stream room, product wall behind.
Three-point soft light, rim on hair. 50mm f/2.8 eye level medium, slow push-in
then slight pan.
0–3s greet/wave, point at product wall; 3–7s pick up product, demo/detail;
7–10/12s point below screen / at cart, one claim line only.
Ambience room tone, action sounds, music low under dialogue.
Avoid shake, overexposure, clutter, lip-sync mismatch, text over face,
oversaturation, product glare.
```

Detail-demo variant (MP305, Chinese only in repo): host at a demo table, softboxes both sides + top fill killing shadows, no harsh product glare; 85mm f/2.0, push to hand close-up, pan across packaging, return to medium; beats greet-and-pick-up → squeeze and spread, show absorption → pan the ingredient text → hold up, summarise, look at camera; one line making one claim while the product is being used ("The texture is light, it absorbs fast, the ingredients are all written here"). Weaknesses to repair when borrowing: no reference-lock language in the text despite the flag, identical negatives/fixes, generic host with no identity description — the reference image is expected to do all the work. Add masonmosen's reference-scope line or aprilwu's own lock-list.

### 9.4 Selfie / POV camera specs

**Selfie vlog camera (MP065)** — when to use: phone-in-hand vlog grammar.

```text
Selfie-vlog perspective: she films herself with a phone, the lens is the phone's view.
Identical to reference: same face, hairstyle, [outfit]. 24mm f/2.0 front-camera
equivalent, eye height, person centred slightly high, handheld slight shake,
true-to-life feel. Beats: greet → activity → sign-off; one or two short spoken
lines only, bridge with ambience and music.
```

Chinese anchor: `自拍Vlog视角：人物手持手机自拍，镜头即手机视角` ("Selfie-vlog perspective: the person films herself with a phone; the lens is the phone's view"), `真实生活感` ("true-to-life feel"). Keep the camera definition and beat shape; discard the pasted ring-light/smoothing boilerplate that follows in the Chinese entries (ring lights in metros and airports are template error).

**POV camera (MP053)** — when to use: first-person partner/friend POV.

```text
First-person POV: camera person never in frame except occasional hand/forearm.
Subject identical to reference. 28mm f/2.0, eye height, handheld slight shake,
close to real life. No dialogue, only laughter and room sound.
Fix: delete all full-body/face description of the camera person.
```

Chinese anchor: `第一人称男友视角：男友全程不入镜，只偶尔出现手或前臂` ("First-person boyfriend POV: the boyfriend never appears on camera, only an occasional hand or forearm"). The fix is subtraction as a prompting move: if the camera person appears, rewrite him as only a hand/forearm and delete every full-body/face description.

### 9.5 Demo, before/after, unboxing, beauty suffix, variant rule

**Product demo / before-after (MP007, MP011, MP012)** — credibility grammar:

```text
Lock same subject/scene; no person/product/background change. Symmetric
equal-brightness light both sides, same angle/light for before and after,
labels only "Day 0 / Day 14". One continuous take, no cut, for the proof action.
Texture close-up beat (droplet, stretch, sheen). Lock white balance/exposure;
key action slowed one notch, hold half a second; final frame-by-frame check:
product intact, text legible, fingers complete, sound layers clear.
```

Details: same arm/angle/light Day 0 vs Day 14; tissue-press proof; thermometer number held in frame; split-face comparison with left/right light identical, no single-side shadow, zero skin-tone banding across the split, concealer edge soft, highlights restrained; fix for mask-like finish = halve the product, many light pats, turn off beauty smoothing, keep only natural light.

**Unboxing** — foley-first sound (ribbon friction, magnetic snap, crinkle, crunch), texture close-up beat (twist the lipstick bullet, droplet hanging on the dropper, serum stretching on the back of the hand), bounce board lifting the product base. Blind-box variant (most "real vlog" entry): deliberate imperfection arc — handheld wobble first, stabilise for the reveal; suspense beat (card before figure); gasp reaction before product freeze. Promo mechanics are the weakest for realism — animated price tags and ticking countdowns are exactly the rendered-text failure the negatives warn about; the fix (static caption, one number, system font, lower-third placement) is the right retreat.

**Beauty realism suffix (MP267–276)** — the library's realism high point; append to beauty/close-up prompts:

```text
Keep real pore texture, don't over-smooth, don't over-sharpen makeup edges.
Close-ups only where the look is finished, don't stay glued to the face.
Slow hands half a beat. Cut points on action changes. Product/makeup colour
truth first, colour temperature locked throughout. Hold the final reveal one
second, no stickers, no filter switch before the end.
```

Chinese anchors: `肤质保留真实毛孔感，磨皮不要过重，妆容边缘不要锐化过度` ("keep real pore texture in the skin, don't over-smooth, don't over-sharpen makeup edges"); `特写只在妆容完成处停留，不要全程贴脸` ("close-ups only where the makeup is finished, don't stay glued to the face"). Outfit entries add a rare imperfection-positive instruction: `服装褶皱自然不要刻意抚平` ("garment wrinkles natural, do not deliberately smooth them away"). Drama block performance direction: emotion in stages （神态从茫然转为震惊再转为坚定， blank → shocked → resolute), `眼神层次先行，台词只在情绪顶点出口，哭笑都要收着演不要过火` ("let the eyes lead; the line comes only at the emotional peak; keep crying and laughing restrained, don't overact").

**Variant rule** — when to use: restyling an existing prompt. Change exactly one named axis (pace: fast-cut every ~2 s vs slowed cinematic; temperature: warm/cozy vs night/cool; scale: close-up detail; music), restate duration+aspect, re-assert `主体与服装全程不变` ("subject and outfit unchanged throughout") plus `避免穿帮与换人` ("avoid continuity breaks and person-swaps"). The variants themselves are too templated to quote as creative prompts; the discipline is the lesson.

**Other category structures in one line each:** multi-shot beat-cut = four 2–3 s vignettes, same person/outfit/home, cuts on the beat, fix = open each vignette with a same-angle reference close-up to re-lock the face; transitions = locked camera, blink/turn/mirror/door as cut point, identical light before/after, outfit change allowed only at the named switch point; fashion = reference-locked face/hairstyle/makeup/build, rule-of-thirds, walk → orbit → look-back freeze → push-in, three-point softbox, film grain (beautiful structure, zero spontaneity); tech review = rotate body, macro screen, one number on screen, freeze on body; food = backlight for steam, oil sheen, one bite with reaction, foley louder than music; local-discovery = handheld 35mm follow-in with slight breathing feel, greet at door, signature thing in close-up, one short line to camera, freeze; long-form = three/four-act 15–20 s structures with voiceover per act and progressing camera grammar (push-in → orbit → pull-back); one-liners = English one-liner over full Chinese structure (the short prompt is a summary, not the recipe).

### 9.6 Placeholder system

**When to use:** product/spec swap-in prompts. Two bracket systems exist; do not confuse them:

1. **Product/spec placeholders** — 39 entries, 83 bracketed slots: product noun + 1–3 verifiable spec slots (size, colour, capacity, a number that will be shown on screen), e.g. `([lipstick/foundation], [shade], [color])`, `([benchmark score])`. Placeholders are **pre-filled with plausible example values** （墨绿 dark green, 500ml, 68℃) rather than left blank — the user edits values, so prompts run as-is. One number on screen maximum.
2. **Section-label brackets** — headings, not fill-ins; a naive placeholder parser would mistake them for slots.

Limits: no price placeholder despite README claims (promo entries hard-code prices/countdowns); no placeholder for person name, dialogue, brand, or CTA link — dialogue is written out in full. The implied "fill-in-the-blank generator" is a product-spec swapper, not a general prompt builder.

---

## 10. Conflicts between repos — and which to pick when

### 10.1 Describe the face in text, or not?

The sharpest split. **liangdabiao and dichenxiang: do not describe it.** Face handed to the image, text governs action （脸交给图，文字只管动作）; appearance belongs to references, action/camera/sound to text （外观交给参考图，动作/镜头/声音交给文本）. Feature adjectives fight the photo and text wins fights, producing a redesigned, averaged face. **masonmosen, museaigen T2, realyoking, apimodels series: describe it, verbatim, every time.** Character block specified to colour/style precision and reused character-for-character; rewriting is the #1 face-change trigger. museaigen's lock contains a one-paragraph character description (age, face, brows, eyes, nose, lips, makeup, skin, hair, outfit). aprilwu splits the difference: reference authoritative, text enumerates the lock-list （长相、发型、服装） without describing features.

These are not actually contradictory once you see the input mode each assumes:

- **First frame / strong reference owns the face** (image-to-video from a portrait, omni-reference): follow liangdabiao/dichenxiang. One identity-lock sentence + objective anchors only (parting, real mole position, accessories, neutral lid type for blink physics). Every descriptive adjective is a competing instruction.
- **Text-only generation, or weak reference adherence** (masonmosen's measured surface, where the reference person didn't resemble herself): follow masonmosen/realyoking. The text description *is* the identity; the discipline that matters is verbatim reuse across segments and first-20–30-words pinning.
- **Reference + segments:** hybrid, museaigen T2 style — binding sentence at each segment head + carry-over list; keep any character paragraph identical across segments and treat it as anchors (hair, outfit, makeup, demeanour), trimming feature-morphology adjectives that could fight the reference.
- **Never** copy another person's feature description, coordinates, moles, or pores into your prompt (liangdabiao Mode B excision) — that is the one move every repo agrees is destructive.

### 10.2 Negatives: long lists, positive-first, or none?

Four positions. **masonmosen:** restrictions err on more, not fewer — scar-tissue inventory. **aprilwu:** avoid top-3 in-prompt + 8–12-item negative field on every entry; debugging starts by adding the failure to the negatives. **liangdabiao:** Mode A/B requires a standalone ~50-item list, but dynamically trimmed to the first frame and closed-loop with the body; Mode C writes **no negative section at all** (it gets judged "construction sheet" and stiffens the story). **dichenxiang:** positive-first — describe what should be seen, naming an unwanted object can summon it; few, scoped, failure-linked exclusions only (silence guards, zero-count statements, user prohibitions); never import another film's list. **imaginevid:** positives (Preserve) first, then a short tail of scene-specific negatives, never a generic quality list; add clauses only against visible need. **realyoking:** a compact Avoid slot of negative anchors (unintended change, text, extra characters) plus must-keep positives.

Pick by genre and surface:

- **Single continuous portrait clip (first-frame):** liangdabiao's dynamic list — it is the only one engineered item-by-item against that frame's actual elements.
- **Commercial/talking-head/product:** aprilwu's two-tier form (top-3 in-prompt, full field separate) with entry-specific items; generic category sets are the weak part, so write the product-specific failures yourself.
- **Multi-shot story in one generation:** liangdabiao Mode C / dichenxiang — no standalone list; persistence written positively into the timeline, exclusions scoped and few. A long negative block here actively hurts.
- **Text-only / weak-reference segments:** masonmosen's longer restrictions list earns its place, because text is carrying identity and every past failure is a live risk.
- **Everywhere:** imaginevid's ordering (Preserve before Avoid) and specificity rule (each negative tied to a drift risk of *this* scene) are compatible with all of the above. Generic quality tags ("low quality, blurry, masterpiece") are condemned by liangdabiao, imaginevid, and aprilwu's own weakest block alike. Full merged lists and ready-to-paste blocks: `negative-prompts.md`.

### 10.3 One long generation vs segments vs one-generation-many-shots

**dichenxiang:** ≤12 s single; 13–29 s no-dialogue single, don't hard-split; dialogue 13–30 s single-then-repair; >30 s opening + extensions. **liangdabiao Mode C:** one generation containing multiple shot segments; independent clips have no cross-shot constraint even sharing a reference. **masonmosen/realyoking/museaigen T2/apimodels:** segment at ~10 s (or 8+7 s) and stitch/chain, with declarations, binding sentences, last-frame chaining, screenshot chaining. The disagreement is mostly about surface capability (4–30 s generations vs ~10 s caps), not principle: everyone agrees identity/continuity must be re-anchored at every boundary that exists, and that boundaries you can avoid are boundaries you don't have to repair. Rule: generate as long as your surface reliably holds dialogue and identity; segment only past that point; when you segment, use the strongest join available (native extension > true-last-frame input + seam anchor > last-frame image-to-video > screenshot chaining > snapshot/context), and re-anchor identity at each segment head regardless.

### 10.4 Dialogue written once vs clean-line repetition

**dichenxiang + liangdabiao:** each line exactly once, at the moment of speaking; a second copy may be spoken twice, and dialogue copied into a sound section/table is forbidden. **apimodels boyfriend POV:** repeat the exact line as a clean isolated quote (`干净台词："…"`) after the beat. **realyoking:** exact lines in quotes in the speech line, with pronunciation guides; script table holds lines for approval but the per-clip prompt is the generation text. **museaigen talking-head:** exact lines quoted once with delivery discipline ("do not repeat words, or add extra dialogue"). Default to **once** — two independent repos name double-speaking as the failure, and the repetition trick comes from a series whose lines are single short whispers. If a line keeps garbling, shorten it (aprilwu ≤8 characters), budget its seconds (liangdabiao formula / realyoking 2–3 s), add pronunciation guides, or split the segment — before trying repetition. Related: aprilwu optimises lines for lip-sync (short, clean, claim-shaped); realism-first work wants speech imperfections. Keep the timing engineering, write the words like speech.

### 10.5 Polished commercial realism vs imperfect phone realism

**aprilwu** defaults to centred subject, locked exposure/WB, frontal ring/soft light, shadowless face, slight smoothing, freeze-frame endings. **apimodels/museaigen phone school** defaults to off-centre handheld, auto-exposure drift, focus breathing, compression, named flaws — and itself splits on beauty filter (included-but-bounded platform selfie vs banned raw). **liangdabiao** is neither: portrait-photography sharpness, one derived light source, preserve-don't-invent skin. **realyoking** offers style anchors across the range and says pick one, repeat verbatim. Resolution: decide the capture device and pipeline first (raw front camera / filtered social selfie / tripod talking-head / livestream rig / portrait lens), then take structure from aprilwu, flaw vocabulary from apimodels/museaigen, skin/light physics from liangdabiao, and never mix locks across pipelines (locked WB for product colour truth, yes; locked WB + centred + ring light pasted into a street selfie, no). Freeze-frame endings: keep the one-second reveal hold for product, not for the person.

### 10.6 Timing granularity

**liangdabiao Mode A:** integer-frame time points, irregular blink intervals, lag-chain tenths of seconds. **apimodels/museaigen Tier B–C:** 0.2–0.6 s sub-beats, two-decimal cut points. **aprilwu/realyoking/dichenxiang:** second-level beats tiling the duration; dichenxiang shots ≥3 s, don't fragment. **museaigen talking-head:** timing is a rhythmic reference; speech completeness outranks the grid. **liangdabiao Mode C:** sound/dialogue timing deliberately imprecise except speech-rate budgeting. Rule: granularity follows what must land — cuts on beats and blink/turn physics earn sub-second writing; dialogue earns a seconds budget and freedom inside it; story segments earn one action each and no more. Over-choreographing every second reads staged (realyoking) and, in story mode, construction-sheet stiff (liangdabiao).

### 10.7 Camera movement: every shot moves vs fixed vs handheld operator

**realyoking:** every shot has camera direction, static only by choice. **liangdabiao Mode A:** fixed camera holding first-frame distance/height/perspective for static close-ups; movement per performance need. **aprilwu:** smooth, slow, uniform movement default, handheld rationed to slight shake/breathing, stabilising for the reveal. **museaigen/apimodels:** the operator has a body — wrist drift, lagging recentering, chase lag, motivated drift; gimbal float and perfect stabilisation are failures. These reconcile by format: talking-head/product demo = aprilwu/realyoking (one named movement per beat, push for demo, pull for verdict); portrait-from-still = liangdabiao (fixed unless performance demands); selfie/POV = operator-body handheld with arm logic, never zoom. In all formats: one movement per shot/beat, speed in words, start→end framing named, forbidden movements listed where the model tends to invent them (orbit, push/pull, slow motion, digital zoom).

### 10.8 Where consistency lives: text, reference, first frame, assets, bible

masonmosen: verbatim text (+ weak reference, snapshot). liangdabiao: first frame (Mode A/B) or asset images (Mode C), text prohibitions explicitly distrusted in Mode C. dichenxiang: tagged references with division of labour, re-attached every extension. museaigen: split-role references + per-segment binding + matched framing at the cut. apimodels: composite sheet zones, verbatim cards, screenshot chaining. realyoking: character sheet + continuity bible repeated verbatim + last-frame chaining. aprilwu: reference lock-lists + negation pairs. imaginevid: Preserve clause + count-lock redundancy. The merged position: **layer them in order of strength on your surface** — asset/first-frame/reference binding first, verbatim anchor text second, positive persistence statements third, scoped negatives last — and verify at boundaries with frames, not hope (masonmosen frame checks, dichenxiang seam verification, realyoking end check, apimodels shots-1–2 QA). No repo that measured it claims any single layer guarantees identity; the ones that sound like guarantees are marketing or unmeasured.

---

## 11. Source index

- masonmosen — [github.com/masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) — §2: six-part template, POV/talking-head/multi-segment variants, face-lock incantation, reference-scope line.
- liangdabiao — [github.com/liangdabiao/realistic-portrait-video](https://github.com/liangdabiao/realistic-portrait-video) — §3: 7-part skeleton, identity-lock + preserve sentences, Mode B surgery, Mode C storyboard, dialogue/sound rules.
- dichenxiang — [github.com/dichenxiang/muse-video-prompt](https://github.com/dichenxiang/muse-video-prompt) — §4: Mode A timeline, Mode B slot chain, tag grammar, dialogue/voice/silence guards, edit/extend fragments, seam anchor, constraint architecture.
- realyoking — [github.com/realyoking/Better-Muse-Video-Generate-Skill](https://github.com/realyoking/Better-Muse-Video-Generate-Skill) — §5: per-clip formula, script table, four ready templates, character sheet, continuity bible, voice profile, chaining/loop.
- apimodels — [github.com/apimodels/muse-video-prompts](https://github.com/apimodels/muse-video-prompts) — §6: reference-sheet section order, Format lock/Master/Clip, boyfriend POV, series continuity, tempo lock, phone-flaw stack, beat-grid/transition/shot-state, one-liners.
- museaigen — [github.com/museaigen/awesome-muse-prompts](https://github.com/museaigen/awesome-muse-prompts) — §7: T1 short selfie/POV, T2 two-segment binding, T3 storyboard, T4 sectioned portrait, T5 reconstruction, T6 retro, T7 transition, dance/documentary.
- imaginevid — [github.com/imagineVid/Awesome-muse-video-prompts-and-skills](https://github.com/imagineVid/Awesome-muse-video-prompts-and-skills) — §8: shot template, count-lock, minimal brief, commercial three-shot/text-lock, audio formula.
- aprilwu1988 — [github.com/aprilwu1988/muse-video-prompts-plus](https://github.com/aprilwu1988/muse-video-prompts-plus) — §9: master structure, talking-head sales, live-selling, selfie/POV camera specs, demo/before-after/unboxing/beauty suffix/variant rule, placeholder system.
