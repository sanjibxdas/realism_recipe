# Negative Prompts & Avoid Lists — Merged from Eight Muse Video Repos

Merged negative/avoid material from all eight source extractions, organised by failure type, deduplicated, bilingual where the Chinese term is the functional prompt text. Prose is paraphrased; negative items and functional fragments are quoted. Companion file: `templates.md` for the restriction/avoid slots these lists plug into.

**How to use this file.** §1 gives each repo's philosophy — they genuinely disagree, and picking the wrong philosophy for your genre does damage. §2 is the evidence base (aprilwu frequency data; liangdabiao's full base list and assembly method). §3 is the merged inventory by failure type: identity/face, skin/texture, performance/expression, hair, hands/body/anatomy, wardrobe/props/product, camera/motion, light/exposure, background/extras, text/UI, audio/dialogue, genre guards. §4 ends with ready-to-paste avoid blocks for selfie/talking-head UGC, product UGC, and portrait close-up.

**Three rules that survive every repo:**

1. **Specific beats generic.** Every repo that measured anything condemns generic quality tags ("low quality, blurry") and rewards negatives derived from the failure modes of *this* prompt — toast deforming, glasses flickering, spatula duplicating, apron surviving the transition, tripe vanishing mid-dip. If an item could be pasted into any prompt unchanged, it is probably earning nothing.
2. **Mirror the positives.** Whatever the body locks, the negatives forbid failing; whatever the first frame/reference lacks, the negatives delete in sync. A locked item without its disappearance/deformation negative, and a negative for an item that isn't in the shot, are both wasted or harmful.
3. **Scope every ban.** Whole film vs span vs subject vs region; "absent at opening, allowed later" vs "banned throughout"; "no on-screen text" does not imply "no music". Unscoped bans collide with the positive prompt and with each other.

---

## 1. Philosophies — eight positions, and when each applies

### 1.1 masonmosen — restrictions err on more, not fewer

Source: [masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) (MIT).

The restrictions slot is an accumulated scar-tissue inventory: **限制清单宁多勿少** — err on the side of more, not fewer. Anything that has failed before gets explicitly listed, item by item （穿模 clipping/interpenetration, 入镜 unwanted person entering frame, 磨皮 skin-smoothing). The template's restrictions slot reads: `限制：不要……（逐条列出禁止项：穿模、变形、磨皮、特定内容等）` ("Restrictions: no... (list forbidden items one by one: clipping/interpenetration, deformation, skin-smoothing/beauty filter, specific content, etc.)"). Camera language likewise includes *explicitly forbidden movements* as a named sub-slot. Negative anchoring for identity: `不要面部漂移、不要身体比例变化、不要衣服变形、不要手指畸形` ("no facial drift, no body-proportion change, no clothing deformation, no malformed fingers").

Context matters: this repo generates text-first on a surface with weak face-lock, so text carries identity and every past failure is a live risk; a long list is rational there. It pairs the list with honesty — no prompt technique forces face-lock; consistency is "discipline + probability", and the list raises probability, nothing more. Strong constraints that must hold (e.g. POV person never in frame) are promoted out of the list into their own paragraph, because weak/list-buried constraints get ignored. **Use this philosophy when:** text-only or weak-reference generation, segmented pieces where each segment re-states restrictions, and any format with a known personal failure history to encode.

### 1.2 liangdabiao — closed loop with the body; dynamic assembly; Mode C writes none

Source: [liangdabiao/realistic-portrait-video](https://github.com/liangdabiao/realistic-portrait-video) (MIT).

Mode A/B (one first-frame portrait → one clip) **requires** a standalone negative section; Mode C (multi-shot story) **forbids** one — a separate negative section gets judged "construction sheet" and the result comes out stiff. Same author, opposite rules, genre decides.

Mode A/B method:

- Negatives **name real, specific glitches one by one**; generic `低画质、模糊` ("low quality, blurry") is useless and not written.
- **Closed loop with the body** (pillar 8): whatever the body requires to be locked, the negatives forbid from failing; whatever the first frame doesn't have, the negatives delete in sync.
- **Dynamic trimming per first frame:** start from the anti-collapse base (~50 items, §2.2); no earring in frame → delete "earring disappears/deforms"; hairpin present → add "hairpin disappears/deforms"; no visible mole → delete "mole relocates/disappears", keep "new mole appears".
- The base is a **suggested base to add/remove per first frame and performance need, not mandatory** （建议底座…不是必选）.
- **Zero-invention:** every item written is something really in the photo — no earring in the photo, no earring in prompt or negatives.

**The removed-bans lesson.** Six items were explicitly removed from the base: `张嘴讲话、露齿、撅嘴、口型循环、嘴角抖动、夸张表情` (mouth opening to speak, teeth showing, pouting, lip-sync looping, mouth-corner jitter, exaggerated expression) — because they prohibit dialogue and emotional performance. The historical worked example still contains them; the current rule overrides it. Instead:

- When performance needs dialogue/expression, negatives name **lip-sync glitches**: `口型与台词不同步，嘴型僵硬，牙齿穿出嘴唇，下颌错位` (lip movement out of sync with dialogue; stiff mouth shape; teeth piercing through lips; jaw misalignment) — rather than banning mouth-opening.
- When performance needs restrained expression, write the restraint as **positive description**; don't stuff `夸张表情` (exaggerated expression) into negatives as a blanket ban.

Generalised: a negative that bans the *behaviour you need* in order to prevent its *failure mode* trades a possible glitch for a guaranteed dead performance. Ban the glitch, direct the behaviour. The same logic governs the do-not-write appearance list (face-shape adjectives, feature-morphology words, generic persona words, copied coordinates/flaws, shot-size-changing words): risk warnings, not prohibitions — write them if the user explicitly wants that look.

**Use this philosophy when:** first-frame portrait work (dynamic list), and multi-shot story work (no list; persistence written positively into the timeline; consistency from asset images, not prohibitions — don't write `全程一致 / 禁止换脸 / 禁止越轴`, "consistent throughout / no face-swap / no axis-crossing").

### 1.3 dichenxiang — positive-first, scoped exclusions, silence guards

Source: [dichenxiang/muse-video-prompt](https://github.com/dichenxiang/muse-video-prompt) (no licence stated; paraphrased).

The counter-position to long lists: **describe what should be seen** ("wearing a deep-blue suit"), **not what should not** ("not wearing a white coat") — naming an unwanted object can summon it. Positive observable target first; then **few, scoped, failure-mode-linked exclusions** where genuinely needed. Don't pile up unneeded bans; don't import another film's negative list as a fixed rule; don't copy generic negative-word strings — write short limits for specific risks (e.g. "building silhouette stable, hull does not deform").

Constraint architecture around exclusions: pick 3–5 headline observable constraints, scope each (whole film vs span); per-object/per-stage, unwanted content is listed with scope (whole film / span / subject / region), targeting this film's likely mis-generations, distinguishing "absent at opening, allowed later" from "banned throughout". If something must be zero, say so directly (`画面中无人物`, "no people in frame") instead of silently omitting. Unjudgeable-from-reference ≠ absent/prohibited. Key requirements are restated at opening, relevant beat, and ending — within their true time span, without contradiction or synonym padding.

**Silence guards** are the canonical scoped exclusions: the model may make people speak even with no lines written, and defaults to adding music. No speech wanted → `无对白 / no speech`; no score wanted → `无背景音乐 / no music`. Related guards: each dialogue line written exactly once (a repeat may be spoken twice); no voice-descriptive adjectives stacked on a cloned voice (the model follows adjectives, ignores the reference); edit prompts must not stack "100% keep everything else unchanged" (the model returns the unmodified video); production notes never inside the copyable prompt (the model draws them in or speaks them); in-frame text exact/quoted/pre-printed-and-unchanged, never require-and-forbid the same text/logo. Seam prohibitions are process negatives: no claiming frame-lock without real decoded frames, no fast-changing item written as a fixed value, no "basically consistent" verdicts.

**Use this philosophy when:** multi-shot/story generations, reference-driven work where appearance belongs to images, and as the default *ordering* principle everywhere (positive target first, exclusions after) even when you do use a longer list.

### 1.4 aprilwu1988 — two-tier avoid, negative-first debugging (with its own correction)

Source: [aprilwu1988/muse-video-prompts-plus](https://github.com/aprilwu1988/muse-video-prompts-plus) (MIT).

Every entry carries negatives twice: a short in-prompt 避免 clause (3–5 top failures) and a separate `negative` field (8–12 items, comma-separated Chinese). The README's method — **negative-first debugging**: if something goes wrong, add the failure point to the negative prompt and re-run; claimed faster than rewriting the positive prompt.

The extraction's verdict: that is only half of what the data teaches. Each entry's three `fix` recipes show the fuller method, and most fixes are **not** negative-prompt edits. They fall into five moves:

1. **Reframe to hide the failure** (the dominant move): garbled packaging text → turn the box to its blank side or partial close-up; deformed fingers → palm-up flat hold, fingers together, fingertips out of frame; face distortion → medium/long shot or profile, face close-up under 1–2 s, half-cover face with hair/shadow; label garbling → plain unlabelled bottle, label facing away. Shrink, turn, blur or crop the thing the model cannot do.
2. **Simplify the action:** slow the key action one notch and hold half a second; split a turn into two steps; slow the spin, keep the skirt's outer silhouette; one finger at a time in nail close-ups; half-second pause between routine steps; lines ≤~8 Chinese characters, split short, record/splice in segments.
3. **Lock the variable:** white balance/exposure/colour temperature at a named Kelvin; same lamp positions for before/after; tape marks for arm/product position; outfit description repeated at every shot head; the number as the only number on screen, checked twice; indicator light fixed to one named colour/state.
4. **Make it continuous to prove it:** `一镜到底不剪辑` — one continuous take, no cut (absorption, assembly, suction, tasting). If it looks fake, remove the edit that could hide the trick.
5. **Change the light, not the subject:** steam invisible → backlight side; metal glare → dim top light 30%, add diffusion; yellow skin → fill to 4500K, lower saturation; red blow-out → dim red light 20%.

Caveats: many fixes are real-world shooting advice pasted into a generation library (useful shot-design thinking, not executable prompt text); final-block fixes are identical per category. Debugging order that respects both claims: add the failure to negatives and re-run first (cheap), then fix by reframing, simplifying, locking, proving continuity, or relighting (structural). **Use this philosophy when:** commercial/talking-head/product work, where the two-tier form and category signatures (§2.1) map directly onto formats.

### 1.5 imaginevid — Preserve first, short scene-specific Avoid tail, add only against visible need

Source: [imagineVid/Awesome-muse-video-prompts-and-skills](https://github.com/imagineVid/Awesome-muse-video-prompts-and-skills) (editorial CC BY 4.0; case prompts their creators').

Pattern: positives (Preserve/Keep) first, then a compact negative tail naming the expected failure modes *for that shot* — never a generic quality incantation. Each negative tied to a specific drift risk of the scene. Doctrine: "Begin with one action and one camera idea. Add timing, audio, and preservation constraints only when they solve a visible production need; then change one variable at a time between generations." The maximal case prompts are post-hoc constraint inventories — checklists of everything that had to stay true — which is how they are useful as templates. The minimal pole (an 11-word panda one-liner with no negatives at all) is framed as a study in how little direction a strong single action needs. Count-locking is the positive counterpart: state count → sameness → forbid add/remove/duplicate → continuous visibility (see `templates.md` §8.2). Editorial negatives (what not to publish/claim) are listed in §3.12. **Use this philosophy when:** drafting new shots, iterating (one variable per generation so cause/effect stays attributable), and as a sanity check on list length.

### 1.6 realyoking — negative anchors + process nevers

Source: [realyoking/Better-Muse-Video-Generate-Skill](https://github.com/realyoking/Better-Muse-Video-Generate-Skill).

Prompt-level: a compact Avoid slot of **negative anchors** — state what must not change, not only what should happen. Formula examples: `Avoid: [no extra characters entering, no text overlays, no UNINTENDED outfit/face/location change]`; base template `[unintended changes, text, extra characters]`; product template `no text, no hands unless scripted`. The capitalised UNINTENDED is load-bearing: user-requested changes go on an intentional-changes list, prompted explicitly, so the avoid slot never fights the brief. Natural-look avoid list, quoted: "Plastic skin, beauty-filter faces, floating hair, morphing hands, extra fingers, background text gibberish in focus, outfit drift." Implied negatives: plastic-smooth skin and perfect hair; perfectly still + perfectly smooth; silence or music-only audio; vague "cinematic" lighting/style; too many/fast actions; impossible simultaneous actions; over-choreographed every-second direction. Continuity drift items to anchor against: glasses/hats/ties dropped, hairstyle change, outfit/colour drift, face morphing/similar-stranger/ageing, duplicate protagonist, extra limbs/fingers, protagonist pushed out of frame, background swapping/vanishing, day→night lighting jumps, garbled/wrong-language signage, voice drift when profile wording changes, two characters sharing one voice.

**Process nevers** (the repo's other negative list — workflow, not prompt text): never generate on a guess when something result-changing is unclear; never generate part 1 while part 2 is undecided; never cram a line into too short a beat; never NPC talk / filler narration / explaining the scene aloud; never leave accent unspecified; never switch language mid-video unless scripted; never force a default language; never add captions unasked; never trust the generator to render text; never continue a video with pure text-to-video; never cut a part mid-line or mid-action; never extract the chaining frame after captions are burned; never build part 3 on a broken part 2; never merge a failed part hoping nobody notices; never tell the user "max 10 seconds" and stop; never silently always/never loop; never deliver a failed part with only an apology; never claim pronunciation/voice consistency unverified; never present generated video as real footage; never defend a version the user has judged; never mock a real-person protagonist; never argue "the skill says keep it the same" against a user request; never change more than one variable per fix retry; don't bake character-sheet info text into the image; don't ask for a character sheet when an image was provided (unless angles demand it).

**Use this philosophy when:** multi-part directed generation, and as the workflow guardrails around any template.

### 1.7 apimodels + museaigen — failure-derived lists, mirrored and grouped

Sources: [apimodels/muse-video-prompts](https://github.com/apimodels/muse-video-prompts) (curation CC BY 4.0) and [museaigen/awesome-muse-prompts](https://github.com/museaigen/awesome-muse-prompts) (MIT).

Both are corpora, so their philosophy is emergent. apimodels: negatives almost always a final comma list （负面提示词 / 限制 / 禁止 / Avoid / NEGATIVE CONSTRAINTS), ordered roughly identity → anatomy → motion → image quality → text/branding → genre violations. Two structural observations: the best lists are **derived from the specific failure modes of that prompt** (toast deforming, glasses flickering, spatula duplicating, apron surviving the transition) rather than generic quality words; and key negatives are **repeated in-line at the relevant beat** (per-shot Avoid) as well as in the final list — belt and braces at the point of risk. Restraint clauses are a distinct device alongside negatives: "intimate but not exaggerated", "spontaneous, not exaggerated", "refined but not perfect", "no pose holds", "never like a model performing for a commercial" — define the performance ceiling as carefully as the floor.

museaigen: negatives never generic "bad quality", written per-prompt against the failures that prompt invites, in three forms — inline "Avoid:" list **mirroring the positive spec item by item** (every locked item gets its disappearance/deformation negative: earmuffs → "disappearing earmuffs, deformed scarf"; latte → "cup deformation, straw disappearing, ice disappearing, fingers merging into cup"); headed negative block explicitly marked separable for models with a negative field (`[Negative Prompt | Can be placed in a separate negative field]`); **grouped negatives** by system (hair group, outfit group, hands group, background/geometry group, skin group, text/UI group), each group banning the specific wrong alternatives the model might substitute ("Avoid short hair, chin-length ends, hard wig edges, highlights, ponytail, twin braids, thick blunt bangs, hair completely covering both eyes, sudden doubling of hair volume, hair ends growing into the arm. Avoid black top, printed dress, silver chest ornament, text on clothes, differently colored shoulder straps, long sleeves…"). Plus **positive-spec-as-negative**: desired imperfections protected by banning their removal ("no smoothing", "freckles disappearing or jumping", "constant sharp focus", "auto-leveling the horizon", "auto-centering"), and behaviour negatives ("continuously staring at the camera", "passersby looking at the camera", "posing for the lens", "exaggerated hip-swaying runway poses", "waving, speaking, repetitive head turning, looping motion" where those contradict the lock).

**Use this philosophy when:** writing the actual items — mirror, group, derive from the shot, repeat at the point of risk, protect imperfections explicitly.

---

## 2. Evidence base

### 2.1 aprilwu frequency data (366 entries)

Source: [aprilwu1988/muse-video-prompts-plus](https://github.com/aprilwu1988/muse-video-prompts-plus). Exact counts of negative items across all 366 entries' `negative` fields. **Read with suspicion:** counts are inflated by category-level copy-paste (entire categories share one identical set, so a count often means "in a template pasted 8–12 times", not "observed 12 times"), and synonyms split counts. 856 distinct items total; **622 appear exactly once** — the tail is where the entry-specific intelligence lives （耳机左右颠倒 left/right earbuds swapped; 吸水效果造假 fake-looking absorption; 左右肤色断层 left/right skin-tone banding; 毛肚消失 the tripe disappearing mid-dip; 妆效假面感 mask-like makeup finish).

Top items (count out of 366):

| # | Item | Count | English |
|---|---|---:|---|
| 1 | 水印 | 278 | watermark |
| 2 | 画面闪烁 | 221 | frame flicker |
| 3 | 字幕 | 220 | subtitles |
| 4 | 换脸 | 113 | face change / identity swap |
| 5 | 光影跳变 | 108 | light-and-shadow jumping |
| 6 | 肢体畸形 | 103 | deformed limbs |
| 7 | 低清 | 88 | low resolution / low clarity |
| 8 | 噪点过多 | 85 | excessive noise/grain |
| 9 | 表情僵硬 | 84 | stiff/frozen expression |
| 10 | 画面抖动 | 83 | camera shake |
| 11 | 模糊 | 76 | blur |
| 12 | 手部畸形 | 71 | deformed hands |
| 13 | 背景杂乱 | 70 | cluttered background |
| 14 | 服装变化 | 52 | outfit change |
| 15 | 人物重影 | 52 | person ghosting/double image |
| 16 | 人物换脸 | 52 | person face-swap (synonym of #4) |
| 17 | 手指异常 | 44 | abnormal fingers |
| 18 | 背景跳变 | 44 | background jumping |
| 19 | 音画不同步 | 40 | audio–video out of sync |
| 20 | 过度曝光 | 40 | overexposure |
| 21 | 背景穿帮 | 38 | background continuity break |
| 22 | 色彩失真 | 37 | colour distortion |
| 23 | 面部变形 | 37 | face deformation |
| 24 | 多余肢体 | 35 | extra limbs |
| 25 | 字幕水印 | 32 | subtitles-and-watermark (combined) |
| 26 | 色彩过艳 | 32 | over-vivid colour |
| 27 | 动作卡顿 | 32 | stuttering/choppy motion |
| 28 | 变形 | 32 | deformation (generic) |
| 29 | logo | 32 | logo (bare) |
| 30 | 色彩断层 | 28 | colour banding/posterisation |
| 31 | 多余手指 | 26 | extra fingers |
| 32 | 服装变色 | 26 | outfit colour change |
| 33 | 节奏拖沓 | 24 | dragging pace |
| 34 | 口型不同步 | 24 | lip-sync mismatch |
| 35 | 低质量 | 24 | low quality (generic) |
| 36 | 手指畸形 | 23 | deformed fingers |
| 37 | 产品变形 | 22 | product deformation |
| 38 | 面部扭曲 | 21 | face distortion/twisting |
| 39 | 色彩过曝 | 21 | colour blow-out |
| 40 | logo错误 | 20 | wrong logo |
| 41 | 人物面部扭曲 | 17 | person face distortion |
| 42 | 字幕错误 | 17 | subtitle errors |
| 43 | 透视错误 | 16 | perspective errors |
| 44 | 字幕错别字 | 16 | subtitle typos |
| 45 | 光线昏暗 | 16 | dim lighting |
| 46 | 比例失调 | 16 | proportions out of balance |
| 47 | 文字错误 | 16 | text errors |
| 48 | 镜头穿帮 | 13 | camera/rig visible |
| 49 | 男友入镜 | 12 | boyfriend entering frame (POV) |
| 50 | 视角混乱 | 12 | confused viewpoint |
| 51 | 手机穿帮 | 12 | phone visible (selfie) |

Below that: 镜头硬切 hard cuts 11, 动作僵硬 stiff movement 11, then the long tail. Merged-synonym ranking: text/watermark artefacts ≫ flicker/light-jumps > identity/face failure ≈ hand/limb failure > blur/noise/low-res > shake/stutter > background/continuity > colour/exposure > stiffness > audio sync. (Face-swap = 换脸 113 + 人物换脸 52; hand failure = 手部畸形 71 + 手指异常 44 + 手指畸形 23 + 多余手指 26 + 手部多指； subtitles/watermark = 字幕 220 + 水印 278 + 字幕水印 32 + 字幕错误/错别字/错字.)

**Cluster counts** (entries whose negative field contains at least one item from the cluster; clusters overlap):

- **Text, watermark, logo, numbers — 355/366.** Watermark, subtitles, garbled packaging text, wrong logo, wrong price/countdown/temperature/benchmark numbers, subtitle typos, text covering the face. The library's #1 enemy is rendered text; countermeasures are mostly avoidance (blank side of box, one number, plain system font, check twice).
- **Deformation/warping — 321.** Generic 变形， product/face/limb/hand/finger deformation, extra limbs/fingers, ghosting, clipping-through （穿模： skirt, hoodie, gown, furniture, candles).
- **Flicker/light-jump — 238; background/continuity — 237; hands/limbs — 235; face/identity — 234.**
- **Exposure/colour — 205; blur/low-res/noise — 191; shake/stutter — 132; stiffness — 103; audio — 92; pacing — 47.**
- **Compliance/content — 16 + horror 16.** Health: 误导性断言 misleading claims, 夸大疗效 exaggerated efficacy, 诊疗承诺 treatment promises, 隐私泄露 privacy leaks, 血腥画面 gore. Finance: 具体个股推荐 specific stock tips, 收益承诺 return promises, 误导性收益数字 misleading return figures, 诱导投资 inducing investment. Horror: 血腥/虐杀 gore/slaughter, 过度惊吓 excessive scares, 廉价恐怖 cheap horror, 跳脸突兀 abrupt jump-scares. The only negatives aimed at what the video *says* rather than how it *looks*.

**Category negative signatures:**

- **E-commerce (24):** most entry-specific set — 105 distinct items. Core: 画面抖动 shake ×22, 背景杂乱 clutter ×20, 手部畸形 hand deformity ×20, 字幕水印 ×16, 产品变形 product deformation ×13, logo错误 wrong logo ×12, 节奏拖沓 dragging pace ×11; then product-specific failures (shade distortion, left/right swap, fake absorption, egg sticking to pan, melted chocolate). Talking entries swap in 口型不同步 lip-sync, 收音浑浊 muffled audio, 表情僵硬 stiff expression, 字幕错字 subtitle typos.
- **Live-commerce (8):** one identical 10-item set — shake, overexposure, cluttered background, lip-sync mismatch, text covering face, oversaturation, product glare, noise interference, continuity-break props, subtitle typos. Serviceable but generic; nothing about hands, face identity, or product deformation.
- **Selfie/vlog, boyfriend-POV, multi-shot, transitions:** one identical 12-item identity/continuity set each, differing only in the category item （手机穿帮 phone visible / 男友入镜 boyfriend in frame / 色彩过曝+噪点 / 转场穿帮+服装残影 transition break + outfit ghosting). No audio, pacing, or skin items.
- **Fashion (10):** face swap, face deformation, limb deformity, flicker, watermark, subtitles, blur in all 10; noise ×7, colour banding and outfit colour change ×5, extra fingers ×4.
- **Beauty (10):** best negative design after e-commerce — stability core plus per-look failures. Flicker, light jumps, low clarity, watermark, subtitles in all 10; face swap ×9, finger deformity ×8, 妆容变化 makeup change ×7, extra limbs ×5, 肤色跳变 skin-tone jumping ×4; then lip-shape deformation, brow disorder, shade jumping, teeth discolouration, eyeshadow block-jumping, lash clumping, patchy base, sponge deformation.
- **Outfit (8):** stability core; outfit change ×5, 发丝穿帮 hair break ×4, skirt/hem clipping and hairstyle jumping ×3, stiff gait ×2, shoe jumping ×2.
- **Tech review (8):** logo错误， 背景杂乱， 字幕水印 in all 8; hand deformity and shake ×7; screen-content garbling, spec-caption errors, dial-number garbling, wearing continuity, typing misalignment.
- **Drama/comedy/gaming/music:** lip-sync and audio-sync move to the core （台词口型错位 in all 6 comedy; 音画不同步 in all 8 gaming), plus stiff expression.
- **Anime/brand/horror/wuxia:** generic quality sets （低质量， 模糊， 变形， 比例失调， 水印， logo, 过度曝光） — least useful, closer to image-model quality tags than video failure modes.

### 2.2 liangdabiao base list in full + dynamic assembly

Source: [liangdabiao/realistic-portrait-video](https://github.com/liangdabiao/realistic-portrait-video). The anti-collapse base for Mode A/B, quoted in full (Chinese, with English gloss). Roughly ~50 items after trimming:

```text
换脸，脸部重绘，五官漂移，脸型变宽变圆，下颌变方，鼻子变大，鼻梁变塌，眼睛变小，眼型改变，眉毛变粗，痣换位，痣消失，新增痣，发型改变，发际线漂移，耳环消失，耳环变形，衣服颜色改变，异色瞳，虹膜贴图跳动，斗鸡眼，双眼朝向分离，眼睑闭合时虹膜浮在表面，瞬间开闭眼，频繁机械眨眼，脖子拉长，肩膀错位，蜡像皮肤，重度美颜磨皮，浮动毛孔，新增粗毛孔，肤色闪烁，发丝穿过皮肤或眼睛，整片头发随风甩动，光斑跟着人移动，光源换边，曝光跳动，强光斑，硬阴影，暖橙滤镜，背景平移，背景出现物件，虚化跳变，焦点抽动，突然推拉，手持晃动，转场，慢动作，叠影，边框，水印，字幕，贴纸，新人物，新道具
```

Gloss in order: face-swap; face redrawn; feature drift; face shape widening/rounding; jaw squaring; nose enlarging; nose bridge collapsing; eyes shrinking; eye shape changing; brows thickening; mole relocating; mole disappearing; new mole appearing; hairstyle changing; hairline drift; earring disappearing; earring deforming; clothing colour changing; heterochromia (mismatched iris colours); iris texture/sticker jumping; cross-eyes; the two eyes' directions separating; **iris floating on the surface when lids close**; instantaneous eye open/close; frequent mechanical blinking; neck lengthening; shoulders misaligning; wax-figure skin; heavy beauty-filter smoothing; floating pores; new coarse pores appearing; skin-tone flicker; hair strands passing through skin or eyes; whole head of hair swinging in wind; **light patch moving with the person**; light source switching sides; exposure jumping; harsh light patch; hard shadows; warm-orange filter; background panning/translating; objects appearing in background; bokeh jumping; focus pumping （焦点抽动）; sudden push/pull zoom; handheld shake; transition; slow motion; ghosting/double image; border/frame; watermark; subtitles; stickers; new person; new prop.

Note what this list is: directional drift items (face *widening/rounding*, jaw *squaring*, nose *enlarging*, bridge *collapsing*, eyes *shrinking*, brows *thickening*) rather than generic "deformation" — it encodes the model's known averaging direction. Several items only make sense paired with the body's positive physics (iris floating on closed lids ↔ anatomical blink paragraph; light patch moving with the person ↔ space-fixed light patch; floating pores ↔ preserve-don't-invent skin).

**Dynamic add/remove table** (per real first-frame elements):

- No visible mole → delete `痣换位，痣消失` (mole relocates, mole disappears); keep only `新增痣` (new mole)
- Bangs/fringe or clear parting → add `刘海换边` (bangs switch sides)
- Earrings present → base already contains `耳环消失，耳环变形`; keep. No earrings → delete both
- Hairpin / buyao （步摇 dangling ornament) / hair clip → add `发簪消失，发簪变形` or `发夹消失，发夹变形`
- Glasses → add `眼镜变形，镜片反光乱跳` (glasses deform; lens reflections jumping randomly)
- Necklace → `项链消失`; camisole/thin strap → `吊带滑落，吊带位置改变` (strap slips, strap position changes); scarf → `围巾变形`
- Satin/silk → add `缎面变成哑光` (satin turns matte)
- Huadian （花钿 forehead ornament) / face paint → add `花钿消失，花钿变形`
- Space-fixed light patch → no extra item; base already contains `光斑跟着人移动` and `强光斑`
- Dialogue/expression performance → add glitch items `口型与台词不同步，嘴型僵硬，牙齿穿出嘴唇，下颌错位`; never re-add the removed mouth/expression bans (§1.2)

Mode C writes **no negative section at all**.

---

## 3. Merged inventory by failure type

Deduplicated across all eight repos. Chinese given where it is the functional prompt text; English gloss follows. Frequency counts are aprilwu's (out of 366, §2.1) and are marked as such — they measure template prevalence, not failure probability. Items marked **[scoped]** must be tied to a span/subject/genre or they will fight the positive prompt; items marked **[protect]** ban the *removal* of a desired imperfection.

### 3.1 Identity / face

Sources: liangdabiao base list; aprilwu (face cluster 234/366); apimodels identity/continuity; museaigen identity/face; masonmosen negative anchoring; realyoking drift anchors; imaginevid identity locks (positive form).

```text
换脸 / 人物换脸 (113+52) face-swap / identity swap
脸部重绘 face redrawn
五官漂移 feature drift · 五官变形/五官变化 (面部变形 37) features deform/change
脸型变宽变圆 face shape widening/rounding · 脸型改变 face-shape change
下颌变方 jaw squaring · jaw elongating · chin distortion/sharpening
鼻子变大 nose enlarging · 鼻梁变塌 nose bridge collapsing · nose-tip stretching
眼睛变小 eyes shrinking · 眼型改变 eye shape changing · 眼睛突然放大 eyes suddenly enlarging
眉毛变粗 brows thickening · eyebrow morphing · misaligned brows and eyes
面部扭曲 / 人物面部扭曲 (21+17) face distortion/twisting
面部漂移 face drift · 身份混淆 identity confusion
痣换位 mole relocating · 痣消失 mole disappearing · 新增痣 new mole appearing
freckles disappearing or jumping [protect]
异色瞳 heterochromia · 虹膜贴图跳动 iris texture/sticker jumping · 虹膜变形 iris deformation
斗鸡眼 cross-eyes · 双眼朝向分离 eyes' directions separating / diverging eyes
眼睑闭合时虹膜浮在表面 iris floating on the surface when lids close
pupil-size jumps · dilating or shrinking pupils · broken sclera edges
网红脸 influencer face · influencer-surgery face · exaggerated cosmetic-surgery features
原视频人物的脸或身份 source video person's face/identity [scoped: person-swap prompts]
人物突然消失 person suddenly disappears · 人物重影 (52) person ghosting/double image
重复人物 duplicated person / duplicate protagonist
ageing up or down · similar-stranger face
肤色闪烁 skin-tone flicker · 肤色跳变 skin-tone jumping
左右肤色断层 left/right skin-tone banding [scoped: split-face comparison]
妆容变化 (beauty ×7) makeup change · 妆效假面感 mask-like makeup finish
唇形变形 lip-shape deformation · brow disorder · eyeshadow block-jumping
teeth discolouration · lash clumping · patchy base
```

Notes: prefer directional items （变宽变圆/变方/变大/变塌/变小/变粗） over generic 面部变形 where you know the drift direction — liangdabiao's list encodes the averaging direction, apimodels adds face-must-not-become-longer-or-narrower （脸不得变长变窄） for dance motion, where drift runs the other way. Mole/freckle items only when the mark exists (relocate/disappear) plus always new-mark-appearing. Influencer-face items pair with the positive identity lock, not with beauty adjectives.

### 3.2 Skin / texture

Sources: liangdabiao skin pillar + base; apimodels skin/grade; museaigen skin/beauty pipeline; aprilwu beauty block; realyoking natural-look avoid; imaginevid register drift.

```text
蜡像皮肤 / 蜡像质感 wax-figure skin/texture · waxy skin
重度美颜磨皮 heavy beauty-filter smoothing · 过度磨皮 over-smoothing
过度美颜 excess beauty filter · beauty-filter faces [scoped: raw pipeline only]
塑料皮肤/塑料皮 plastic skin · plastic-smooth skin
瓷白磨皮 porcelain-white smoothing · 假白 fake whiteness · over-whitening
玻璃肌/油腻水光肌 glass skin / oily dewy skin · oily shiny skin · glossy skin
浮动毛孔 floating pores · 新增粗毛孔 new coarse pores appearing
painterly smearing · separate facial fill light / face independently lit
假睫毛过重 heavy false lashes · 浓妆 heavy makeup [scoped]
glossy glass lips · oversaturated lipstick · lipstick bleeding
色号跳变 shade jumping [scoped: beauty/product colour truth]
constant sharp focus [protect, phone tier] · 全程锐利 sharp throughout
过度锐化 over-sharpening · 影棚精修 studio retouching
低清 (88) low clarity · 模糊 (76) blur · 噪点过多 (85) excessive noise
低质量 (24) low quality [generic — avoid; name the actual failure instead]
马赛克 mosaic · 卡通质感/CG渲染 cartoon/CG render · 二次元感 anime feel [scoped]
色彩断层 (28) colour banding · 色彩失真 (37) colour distortion · 色彩过艳 (32) over-vivid colour
暖橙滤镜 warm-orange filter [scoped: when grade is locked neutral/cool]
```

Notes: the beauty-filter items flip sign by pipeline — apimodels/museaigen both contain prompts *demanding* bounded beauty-filter smoothing as platform realism. Decide raw vs filtered first, then ban the other pipeline's artifacts; never ban smoothing and demand it in the same prompt. Pore items are preserve-don't-invent: ban floating/new coarse pores, protect existing texture (`保留首帧的皮肤质感和细小肌理，不额外添加首帧没有的粗毛孔、斑点或痣`). Aprilwu's default "slight smoothing, not excessive" （轻微磨皮不过度） is the opposite pole from imperfection-first realism — borrow its structure, not its skin.

### 3.3 Performance / expression

Sources: liangdabiao removed-bans lesson + blink physics; aprilwu stiffness cluster (103/366); museaigen eyes/expression/performance; apimodels motion/performance; realyoking micro-life; dichenxiang positive-first restraint.

```text
瞬间开闭眼 instantaneous eye open/close · instant blink snapping
频繁机械眨眼 frequent mechanical blinking · mechanical blinking
premature eye closure · iris bulging on closure · clipping eyelashes
wide-eyed staring · continuously staring at camera [scoped]
表情僵硬 (84) stiff/frozen expression · 表情假面 mask-like expression
动作僵硬 (11) stiff movement · stiff gait · 僵硬摆拍 stiff posing · 走秀感 runway feel
stiff smiling · creepy smile · maintaining the same smile continuously
夸张表情/夸张表演 exaggerated expression/performance [scoped — see warning]
wide laughing [scoped] · exaggerated brow furrowing [scoped]
mouth-corner twitching/jittering · 嘴角抖动 [scoped — removed-ban, see warning]
looping lip motion / 口型循环 [scoped — removed-ban]
open-mouth speaking · showing teeth · pouting [scoped: silent prompts only — removed-bans]
tearing up [scoped: when not scripted]
head turns too large / sharp head turns [scoped] · 快速转头甩头 fast head turn/hair whip [scoped]
side profile [scoped: frontal locked] · looking down [scoped: gaze locked]
repetitive head turning · looping motion · 动作抽搐 twitching
passersby looking at camera · posing for the lens [extras]
演示造假 fake-looking demo · 吸水效果造假 fake-looking absorption [product proof]
节奏拖沓 (24) dragging pace · rushed pace
```

**Warning — the removed bans.** `张嘴讲话、露齿、撅嘴、口型循环、嘴角抖动、夸张表情` were removed from liangdabiao's base because they prohibit dialogue and emotional performance. They remain valid *only* inside genuinely silent/restrained prompts (museaigen silent tier uses exactly "mouth closed throughout", "no open-mouth speaking, showing teeth, pouting, looping lip motion, jittering mouth corners"). In speaking prompts, replace them with glitch items (§3.11) and write restraint positively. Restraint clauses from apimodels do the ceiling work without bans: "intimate but not exaggerated", "spontaneous, not exaggerated", "refined but not perfect", "never like a model performing for a commercial", "no pose holds". Aprilwu drama direction likewise: eyes lead, line only at the emotional peak, crying/laughing restrained.

### 3.4 Hair

Sources: liangdabiao base + dynamic table; museaigen hair group; apimodels continuity/motion; aprilwu outfit/beauty signatures.

```text
发型改变 hairstyle change · 发型服装变化 hairstyle/outfit change
发际线漂移 hairline drift · 刘海换边 bangs switch sides [scoped: fringe/parting present]
hair length change · spontaneously growing hair
发丝穿过皮肤或眼睛 hair strands passing through skin or eyes
hair clipping through face/skin/eyes · strands through eyeballs or props
broken strands · hair as flat line art
整片头发随风甩动 whole head of hair swinging in wind · whole hair whipping
hair multiplying · hair volume suddenly doubling
wig hard edge / hard wig edges
头发闪烁 hair flicker · 发丝穿帮 hair break (outfit ×4)
wrong alternatives per prompt [scoped, grouped]: short hair, chin-length ends,
  highlights, ponytail, twin braids, thick blunt bangs, hair covering both eyes,
  hair ends growing into the arm — only those contradicting the lock
floating hair [realyoking]
```

Notes: hair negatives mirror the positive hair physics (roots follow head, tips lag half a beat, inertia after stopping, kink where strand touches skin, flyaways drifting extremely lightly). Whole-head wind swing is banned precisely because secondary motion is rationed to 2–4 really-existing elements. Grouped wrong-alternative bans (museaigen Tier C) work when the lock is specific; importing another prompt's group wholesale bans hair you may actually want.

### 3.5 Hands / body / anatomy

Sources: aprilwu hands/limbs cluster (235/366); apimodels anatomy/hands; museaigen hands/limbs/body; liangdabiao base; masonmosen anchoring; realyoking avoid; imaginevid duplication.

```text
手部畸形 (71) deformed hands · 手指畸形 (23) deformed fingers · 手指异常 (44) abnormal fingers
多余手指 (26) extra fingers · wrong finger count (incl. V字手势手指数量错误 V-sign count)
duplicated fingertips · fingers merging into face, cup, hair, fabric · fingers glued to fabric
多余肢体 (35) extra limbs · 多余手臂 extra arms · extra hands · stray hands at frame edge
changing arm count · duplicated limbs
肢体畸形 (103) deformed limbs · 肢体扭曲 twisted limbs · 关节扭曲 twisted joints
膝盖反折 knees bending backwards · wrist bending backward / broken wrist
腿部比例异常 abnormal leg proportions · 比例失调 (16) proportions out of balance
身体比例变化/失调 body proportion change/imbalance · misaligned shoulders · 肩膀错位 shoulders misaligning
脖子拉长 neck lengthening · 脚部畸形 malformed feet · floating feet · floating limbs
手部遮脸 hand covering face [scoped] · fingers covering the key step [crafts/demo]
morphing hands · limb clipping
protruding belly / pregnancy / bulging abdomen [scoped: waist-orbit/fashion locks]
stiff walking
```

Notes: hand failure is the second-largest merged cluster in aprilwu (71+44+23+26+…) and the fix repertoire is mostly reframing, not more negatives: palm-up flat hold, fingers together, fingertips out of frame, one finger at a time in nail close-ups, shorten complex hand close-ups rather than keep flawed takes (apimodels MV167), one action + one camera move per shot because multi-action blurs and hands deform first. V-sign and other counted gestures need the count-lock treatment.

### 3.6 Wardrobe / props / product

Sources: aprilwu e-commerce/beauty/tech signatures; apimodels scene/props; museaigen wardrobe/props/continuity; liangdabiao dynamic table; realyoking drift anchors; imaginevid layout/geometry.

```text
服装变化 (52) outfit change · 服装变色 (26) outfit colour change
服装颜色或款式变化 outfit colour/style change · outfit drift
衣服变形 clothing deformation · 衣服颜色改变 clothing colour changing
眼镜忽有忽无 glasses appearing/disappearing · 眼镜变形 glasses deform · 镜片反光乱跳 lens reflections jumping
耳环消失 earring disappearing · 耳环变形 earring deforming
发簪消失/变形 hairpin disappears/deforms · 发夹消失/变形 clip disappears/deforms
项链消失 necklace disappears · missing badge, necklace, earrings
吊带滑落 strap slips · 吊带位置改变 strap position changes · straps/neckline instability
围巾变形 scarf deforms · deformed ring, gown, scarf, cup, book
缎面变成哑光 satin turns matte · fabric turning into shiny leather · transparent fabric
skirt clipping / 裙摆穿模 hem clipping · smeared sequins · colour bleed onto skin/cloth
鞋子变形/不一致 shoes deforming/inconsistent · shoe jumping · 丝袜颜色变化 stocking colour change
disappearing earmuffs, sunglasses, seatbelt, straw, ice, belt, waistband [mirror your locks]
产品变形 (22) product deformation · 道具变形 prop deformation (e.g. 吐司变形 toast deforming,
  爱心形状消失 heart shape disappearing)
duplicated props (duplicated spatula) · residual props after transition (residual apron)
floating objects/jewellery · wardrobe malfunction
cup deformation · straw disappearing · ice disappearing [mirror]
sponge deformation · earbuds left/right swapped （耳机左右颠倒）
glasses/hats/ties dropped [name accessories explicitly]
no changing table layout · geometry drift · without breaking walls or furniture
without changing the bottle or garnish count · no duplicate fruit
```

Notes: this section is where mirroring pays most — every locked prop/accessory/garment gets disappearance + deformation + colour-change items, and transition prompts add residual/duplicated items for scene-1 props. Product colour/shade truth pairs with locked white balance/Kelvin positives. Aprilwu e-commerce core (shake/clutter/hands/product-deformation/logo/dragging-pace) plus one product-specific failure per prompt is the working pattern; live-commerce's generic set omits hands/identity/product deformation and should be repaired from here.

### 3.7 Camera / motion

Sources: aprilwu temporal cluster (flicker/light-jump 238, shake/stutter 132); apimodels motion/camera; museaigen camera/optics/motion; liangdabiao base; imaginevid cuts/continuity; masonmosen forbidden movements.

```text
画面闪烁 (221) frame flicker · 光影跳变 (108) light-and-shadow jumping
画面抖动 (83) camera shake [scoped: excess shake; slight handheld is a positive elsewhere]
动作卡顿 (32) stuttering/choppy motion · frame drops · ghosting · 叠影 double image
动作跳变 action jumps · 镜头突变 sudden camera change · 镜头硬切 (11) hard cuts [scoped]
转场 transition [scoped: one-take] · No cuts [one-take protection]
瞬移 teleporting · 物体穿模 objects clipping through each other / 穿模 clipping-interpenetration
升格慢放 / 慢动作 slow motion [scoped] · speed ramps [scoped]
稳定器感 gimbal feel / gimbal floating feel · perfectly stabilised movement [phone tier]
环绕 orbit shots [scoped] · whip pans [scoped: unless the whip is the transition]
突然推拉 sudden push/pull zoom · digital zoom · digital push-pull · zoom in-out [scoped]
third-person view [scoped: selfie prompts] · 视角混乱 (12) confused viewpoint
auto-centering [protect] · auto-levelling horizon [protect] · black corners from rotation
letterboxing · split screen · freeze-frame ending [scoped]
焦点抽动 focus pumping · focus hunting · bokeh popping · 虚化跳变 bokeh jumping
手持晃动 handheld shake [scoped: fixed-camera portrait] · violent/heavy shake
optical-flow interpolation · smooth high frame rate [scoped: step-printed look]
perspective errors 透视错误 (16) · tilted composition/horizon
```

Notes: shake/flicker items flip sign by format — aprilwu bans shake in 83 entries while selfie/POV formats *require* slight handheld shake and apimodels bans gimbal feel and sharpness-throughout. Always scope: ban *excessive* shake （画面抖动过度） or *stabilised* movement, whichever contradicts your capture device, never both. Flicker/light-jump is the largest temporal cluster; its positive counterpart is locked exposure/WB or shared subject-environment exposure, depending on pipeline. Per-shot Avoid repetition (apimodels) places motion bans at the beat where the risk is.

### 3.8 Light / exposure

Sources: liangdabiao light pillar + base; aprilwu exposure/colour cluster (205/366); museaigen light events; apimodels phone flaws; realyoking lighting vocabulary (positive form).

```text
光源换边 light source switching sides
光斑跟着人移动 light patch moving with the person [space-fixed patch]
强光斑 harsh light patch · harsh light spots · 硬阴影 hard shadows [scoped]
曝光跳动 exposure jumping · exposure flicker · light flicker
过度曝光 (40) overexposure · 色彩过曝 (21) colour blow-out
overexposure blowing skin detail · face blown out by flash
光线昏暗 (16) dim lighting [scoped] · 曝光白平衡泵动 exposure/WB pumping [protect in phone tier]
separate facial fill light [see §3.2] · illogical flash strobing 闪光灯频闪不合理
continuous strobing [flash prompts: 2–3 brief pulses only]
day→night lighting jumps · background exposure jump across transition
product glare [live/product] · oversaturation · 色彩过艳 over-vivid colour
```

Notes: light negatives close the loop with the one-source derivation: source switching sides, patch travelling with the person, catchlight behaviour, and exposure stability are one system. Brief overexposure and exposure settling after a too-close approach are *protected* realism events in museaigen/apimodels phone tier — ban blow-out of skin detail, not every bright frame. Dark-scene work: the model auto-adds fill; lock via reference keyframe rather than stacking darkness negatives (dichenxiang).

### 3.9 Background / extras

Sources: aprilwu background/continuity cluster (237/366); museaigen background/extras/geometry; apimodels scene/props + identity; liangdabiao base; imaginevid unwanted humans; realyoking drift anchors.

```text
背景杂乱 (70) cluttered background
背景跳变 (44) background jumping · 背景穿帮 (38) background continuity break
背景平移 background panning/translating [fixed camera] · 背景出现物件 objects appearing in background
背景场景改变 background changing · changing room/car geometry · subway structure errors
建筑结构错乱 architecture scrambling · 停车场结构变形 car-park structure deforming
bent signs, trunks, buildings · scenery entering wrong side · teleporting background
static background [scoped: walking selfie] · background jump cuts · frozen waves
新人物 new person · 新道具 new prop · additional people [solo locked]
多人/路人出现 extra people/passers-by [scoped] · no hands or people [product macro]
no hands [educational/tabletop] · no extra characters entering
passersby looking at camera · deformed passerby faces · cloned pedestrians
男友入镜 (12) boyfriend entering frame [POV] · 手机穿帮 (12) phone visible [selfie]
镜头穿帮 (13) camera/rig visible
background buildings/signs/props/furniture swapping or vanishing
老板变样 the owner changing appearance [local-discovery extras]
```

Notes: extras direction is mostly positive (unposed, occupied, not looking, independent trajectories, foreground framing) with negatives only for looking/cloning/deformation — banning extras entirely when the scene needs life produces the frozen-background failure. POV/selfie frame-intrusion items （男友入镜/手机穿帮/镜头穿帮） pair with premise locks and subtraction fixes. Scene-image hygiene (liangdabiao/dichenxiang): a person in the scene reference becomes the subject; declare scene references as the environment or they render as posters/screens.

### 3.10 Text / UI

Sources: aprilwu text cluster (355/366 — the largest); apimodels text/branding; museaigen text/UI/post; imaginevid text failures; realyoking no-text-in-generation; dichenxiang on-screen text rules; liangdabiao base ending.

```text
水印 (278) watermark · 字幕 (220) subtitles · 字幕水印 (32) subtitles-and-watermark
字幕错误 (17) subtitle errors · 字幕错别字 (16) subtitle typos · 字幕错字 subtitle typos
文字 text · 可读文字 readable text [scoped: when no text wanted] · 乱码字幕 garbled subtitles
garbled or flickering text · garbled Chinese text · background text gibberish in focus
文字错误 (16) text errors · wrong price/countdown/temperature/benchmark numbers
logo (32) · logo错误 (20) wrong logo · Logo
贴纸 stickers · 边框 borders · 界面元素 UI elements · camera UI · timecode
speech bubbles · end card · black bars · borders/frame 边框
text covering the face [live/talking]
no warped label, no extra text [product] · no extra equations, no warped text [educational]
invented captions or watermarks · text, subtitles, or watermarks
```

Notes: rendered text is the single largest failure cluster in the only repo that counted. Strategy across repos is avoidance, not hope: clean frames in generation, captions/titles burned in post (realyoking, apimodels MV167, museaigen T2); blank side of packaging, label facing away, plain unlabelled bottle (aprilwu fixes); one number on screen maximum, checked twice; static caption in plain system font instead of animated price tags/countdowns. When text *is* wanted, dichenxiang/imaginevid rules apply instead of bans: exact strings in quotes, surface and layout specified, position specified, already printed before the shot and unchanged during camera movement, fictional brands to avoid trademark garbling. Never require and forbid the same text.

### 3.11 Audio / dialogue

Sources: aprilwu audio cluster (92/366); dichenxiang dialogue discipline + silence guards; liangdabiao dialogue red line + glitch items; apimodels audio/language; museaigen audio; realyoking pronunciation/voice; imaginevid audio formula (positive form).

```text
口型不同步 (24) lip-sync mismatch · 台词口型错位 line/lip misalignment
音画不同步 (40) audio–video out of sync · sound misalignment
口型与台词不同步 lip movement out of sync with dialogue · 嘴型僵硬 stiff mouth shape
牙齿穿出嘴唇 teeth piercing through lips · 下颌错位 jaw misalignment
嘴型错位 lip-sync misalignment
收音浑浊 muffled recording · noise interference · 环境杂音 ambient noise [scoped]
spoken-line mismatch · swallow/omit/repeat/add words · word-by-word pauses
mechanical voice 机械音 / 机械腔 · odd accent 奇怪口音 · wrong language / mixed language
非中文发音/混合语言 non-Chinese/mixed language [scoped to declared language]
accent unspecified [process] · language switching mid-video [process, unless scripted]
voice drifting in age/gender/accent/timbre · two characters sharing one voice
背景音乐 background music [scoped] · 无背景音乐 / no music [silence guard]
旁白 narration [scoped] · voiceover [scoped] · singing [scoped]
无对白 / no speech [silence guard] · dialogue/voiceover/lip-sync [scoped: silent prompts]
transformation whoosh [transition] · kiss sound effect, sitcom laugh, sudden accented drum hit [scoped example]
silence or music-only audio [implied negative: ambient bed required]
```

Notes: silence guards are scoped exclusions, not list filler — the model invents speech and music by default, so `no speech` / `no music` / `AUDIO — STRICTLY NO MUSIC` are headline constraints when wanted, and harmful when dialogue/score is the point (liangdabiao: effects-only writing produces a mute film; score judged by genre, never blanket no-score). Lip-sync engineering is mostly positive: lines once at the moment of speaking, mouth visible in shot size, speech-rate budget, short lines, pronunciation guides, language+accent named every part, voice profile verbatim. Muffled-audio fixes are staging (lavalier close-mic, air conditioner off, distance-to-mic logic), not more negatives.

### 3.12 Genre guards and process/editorial negatives

Sources: apimodels genre/taste guards; aprilwu compliance clusters; museaigen behaviour negatives; imaginevid editorial negatives; realyoking process nevers (§1.6); dichenxiang seam/production prohibitions; masonmosen honesty rules.

```text
电影级浅景深 cinematic shallow depth of field [phone-realism]
商业广告写真感 commercial-ad portrait feel · 影楼感/写真感 photo-studio feel
HDR [phone tier] · 影棚精修 studio retouching · perfect lighting 禁完美打光
超清锐利 ultra-sharp clarity 禁超清锐利 [phone/dance tier]
刻意性感化/暴露服装 deliberate sexualisation/revealing outfit [scoped]
胸部或腿部局部特写 chest/leg close-ups [boyfriend POV]
deliberate pulling or exposing of clothing [POV guardrail]
exaggerated hip-swaying runway poses · 走秀感 runway feel
现代物品 modern objects [period] · anachronisms
Not a cartoon, not stylized [photoreal register]
误导性断言 misleading claims · 夸大疗效 exaggerated efficacy · 诊疗承诺 treatment promises
隐私泄露 privacy leaks · 血腥画面 gore [health]
具体个股推荐 specific stock tips · 收益承诺 return promises
误导性收益数字 misleading return figures · 诱导投资 inducing investment [finance]
血腥/虐杀 gore/slaughter · 过度惊吓 excessive scares · 廉价恐怖 cheap horror
跳脸突兀 abrupt jump-scares [horror]
```

Editorial/process negatives (not prompt text — what not to do, publish, or claim): still-image-only evidence; launch announcements; generic model mentions; unrelated models; hidden prompts; duplicate media; invented version numbers / public API / general availability; reconstructed text presented as verbatim; popularity treated as evidence; credentials or raw API responses in Git (imaginevid). No claiming frame-lock/last-frame-bound without real decoded frames; no planned text/thumbnail passed off as observation; no fast-changing item as fixed value; no indeterminate upgraded to stable; no "basically consistent" verdicts; no canvas wiring presented as model-side binding; no planning draft presented as accepted (dichenxiang). No face-lock promises; no delivering unviewed clips as "fine"; no fabricating picture/sound detail; audio/lip-sync/motion explicitly handed to user final check (masonmosen). Realyoking's process nevers are listed in full in §1.6.

---

## 4. Ready-to-paste avoid blocks

Three blocks assembled from the merged inventory, in the two-tier form aprilwu validates: a short in-prompt avoid clause (top failures) plus a fuller negative field. Trim dynamically before use — delete items for elements not in your shot (no earrings, no mole, no product), add mirror items for your specific locks (named accessory/prop/garment disappearance + deformation), and scope anything that would fight your positive prompt (handheld shake, beauty filter, music, dialogue). Chinese blocks are given because the Chinese terms are the functional text in most source prompts; English equivalents follow each.

### 4.1 Selfie / talking-head UGC

For phone front-camera or tripod talking-head, one person speaking to lens, reference-locked identity. Assumes raw phone pipeline (no beauty filter); if your format is filtered platform selfie, swap the smoothing items per §3.2. Sources: aprilwu talking/selfie signatures, museaigen T1/T2 constraints, apimodels phone-flaw bans, liangdabiao glitch items, masonmosen anchoring, dichenxiang silence guards (inverted: speech wanted, music scoped).

In-prompt avoid clause:

```text
避免：口型不同步、面部漂移、表情僵硬、过度磨皮、字幕水印。
Avoid: lip-sync mismatch, face drift, stiff expression, over-smoothing, subtitles or watermark.
```

Negative field:

```text
换脸，面部漂移，五官变形，脸型变宽变圆，网红脸，痣换位，新增痣，发型改变，发际线漂移，
蜡像皮肤，重度美颜磨皮，塑料皮肤，瓷白磨皮，浮动毛孔，肤色闪烁，面部独立补光，
频繁机械眨眼，瞬间开闭眼，斗鸡眼，双眼朝向分离，表情僵硬，僵硬微笑，持续盯着镜头，
口型与台词不同步，嘴型僵硬，牙齿穿出嘴唇，下颌错位，机械音，奇怪口音，收音浑浊，
手部畸形，多余手指，手指融入面部，服装变化，服装变色，
发丝穿过皮肤或眼睛，整片头发随风甩动，
数字变焦，云台漂浮感，完美稳定运镜，全程锐利，HDR，影棚精修，电影级浅景深，
画面闪烁，光源换边，曝光跳动，背景跳变，新人物，新道具，
字幕，水印，贴纸，文字，边框，界面元素，无背景音乐
```

```text
face swap, face drift, feature deformation, face widening/rounding, influencer face,
mole relocating, new mole, hairstyle change, hairline drift,
wax-figure skin, heavy beauty-filter smoothing, plastic skin, porcelain-white smoothing,
floating pores, skin-tone flicker, separate facial fill light,
frequent mechanical blinking, instantaneous blinking, cross-eyes, diverging eyes,
stiff expression, stiff smiling, continuously staring at camera,
lip-sync mismatch, stiff mouth shape, teeth piercing lips, jaw misalignment,
mechanical voice, odd accent, muffled audio,
deformed hands, extra fingers, fingers merging into face, outfit change, outfit colour change,
hair strands through skin or eyes, whole hair whipping,
digital zoom, gimbal floating feel, perfectly stabilised movement, sharp throughout,
HDR, studio retouching, cinematic shallow depth of field,
frame flicker, light source switching sides, exposure jumping, background jumping,
new person, new prop,
subtitles, watermark, stickers, text, borders, UI elements, no background music
```

Adjustments: tripod (non-selfie) talking-head — add `画面中不出现相机/手机` (no camera/phone in frame) and delete digital-zoom/gimbal items if the shot is locked off; selfie — add `手机穿帮` (phone visible) only if the phone itself must not appear, and `第三人称视角` (third-person view); silent selfie (ambient only, VO in post) — replace the lip-sync/voice items with `无口播，无字幕，无配乐` (no on-camera speaking, no subtitles, no music) and add the scoped mouth bans from §3.3; POV variant — add `男友入镜` (camera person entering frame) and delete staring/lip-sync items as applicable. Keep slight handheld shake, focus breathing, exposure drift, and compression as positives — they are deliberately absent above.

### 4.2 Product UGC

For talking-head product demo / unboxing / before-after, reference-locked person + product. Sources: aprilwu e-commerce core + talking swap-ins + beauty signatures, apimodels prop/text items, imaginevid text-lock/count-lock, realyoking product template, liangdabiao dynamic items.

In-prompt avoid clause:

```text
避免：口型不同步、产品变形、logo错误、背景杂乱、手部畸形。
Avoid: lip-sync mismatch, product deformation, wrong logo, cluttered background, deformed hands.
```

Negative field:

```text
换脸，面部变形，表情僵硬，口型不同步，收音浑浊，字幕错字，
产品变形，产品颜色改变，色号跳变，logo错误，包装文字乱码，数字错误，
手部畸形，手指异常，多余手指，手指遮挡关键步骤，
背景杂乱，背景跳变，画面抖动过度，节奏拖沓，
过度曝光，产品反光刺眼，色彩过艳，肤色跳变，妆容变化，
服装变化，发型改变，新人物，新道具，重复道具，悬浮道具，
字幕，水印，贴纸，文字遮挡面部，边框
```

```text
face swap, face deformation, stiff expression, lip-sync mismatch, muffled audio,
subtitle typos,
product deformation, product colour change, shade jumping, wrong logo,
garbled packaging text, wrong numbers,
deformed hands, abnormal fingers, extra fingers, fingers covering the key step,
cluttered background, background jumping, excessive shake, dragging pace,
overexposure, harsh product glare, over-vivid colour, skin-tone jumping, makeup change,
outfit change, hairstyle change, new person, new prop, duplicated props, floating props,
subtitles, watermark, stickers, text covering face, borders
```

Adjustments: add one product-specific failure (fake absorption, shade distortion, left/right swap, melted product, egg sticking — aprilwu's tail is the model); mirror your exact locks (named accessory/prop disappearance + deformation; strap/earring/glasses items from §3.6); before/after — add `左右肤色断层` (left/right skin-tone banding), visible comparison edges, filter switch before the end; live-selling — add text-over-face (already in), oversaturation, continuity-break props, and repair the generic set with hands/identity/product items above; product-only hero (no person) — replace person items with `no hands unless scripted, no extra text, no warped label`, keep count-lock positives for garnish/props. Positive counterparts that do more than negatives here: one number on screen, blank packaging side, locked Kelvin/WB, one continuous take for proof actions, texture close-up beat.

### 4.3 Portrait close-up

For first-frame portrait animation and extreme facial close-up. This is liangdabiao's dynamic base (§2.2) with museaigen/apimodels close-up items merged; **trim it to your frame before pasting** — delete earring/mole items that don't exist, add hairpin/glasses/strap/satin items that do (§2.2 table). Sources: liangdabiao base + dynamic assembly, museaigen identity/skin/eyes, apimodels fashion-portrait.

In-prompt avoid clause (only if your surface has no separate negative field; otherwise keep the field separate):

```text
避免：换脸、五官漂移、蜡像皮肤、频繁机械眨眼、光源换边。
Avoid: face swap, feature drift, wax-figure skin, frequent mechanical blinking, light source switching sides.
```

Negative field:

```text
换脸，脸部重绘，五官漂移，脸型变宽变圆，下颌变方，鼻子变大，鼻梁变塌，眼睛变小，
眼型改变，眉毛变粗，痣换位，痣消失，新增痣，发型改变，发际线漂移，
耳环消失，耳环变形，衣服颜色改变，异色瞳，虹膜贴图跳动，斗鸡眼，双眼朝向分离，
眼睑闭合时虹膜浮在表面，瞬间开闭眼，频繁机械眨眼，脖子拉长，肩膀错位，
蜡像皮肤，重度美颜磨皮，塑料皮肤，浮动毛孔，新增粗毛孔，肤色闪烁，
发丝穿过皮肤或眼睛，整片头发随风甩动，
光斑跟着人移动，光源换边，曝光跳动，强光斑，硬阴影，暖橙滤镜，
背景平移，背景出现物件，虚化跳变，焦点抽动，突然推拉，手持晃动，
转场，慢动作，叠影，边框，水印，字幕，贴纸，新人物，新道具
```

```text
face swap, face redrawn, feature drift, face widening/rounding, jaw squaring,
nose enlarging, nose bridge collapsing, eyes shrinking, eye shape changing,
brows thickening, mole relocating, mole disappearing, new mole,
hairstyle change, hairline drift, earring disappearing, earring deforming,
clothing colour change, heterochromia, iris texture jumping, cross-eyes,
diverging eyes, iris floating on closed lids, instantaneous blinking,
frequent mechanical blinking, neck lengthening, shoulders misaligning,
wax-figure skin, heavy beauty smoothing, plastic skin, floating pores,
new coarse pores, skin-tone flicker,
hair strands through skin or eyes, whole hair whipping,
light patch moving with the person, light source switching sides,
exposure jumping, harsh light patch, hard shadows, warm-orange filter,
background panning, objects appearing in background, bokeh jumping,
focus pumping, sudden push/pull, handheld shake,
transition, slow motion, ghosting, borders, watermark, subtitles,
stickers, new person, new prop
```

Adjustments: speaking portrait — add `口型与台词不同步，嘴型僵硬，牙齿穿出嘴唇，下颌错位` and do **not** add mouth-opening/teeth/pouting/exaggerated-expression bans (§1.2); silent portrait — those scoped bans may be added deliberately; handheld close-up (not fixed camera) — delete `手持晃动` (handheld shake) and `背景平移` (background panning), add gimbal-float/perfect-stabilisation items from §4.1; flash portrait — add illogical flash strobing, face blown out, skin detail lost; beauty close-up — add shade jumping, lip-shape deformation, teeth discolouration, lash clumping, makeup-edge over-sharpening. Positive counterparts: identity-lock sentence, preserve-don't-invent skin sentence, anatomical blink paragraph, one-source light derivation, lag chain — the list only closes the loop those positives open.

---

## 5. Assembly checklist

Before pasting any avoid block:

- [ ] Genre chosen first: story generation → few scoped exclusions, no standalone list (liangdabiao Mode C / dichenxiang); portrait/commercial/segmented → list form per §1.
- [ ] Positive target written first; Preserve/must-keep before Avoid (imaginevid / realyoking / dichenxiang).
- [ ] Every locked item mirrored (disappearance + deformation + colour change); every absent element's items deleted (liangdabiao dynamic trimming).
- [ ] At least one failure item specific to this shot/product/prop — not only category core (aprilwu tail, apimodels/museaigen mirroring).
- [ ] No ban on behaviour the prompt needs (mouth-opening in dialogue, shake in handheld, smoothing in filtered pipeline, music/speech guards inverted correctly).
- [ ] Each ban scoped: span, subject, region, or whole film stated where it matters; intentional changes exempted by name.
- [ ] Desired imperfections protected explicitly (freckles/mole persistence, no auto-centring/levelling, constant-sharp-focus ban in phone tier).
- [ ] Text strategy decided: clean frame + post captions, or exact quoted in-frame text — never both required and forbidden.
- [ ] Silence guards present iff wanted (`no speech` / `no music`); dialogue written once, budgeted, mouth visible.
- [ ] Debugging plan: add observed failure to negatives and re-run once (aprilwu), then reframe / simplify / lock / prove / relight; one variable per retry (realyoking / imaginevid / dichenxiang seam order).

## 6. Source index

- masonmosen — [github.com/masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) — §1.1 restrictions philosophy, negative anchoring.
- liangdabiao — [github.com/liangdabiao/realistic-portrait-video](https://github.com/liangdabiao/realistic-portrait-video) — §1.2 closed loop + removed bans; §2.2 full base list + dynamic assembly.
- dichenxiang — [github.com/dichenxiang/muse-video-prompt](https://github.com/dichenxiang/muse-video-prompt) — §1.3 positive-first, scoped exclusions, silence guards.
- aprilwu1988 — [github.com/aprilwu1988/muse-video-prompts-plus](https://github.com/aprilwu1988/muse-video-prompts-plus) — §1.4 two-tier avoid + negative-first debugging/fix moves; §2.1 frequency data, clusters, category signatures.
- imaginevid — [github.com/imagineVid/Awesome-muse-video-prompts-and-skills](https://github.com/imagineVid/Awesome-muse-video-prompts-and-skills) — §1.5 Preserve-first Avoid tail; count/text/audio locks.
- realyoking — [github.com/realyoking/Better-Muse-Video-Generate-Skill](https://github.com/realyoking/Better-Muse-Video-Generate-Skill) — §1.6 negative anchors, natural-look avoid, process nevers.
- apimodels — [github.com/apimodels/muse-video-prompts](https://github.com/apimodels/muse-video-prompts) — §1.7 failure-derived lists, per-shot Avoid, restraint clauses, genre guards.
- museaigen — [github.com/museaigen/awesome-muse-prompts](https://github.com/museaigen/awesome-muse-prompts) — §1.7 mirrored/grouped negatives, positive-spec-as-negative, behaviour negatives.
