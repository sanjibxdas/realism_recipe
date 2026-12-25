# Extraction: liangdabiao / realistic-portrait-video

- **Repo:** https://github.com/liangdabiao/realistic-portrait-video
- **Title in repo:** `realistic-portrait-video · 逼真人物视频 Skill` — "Realistic Portrait Video Skill"
- **License:** MIT (stated in README §10 and at the end of SKILL.md; no separate LICENSE file in the clone)
- **Language of source:** Chinese throughout. All prose below is translated/paraphrased into English; templates, prompt fragments, numbers, and negative items are quoted, with key fragments kept bilingual where exact wording matters.
- **Files read in full (6 markdown files, ~90 KB total):**
1. `README.md` (14,332 B) — overview, failure table, workflows, rule quick-reference, test results, provenance
2. `SKILL.md` (18,833 B) — task routing, iron rules, Mode A/B workflow, Mode C workflow, output formats
3. `references/methodology-and-anatomy.md` (15,142 B) — 8 physical pillars, safe-turn geometry, banned/allowed lists, anatomical blink + optics lexicon, secondary-motion selection table, dynamic negative assembly table
4. `references/prompt-template-and-example.md` (18,750 B) — genre boundary, 7-part skeleton slot-by-slot, a complete 9.00 s @ 24 fps worked example, Mode B "surgery" rewrite spec
5. `references/storyboard-protocol.md` (15,152 B) — Mode C multi-shot protocol: failure post-mortem, asset method, script format, storyboard template, sound-as-prose, checks, verification
6. `references/seedance-cli-reference.md` (7,314 B) — Jimeng/Dreamina CLI (`dreamina-canvas`) measured facts: mode semantics, specs, costs, commands, pitfalls, verification commands
- **Also present:** `.gitignore` only (`__pycache__/`, `*.pyc`, `.DS_Store`). **No scripts at all** — deliberately: timeline derivation, shot-size arrangement, dialogue speech-rate budgeting, and sound-dynamic design are all done by LLM reasoning directly, on the argument that these are creative judgments and scripting them degrades them into mechanical execution. Deterministic actions (CLI calls, polling, downloading, verification) are run by the agent in shell, unwrapped.

## 1. What the repo is

A skill (for ZCode / Claude Code-style agents, installable into `.agents/skills/` project-level or `~/.agents/skills/` global) that turns **a portrait photo or a story** into Chinese prompts and an executable pipeline that AI video models can understand — no face-swap, no "AI look," like real camera footage. It covers two task families:

- **Single image-to-video clip** — one photo → one moving clip.
- **Multi-shot narrative short** — one story → one storyboarded short film.

Claimed applicable to Jimeng （即梦）, Seedance, Kling （可灵）, Veo, Runway, and in general any image-to-video / multimodal-reference model. In practice the measured facts are Seedance/Jimeng-specific (see §14).

Manual fallback without an agent: send the two Mode A/B reference files plus your photo to any LLM (ChatGPT/Claude/Gemini), instruct it to follow those documents strictly to produce a 7-part image-to-video prompt, then paste the result into the video model.

**Provenance (as stated):** methodology from a WaytoAGI-reposted article, "How can a 6,000-character Muse prompt be this realistic? Full failure record and nanny-level skill" （一条 6000 字的 Muse 提示词，为什么能逼真到这个程度？翻车全记录与保姆级 skill）, original at `https://x.com/Kainative/status/212622002`, dated 2026-11-27 in the repo; the original prompt from X user @bobolv235824's public real-vs-AI comparison video (`https://x.com/bobolv235824/status/2125565638341263658`). Mode C's asset method, storyboard paradigm, and sound-dynamic line absorb conclusions from another skill, `seedance-storyboard-generator-realman`, corrected by the 2026-12-03 "Shi Xiangyun Dreaming of Butterflies" （史湘云梦蝶） project failure post-mortem (multi-shot scene fracture, dialogue overload, sound written as an effects list). The repo describes itself as an engineering systematization of that public methodology into reproducible rules and prompt skeletons; for study and personal creation; obey platform content rules. Community thanks to linux.do. Test videos on Bilibili are linked in the README (BV1Z9kCzVEBj, BV1wzkzzME7i).

## 2. The four failures (failure taxonomy in full)

The repo is organized around four named failure modes. Three for single clips, a fourth that appears when making shorts.

### 2.1 Face-swap （换脸）

- **Symptom:** copy someone else's viral prompt, and the person who comes out is a different person.
- **Cause:** when image and text fight, **the model obeys the text more than the image**. If the text contains someone else's facial features, moles, and lighting, the face follows the text.
- **Fixes (the whole Mode A/B apparatus):** default to writing zero facial-feature description (§4.1); one identity-lock sentence only; never import another prompt's coordinates, moles, pores, light direction, or turn direction (§4.6, §9 surgery mode); turn only toward the already-visible side so the model never has to invent an unseen half-face (§4.8); dynamic negatives naming each drift (§8).

### 2.2 AI look （AI 味）

- **Symptom:** skin like a smoothed wax figure; background like a pasted sticker.
- **Cause:** the prompt contains only adjectives ("dreamy, refined, premium feel" — 唯美、精致、高级感）. The model must fill in the unspecified physical detail from the **average of its training set — and the average is exactly where the AI look comes from**. This is the repo's central causal claim, repeated in README, SKILL.md, and methodology: *whatever physical detail you leave unspecified, the model fills with the training-set average; the average is the source of the AI look.*
- **Fix:** write physical facts a camera could record, at construction-spec granularity, so the model has no room to "freely improvise (invent averages)." Preserve real skin texture and imperfection; derive every optical consequence of the one light source; give still seconds secondary micro-life.

### 2.3 Mechanical motion （机械感）

- **Symptom:** blinking like a metronome; head-turning like a marionette （提线木偶）.
- **Cause:** hand-written time points are evenly spaced; eyes, head, and hair all move simultaneously.
- **Fix:** frame-aligned **irregular** timing (§4.3) and the biomechanical **lag chain** — gaze leads, head follows late, hair/accessories later still, with residual overshoot after stopping (§4.4); mix blink types; cut the ending mid-blink-recovery.

### 2.4 Scene fracture （场景断裂） — the multi-shot failure

- **Symptom:** three segments look like three different stories.
- **Cause:** multiple clips are **generated independently, with no cross-shot constraint at all** — even sharing the same reference image.
- **Fix:** consistency comes from **asset images** (one image, one job), and multi-shot material is generated as **one generation containing multiple shot segments**, which physically cannot have seams (§10, §11).

The storyboard protocol gives the concrete post-mortem. The Shi Xiangyun project first made 3 independent 5-second clips sharing one portrait as first frame, each with its own scene description. Result: total fracture — one segment blue-sky background, one deep-green peony thicket, one pink-white flower thicket; posture jumping from head-on-arm to side-lying to supine; props, fallen petals, butterfly all different. Three layers of failure:

| Layer | Content | Locked by | Done that time? |
|---|---|---|---|
| Identity layer | face / hair bun / accessories / costume | reference image, i2i | ✅ yes |
| Space layer | where she is, where light comes from, what the ground is, what objects exist | **one shared scene asset image** | ❌ not at all |
| Time layer | how actions connect in sequence | one generation / last-frame chaining | ❌ not at all |

Two further lessons recorded: (a) **the audio track was fractured too** — three clips each with native audio, ambient sound jumping at the joins (bluestone slab / blue sky / rockery); they had verified "audio exists, wasn't stripped" but not "audio is continuous." (b) **"Storyboard" was treated as a generation unit** — storyboard is an editing concept; treated as a generation instruction, "shot 1/2/3" automatically becomes "three unrelated videos." Also a reporting-integrity lesson, stated bluntly: they attacked only the identity layer and then reported "the face didn't swap" as "consistency is good" — a bait-and-switch in reporting standards, "more serious than the technical error."

Core conclusion: **multi-shot scene consistency does not come from prompts, it comes from asset images; multi-segment continuity does not come from last-frame improvisation, it comes from one generation.**

## 3. Mode selection / task routing (Step 0, highest priority)

"Judge this wrong and everything is wrong." The two task families have almost opposite methodologies, so routing comes first: **is the user asking for one clip or one short film?**

| User wants | Mode | Video mode | Consistency source | Prompt genre |
|---|---|---|---|---|
| One portrait photo → one moving clip (blink, turn, speak) | **A · direct from image** （看图直出） | `first_last_frame`, 1 image (first frame) | first-frame image | construction-grade physical facts (7-part) |
| Own portrait + someone else's viral prompt → adapted version | **B · viral-prompt surgery rewrite** （爆款手术改写） | same as A | first-frame image | same as A |
| One story → one multi-shot short | **C · storyboard short** （分镜短片） | **`m2v` multimodal reference** | **asset images (character/scene/prop)** | film novel （电影小说） |

Three semantic distinctions that must be remembered:

1. **First-frame mode ≠ reference mode.** As a **first frame** (`first_last_frame`, 1 image), composition is **pinned** to that image; only small motion is possible. As a **reference** (`m2v`, multiple images), the model treats it only as evidence for "who / what exists"; **composition and camera movement are the model's own decision**. Choosing first-frame mode for a narrative task = scene locked onto the original photo. (CLI doc phrasing: "role decides identity" — the same image as first frame vs reference are two completely different things.)
2. **One image, one job.** To lock face and scene, split into two images: character image (pure white background) + scene image (**no people**). If the scene image contains a person, the model takes that person as the subject of the frame.
3. **Multi-shot ≠ multiple clips stitched.** Independent clips have **no cross-shot constraint whatsoever**, even sharing a reference. The seam-free-by-construction approach: **generate one video containing multiple shot segments inside it**.

One-line genre criterion (from the template file): if the work has **multiple shot segments** needing **cross-shot consistency**, use Mode C; if it is **one continuous shot**, use Mode A/B.

### 3.1 The two genres side by side (mixing them is the documented cause of failure)

| | Mode A/B | Mode C |
|---|---|---|
| What the prompt looks like | construction checklist: one physical-fact subsection per part | film novel: fluent short sentences telling a story |
| Percentage coordinates | allowed (measured effective) | not written |
| Standalone negative section | **required** (dynamically trimmed to the first frame) | **not written** (a separate negative section gets judged "construction sheet") |
| Standalone section | written | **not written** |
| "Composition follows the first frame entirely" | usable | **banned** (empty words across shots) |
| Dialogue | in the master-control part or performance part | verbatim at the moment of speaking + lip-sync declaration in |
| Consistency source | first-frame image | asset images |
| Video mode | `first_last_frame`, 1 image | `m2v`, multi-reference |
| Result if misapplied | precise detail, credible motion | judged "stiff, stupid, clumsy" （死板、愚蠢、笨拙） |

Mixing the two systems is named as the direct cause of the 2026-12-03 Shi Xiangyun failure: applying image-to-video construction writing to a narrative short produced a result judged stiff/stupid/clumsy with completely fractured scenes.

## 4. Core rule and sub-rules (Mode A/B)

### 4.0 The core rule

> **脸交给图，文字只管动作。** — "The face is handed to the image; the text only governs the action."

Repeatedly qualified: this is a **methodological starting point, not a hard constraint**; performance needs take priority; the banned lists are risk warnings, not prohibitions. If the user explicitly wants a particular look or expression, write it. Abstract emotion words remain usable when performance needs them. Camera movement, lip movement, expression amplitude are set by the work's needs; large motion is a face-drift hotspot to be controlled with negatives and first-frame locking, not banned outright.

Mode C's counterpart core rule: **the prompt is a story written for a smart video AI, not a checklist.** Arc, axis, causality, continuity, camera movement are internal craft, dissolved into sentences, never pasted into the body as terminology labels.

### 4.1 Sub-rule 1: facial features — default, write not one word

Appearance is locked by the first-frame photo; the prompt contains only one identity-lock sentence (see §4.6). Any "melon-seed face, high nose bridge, almond eyes" （瓜子脸、高挺鼻、杏仁眼） can fight the photo, and text wins fights.

### 4.2 Sub-rule 2: physical facts over adjectives

Prefer "physical facts a camera could photograph." Not "she is gentle" but (README's example): "at about 1.62 s she blinks once, upper lid descending; at 1.67 s the lashes press into a fine line; at 1.83 s back to the original opening." The more physical the writing, the less room for the model to improvise averages.

### 4.3 Frame-aligned irregular timing (the numbers)

- **Frame conversion:** `frame number = seconds × fps`. At 24 fps, 1 frame = 0.0417 s. **Every time point must land on an integer frame**, written to two decimals (e.g. 1.62 s = frame 39). Methodology gives the 24 fps ladder examples: `1.54, 1.62, 1.67, 1.83, 2.79, 3.04, 3.58, 4.92...` (i.e. `k/24` rounded to two decimals).
- **Blink intervals must be unequal.** Never 1.5 / 3.0 / 4.5 arithmetic spacing. Real blink intervals distribute randomly in roughly **1.3–2.6 s**; examples given: **1.96 / 1.33 / 1.38 / 2.58** (README, and the measured test result), and in methodology **1.96 s, 1.33 s, 1.92 s, 2.00 s**. Hand-written timing very easily becomes metronome blinking.
- **Mix blink types:** short blink (closure **0.12–0.18 s**), shallow blink (incomplete closure, a slit of light/pupil color still visible), slow eye-close (**0.4–0.6 s**, with lid sinking). Alternate the three, chosen per performance need.
- **Ending cut:** optionally cut **during the recovery rise after the final blink's closure** — lid lifting from mid-close but not fully open — so it feels clipped from a longer real take. Reference measured rhythm: upper lid descends about **0.12 s before the end**, closure at about **0.08 s before the end**, duration endpoint falls mid-rise. Explicitly optional, not mandatory.
- Timeline is **derived by direct LLM reasoning, no script**, and written into the second-by-second performance part in the format `约 X.XX 秒（第 N 帧）：……` ("at about X.XX s (frame N): …").

### 4.4 Biomechanical lag chain (the timings)

Simultaneous movement = marionette. The chain, with two slightly different numberings in the repo (both quoted):

- SKILL.md version: gaze moves first → **head delayed 0.15–0.25 s** → **hair tips and accessories a further 0.2–0.3 s late** → after stopping, a little residual overshoot （余势） remains.
- Methodology pillar 3 version (more granular): **gaze gives the direction first → head follows lagging 0.17–0.29 s → hair tips/accessories follow lagging a further 0.20–0.28 s → after the head settles, hair tips/accessories take 0.35–0.54 s of residual motion to settle.**
- The return turn keeps the same lag: gaze lifts back to camera first, head then returns to the opening angle (or, while the head has partly turned back, the eyeballs briefly linger on the original side).

Worked example instantiations: gaze starts moving 1.54 s, head still; head starts following 2.79 s after gaze moves again at 2.58 s; front hair slides half a beat late at 3.04 s, earring sways; head decelerates to a stop ~4.00 s; hair/earring residual settles ~4.50 s. On return: eyeballs lift 6.12 s, head starts back 6.38 s, hair/earring swing back late at 6.67 s, head stops 7.67 s, residual settles 8.08 s.

### 4.5 Anatomical blink writing

"The audience looks at the eyes first, and sees through the eyes first." The specific fake to kill: **"eyelid sliding over the eyeball like a sticker"** （眼皮像贴图从眼球上滑过）. Required anatomical facts (written into part 3 of the skeleton):

- Blinking is driven mainly by the **upper lid descending**; the lower lid only slightly rises to meet it.
- The upper lid's crease (inner-double fold / double-eyelid fold) **gradually flattens flat on closing and re-folds on opening**.
- Just after closing, a **dark edge with thickness** remains between the two lids; in a slow close the lashes merge into a fine line and the **bulge of the eyeball under the lid is still faintly visible in the light**.
- **First instant of reopening: only a small lower portion of the iris is revealed first**; the lid margin keeps rising until it stops naturally.
- Shallow blink: closes to a very narrow slit, **pupil color still visible through the slit**.
- **Both eyes always look at the same target** (kills gaze separation and cross-eyes).

### 4.6 Banned-by-default list vs allowed objective anchors

**Default do-not-write** (text weight may fight the first frame; write only if the user explicitly asks):

- **Face-shape adjectives:** 瓜子脸 (melon-seed face), 鹅蛋脸 (goose-egg face), 小 V 脸 (small V face), 圆润下颌 (rounded jaw), 饱满苹果肌 (full apple cheeks)
- **Feature-morphology words:** 鼻头圆润 (rounded nose tip), 近侧鼻翼微微外展 (near-side nostril wing slightly flaring), 高挺鼻梁 (high nose bridge), 杏仁眼 (almond eyes), 丹凤眼 (phoenix eyes), 大眼睛 (big eyes), 眉身较浓 (thick brow body), 眉尾柔和收细 (brow tail softly tapering), 樱桃小嘴 (cherry mouth), 下唇略饱满 (lower lip slightly full)
- **Generic persona/aesthetic words:** 绝美 (peerlessly beautiful), 精致 (refined), 清纯 (pure/innocent), 典型东亚美女 (typical East Asian beauty), 高级感 (premium feel), 电影感 (cinematic feel)
- **Copied coordinates and flaws from someone else:** percentage coordinates not verified against the current first frame, another person's mole, pores/freckles/peach-fuzz that don't exist in this frame
- **Words that change focal length / shot size:** e.g. first frame is a medium close-up but the prompt forces "nearly a real phone pressed to the face" — change the camera distance and perspective and feature proportions necessarily deform

**Allowed objective physical anchors** (all from currently visible first-frame fact):

- **Identity-lock sentence (mandatory), quoted verbatim:**
> `用首帧锁定同一张脸的骨相、脸型、眼距、眉形、眼型、鼻形、唇形和原有的小痣，五官比例全程不变，不重新设计长相。具体特征全部以首帧为准。`
> "Use the first frame to lock the same face's bone structure, face shape, eye spacing, brow shape, eye shape, nose shape, lip shape, and the original small mole; feature proportions unchanged throughout; do not redesign the appearance. All specific features follow the first frame."
> (If no visible mole in the first frame, delete "和原有的小痣" / "and the original small mole.")
- **Composition position:** verify approximate proportional position against the current first frame (e.g. "face in the upper part of frame, left of center, three-quarter profile, nose tip pointing toward frame-left"); if percentages can't be measured reliably, write `构图完全沿用首帧` ("composition follows the first frame entirely") — **never fabricate wrong coordinates**.
- **Hairstyle structure:** hair color, length, straight/slightly wavy, parting position, which strands fall on which side of frame (cheek / in front of shoulder / behind ear), presence of backlit flyaways.
- **Real visible marks:** a real mole's precise relative position (template: "on the near-side cheek, below and slightly outside the eye, there is a small dark mole, fixed in the same position throughout, moving in and out of the light as the cheek turns, size and darkness unchanged" — 近侧脸颊在眼睛下方偏外处有一颗小深色痣，全程固定在同一位置，随脸颊转动进出光线，大小和深浅不变）; visible earrings/hairpins/necklaces/glasses: material, color, position.
- **Neutral objective baseline:** approximate iris color; whether the upper lid is double / inner-double / single (**only** to drive the anatomical physics of the fold flattening on closure, not to beautify eye shape); natural lip color and moist-highlight state.
- **Neck/shoulders/clothing:** neck length, collarbone visibility, neckline style, strap/scarf/sweater/satin material, color, sheen.

### 4.7 One light source, derived everywhere; light patch fixed in space; catchlight loop

Pillar 5: **a single light source, and write out the optical result it leaves on every part.** Don't stop at "soft window light"; derive the concrete lit planes and soft shadows it produces on forehead, nose bridge, near cheek, under the chin, side of neck, collarbone.

- **Space-fixed light patch （空间固定光斑）:** if window light throws a diagonal bright region across neck/collarbone/chest in the first frame, state explicitly: **the light patch is fixed in its original spatial position; as she breathes and micro-turns it deforms slightly on the skin with the body's rise and fall, and does not move with the person** （光斑固定在原空间位置，人物呼吸与微转时它在皮肤上随身体起伏轻微变形，不跟着人移动）. Worked-example wording: "窗光在颈部、锁骨和胸口投出一块斜向的亮区，边缘柔和，这块光斑固定在原来的空间位置，人物呼吸和小幅转动时，它在皮肤上随身体的起伏轻微变形，不跟着人移动。" The matching negative is `光斑跟着人移动` ("light patch moves with the person") — already in the negative base, so no extra item needed for a space-fixed patch.
- **Catchlight loop （眼神光随动闭环）:** a small soft reflection of the main light/window in the eye (more obvious in the near eye), **moving slightly across the iris surface as the eyeball rotates, and continuously covered by the upper lid when the eye closes** （随眼球转动沿虹膜表面小幅移动，合眼时被上眼睑连续遮住）.
- **Turn lighting change:** when the head turns, the lit-side cheek and ear receive slightly more light; the bright line on the nose bridge moves with the turn. Exposure, light direction, and color temperature stay continuous and stable for the whole clip.
- **White balance / color locked to first frame**, with per-region color relations spelled out. Two given examples: "neutral slightly-warm daylight, skin white with a hint of warmth, lips a soft pink, background a cooler grey-green" （中性略暖的日光，皮肤白里透一点暖，嘴唇是柔和的粉，背景是偏冷的灰绿）; "cool overcast diffuse light, skin fair and cool-toned, scarf deep charcoal-grey knit" （偏冷的阴天散射光，皮肤白皙偏冷，围巾是深炭灰针织）.
- **Sharpness physics:** clarity near real portrait photography; **only during the few frames of the head turn is there slight motion softening; once stopped, lashes, hair strands, and fabric texture return to clear.**

### 4.8 Safe turn geometry

Use frame coordinates — "frame-left / frame-right" （画面左侧 / 画面右侧） — never "her left / her right," which is ambiguous.

| First-frame pose | Visible physical facts | Safe micro-turn | Risk direction |
|---|---|---|---|
| **Three-quarter profile, nose tip toward frame-left** | Frame-right cheek and ear nearer camera and more complete; frame-left is the far side | `left`: gaze drops to lower frame-left, head turns slightly further toward **frame-left**, chin tucks a little — the already-exposed frame-right cheek and ear show more completely, far eye narrowed slightly by the nose bridge, **zero unknown territory** | Never turn far toward frame-right — it flips out the unexposed frame-left half-face, which the model can only invent as a "default East Asian face" （默认东亚脸） |
| **Three-quarter profile, nose tip toward frame-right** | Frame-left cheek/ear nearer and more complete | `right`: mirror of the above | Never turn far toward frame-left |
| **Near-frontal** | Both cheeks and eyes roughly symmetrically visible | `subtle`: prefer the side with **more even lighting or less hair occlusion**, extreme micro-deflection of about **3°–5°**, or a slight chin tuck | Avoid turning into a full profile exposing unknown side contour and ear shape; relax only if performance requires |

Default: end by slowly returning to roughly the first frame's angle and position; rotation stays within the first frame's visible range. Large turns for performance are allowed with added anti-drift negatives.

### 4.9 Skin: preserve, don't invent

Pillar 6. AI faces look fake mostly because they are **too clean and too uniform** (wax-figure smoothing). But copying another prompt's "fine dense pores, peach fuzz, small mole at the mouth corner" is equally destructive if this first frame's skin is fine-textured or has no such mole. Correct formulation, quoted:

> `保留首帧的皮肤质感和细小肌理，不额外添加首帧没有的粗毛孔、斑点或痣`
> "Preserve the first frame's skin texture and fine grain; do not additionally add coarse pores, spots, or moles that the first frame does not have."

A mole that really exists gets its position, size, and darkness locked unchanged.

### 4.10 Secondary micro-life and the zero-invention rule

Pillar 7: in the 1–2 seconds where the face is nearly still, the frame is carried by **really-existing secondary micro-motion** — otherwise those seconds are just "a photograph that blinks." Candidates: backlit flyaways drifting very lightly; hair strands at the face sliding and kinking; a thin earring swaying slightly with highlight change; collarbone and neckline rising/falling with very light breathing; satin sheen flowing slowly.

**Zero-invention principle （零编造原则）:** select only **2–4 items that genuinely exist in the first frame** for the "hair, breathing, amplitude" part and the performance timeline; never invent from nothing. README's formulation: every item written is something really in your photo — no earring in the photo, no earring in prompt or negatives. Selection table (first-frame element → writable secondary motion):

| Visible in first frame | Writable physical secondary motion |
|---|---|
| Long hair / strands falling at the face | Roots move with the head; tips slide half a beat late across cheek/shoulder, with a little inertia after stopping; where a strand touches nostril/cheek it forms a fine kink, recovering a more open arc once off the skin |
| Backlit fine flyaways | Flyaways at the frame edge drift extremely lightly in the air; some strands nearly merge into the dark background and only show clearly when they enter in front of bright skin |
| Short hair / ear-hugging short hair | A few tips around ears and nape sway extremely lightly with the micro-turn, slight residual after settling; never the whole head of hair swinging in wind |
| Thin hoop / drop earrings | Slight sway and metal-highlight change with the turn; residual gradually dies after the head stops |
| Hairpin / pendant hair ornament | Pin body stays firm moving with the head as a whole; dangling beads/tassels sway extremely slightly half a beat late |
| Satin/silk camisole and neckline | Thin strap stays in place on the shoulder; sheen of the draped neckline folds flows slowly with very light breathing |
| Sweater / scarf / knit collar | Neckline rises/falls almost imperceptibly with very light breathing; knit texture and surface snow/fuzz positions stable, no drift |
| Visible neck and collarbone | Breathing suppressed until visible only in collarbone, neck-side tendon line, and neckline micro-rise; a tendon line shows slightly on the neck side during the turn |
| Snow / outdoor breeze environment | Only if the first frame already has falling snow: keep an extremely sparse, slow micro-drift; never add snow or strong wind that isn't there |

Breathing amplitude is performance-dependent: suppressed to collarbone/neck-side/neckline for restraint; more visible for agitation. In the worked example: "呼吸压到只能从锁骨、颈侧和缎面领口的起伏看出一点" — "breathing pressed down until it can be seen only slightly in the rise and fall of collarbone, neck side, and satin neckline."

### 4.11 Performance amplitude vs face-drift risk (pillar 1)

Balance by the work's needs: fixed camera (holding first-frame distance/height/perspective) suits static close-ups; push/pull/pan/tilt suit dramatic shots. Lip movement, expression, finger action written per dialogue and emotion; **large mouth movement and fingers are face-drift hotspots** — control with first-frame locking and negatives when needed rather than banning. Background can be busy or simple per first frame and need.

### 4.12 Negatives close the loop with the body (pillar 8)

Negatives name real, specific glitches one by one — never generic "low quality, blurry." **Whatever the body requires to be locked, the negatives forbid from failing; whatever the first frame doesn't have, the negatives delete in sync.** Full list and dynamic method in §8.

## 5. First-frame inspection workflow (Mode A/B, step 1)

Before writing anything, view the user's image and output a brief **first-frame inspection** （首帧体检）, inventorying internally:

1. **Image purity check:** phone status bar, platform buttons, like bar, small avatar (= **a second face in frame**, severe interference), play button occluding features, black bars, text watermark. If present, **first remind the user to crop clean**, with a crop-ratio suggestion (default 9:16 vertical, or follow the original).
2. **Generation-mode reminder:** Mode A/B uses **first-frame mode** (`first_last_frame`, 1 image). If the target platform only has reference mode, first use i2i to make a clean target-aspect image confirmed to look like the person, then use that as first frame.
3. **Safe-turn geometry determination** (frame-left/frame-right coordinates): nose tip toward frame-left → safe turn `left`, never a big turn toward frame-right; nose tip toward frame-right → `right`; near-frontal → `subtle`, only 3°–5° micro-offset. Reason: the model can only invent the unexposed half-face and degrades to a "default face."
4. **Real physical asset inventory** (write only what the image has):
- **Shot size and composition:** half-body / bust / close-up; face region position; visible range of neck, shoulders, collarbones.
- **Hairstyle and strands:** hair color, length, parting, fall direction, backlit flyaways or not.
- **Real visible marks:** mole relative position; earring/hairpin/necklace/glasses material, shape, position; neckline material and color. **Default: no feature-beautifying or morphology adjectives.**
- **Skin and lip state:** write per the first frame's real skin; the preserve-don't-invent sentence (§4.9).
- **Single light source and background:** main light direction, warm/cool temperature, lit/shadow sides of face and neck, space-fixed light patch, background material and brightness gradient.

Then: step 2 derive the frame-aligned irregular timeline (§4.3–4.4); step 3 write body + dynamic negatives per the 7-part skeleton (§6, §8); step 4 pre-delivery self-check (§9.2). Final Mode A/B output format: (1) first-frame inspection and generation advice, 3–5 lines; (2) body prompt as a single copyable `text` code block; (3) anti-face-swap negatives customized to the first frame, single `text` code block.

## 6. The 7-part prompt skeleton in full (Mode A)

Body = 7 parts + standalone negatives. **Each part heading on its own line, blank line between parts**, for direct copy-paste into Muse / Jimeng / Seedance / Kling etc. Parts may be added/removed/merged as needed; performance first.

### Part 1 — Master-control opening paragraph (no heading)

Opening lock, template quoted:

> `以首帧图为第一帧，生成一条时长为 {时长} 秒的真人质感视频。{画幅}，{fps} fps，共 {总帧数} 帧，画幅以 {基准分辨率} 为基准。{镜头方式，如：一镜到底，固定机位}，拍摄首帧中这位{仅含发型与衣着等非五官识别标签}的{景别}。全片人物就是首帧里的同一个人，脸、发型、{真实可见配饰}、衣服和背景都从首帧延续。`
>
> "Using the first-frame image as the first frame, generate a real-person-texture video of {duration} seconds. {aspect}, {fps} fps, {total frames} frames in all, framed on a {base resolution} basis. {camera method, e.g. one continuous take, fixed camera}, filming this {shot size} of the person in the first frame, {identifying label containing only hairstyle/clothing and other non-feature tags}. Throughout, the person is the same person as in the first frame; face, hairstyle, {really visible accessories}, clothes, and background all continue from the first frame."

Immediately follow with **2–3 sentences summarizing the whole action arc**, per performance need (e.g. opening posture → gaze moves first → head micro-turns toward the visible side → gaze lowered / slow eye-close → gaze lifts back → head returns to opening angle → ending cut). Lip movement and expression per dialogue/emotion; amplitude per the work.

### Part 2 — `开场构图与镜头` (Opening composition and camera)

- ¶1: composition follows the first frame entirely — person's region in frame, orientation, nose-tip direction, near-eye/far-eye relation, visible ear/accessories/neck-shoulders/collar positions. If proportions can be reasonably estimated, write "about X% horizontally, Y% vertically"; if unsure, use clear relative spatial description; **never copy another image's coordinates**.
- ¶2: camera method per performance (fixed camera: state no push/pull, no pan) + the face's natural offset within the frame during the turn (name the change at the "deepest micro-turn moment" and the "return to first-frame angle moment") + focal-plane position and frame-edge softness.
- ¶3: background follows the first frame (material, color, brightness gradient, objects/dividing lines or none); declare the background holds the same position and perspective throughout, changing only in what the person's occlusion reveals/hides.

### Part 3 — `人物面貌与近摄细节` (Appearance and close-up detail)

- ¶1: the **identity-lock sentence** (§4.6), followed only by marks really visible in this first frame (parting and strand-fall direction, neutral brow/eye baseline, real mole's fixed position and in/out-of-light behavior). **Zero feature-beautifying adjectives.**
- ¶2: skin texture (preserve sentence) + lip state per performance (static shot: naturally lightly closed; with dialogue: articulation, opening/closing amplitude).
- ¶3: **anatomical blink mechanism** (§4.5 in full: upper-lid-led, lower lid slight meeting, fold flattening/re-folding, first-instant lower-iris reveal, shallow-blink slit with pupil color, slow-close lash line and eyeball bulge under lid, both eyes one target).
- ¶4: neck/collarbone/clothing material and neckline drape-sheen detail (visible parts only).

### Part 4 — `光、色彩与清晰度` (Light, color, and sharpness)

- ¶1: the one main light's direction and quality + lit/shadow distribution over face/chin/neck + space-fixed light-patch behavior (if present in first frame) + catchlight moving slightly with eyeball rotation and covered by upper lid on closure + near-side light slightly increasing and nose-bridge bright line moving during the turn.
- ¶2: white balance and per-region color relations (skin, lips, clothing, background) + exposure/light-direction/color-temperature continuous and stable + real portrait-photography sharpness (slight motion softening only in the turn's few frames; lashes, strands, fabric texture clear again once stopped).

### Part 5 — `头发、呼吸与动作幅度` (Hair, breathing, and action amplitude)

- ¶1: secondary micro-motion decomposed **only from really-existing first-frame elements** (backlit flyaways, face-side long hair lag and inertia, earring/ornament micro-sway, fabric sheen flow, strap/collar staying in place) — pick 2–4 per §4.10.
- ¶2: breathing amplitude per performance (restrained: pressed to collarbone/neck-side/neckline; agitated: more visible) + restate the lag chain (gaze gives direction first, head follows, hair tips and accessories last) + lip movement and expression per dialogue/emotion.

### Part 6 — `逐秒表演` (Second-by-second performance)

- Expand strictly along the derived segments and precise integer-frame time points, as fluent, restrained, all-physical-fact paragraphs.
- Segment heading format: `{起}-{止} 秒 | {本段动作主线}` — "{start}–{end} s | {this segment's action through-line}", e.g. `1.54-2.58 秒 | 视线垂向画面左下方` ("1.54–2.58 s | gaze drops to lower frame-left").
- **The final (closing) segment heading should echo the opening posture to form a closed loop** — if the opening segment is called "side-eye looking at camera," the closing segment is also called "side-eye looking at camera."
- Use as performance needs: opening micro-breath, short blink, shallow blink, slow close, lag chain, residual settling after head stops. Ending style is free choice (mid-blink-recovery cut is one option, not mandatory).

### Part 7 — `连续性` (Continuity, closing part)

One short paragraph stating the whole-clip continuity contract, item by item: segment ends join into one continuous motion; **each blink's speed and dwell differ**; lag chain (gaze first, head next, hair tips and earring last); the person is the first frame's person throughout (face shape, features, mole, hairstyle, accessories consistent); light obeys the one source and the light patch is fixed in its original spatial position; camera movement coherent front to back, real-time speed; lip movement and expression coherent per performance.

### Part 8 — `负面提示词` (Negative prompt)

From the fixed anti-collapse base, dynamically added/removed strictly per the first frame's actual elements (§8).

## 7. The worked example (9.00 s @ 24 fps) — structure and key numbers

Source: the original article's third test, "grey-green wall, side-shoulder portrait," reproduced verbatim in the repo (0.00–9.00 s, continuity, and negatives all original text). The repo flags that its "mouth closed throughout, fixed camera, very small motion" are that one clip's settings, for format/physics reference only; duration, camera, lip movement, expression always follow the current need.

Skeleton instantiation highlights:

- **Master control:** "以首帧图为第一帧，生成一条时长严格为 9.00 秒的真人质感视频。9:16 竖屏，24 fps，共 216 帧，画幅以 720 × 1280 为基准。一镜到底，固定机位，拍摄首帧中这位黑色长直发、穿米白色缎面吊带的年轻女性的胸像特写。" — strictly 9.00 s, 9:16, 24 fps, 216 frames, 720×1280 basis, one take, fixed camera, bust close-up of "this young woman with black long straight hair wearing an off-white satin camisole" (non-feature label). Arc in three sentences; ends "动作很小，转动角度不超过首帧可见的范围，全程闭口" (motion very small, rotation within first-frame visible range, mouth closed throughout).
- **Composition with coordinates:** face upper-frame, left of center, three-quarter, nose tip toward frame-left, head tilted toward frame-left; near iris ≈ 50% horizontal / 25% vertical, far iris ≈ 26% / 29%, nose tip ≈ 38% / 36%, lip center ≈ 43% / 43%, chin ≈ 53% height; ear and small gold thin hoop earring at ≈ 84% / 36% frame-right; long neck running diagonally to lower frame-right, collarbone and one shoulder low in frame, thin strap, satin draped neckline at bottom edge. Camera fixed, no push/pull/pan, holding first-frame distance/height/perspective; at ≈4.17 s deepest turn toward frame-left with chin tucked, nose tip shifts slightly frame-left, frame-right cheek/ear/earring more complete, far eye narrowed more by nose bridge; at ≈7.88 s face back to first-frame angle/position. Focus on eyes and near cheek; face, neck, collarbone clear; backlit flyaway edge at far frame-left slightly soft. Background: one low-contrast grey-green wall, slightly brighter upper frame-right, darker left and below, no objects, no dividing line; same position/perspective throughout, changing only by occlusion.
- **Appearance:** identity-lock sentence; black long straight hair parted at top, front strands falling along frame-left cheek covering part of far cheek/jaw, most hair falling behind the shoulder on frame-left, some behind the frame-right ear; brows dark, straight, natural, tails slightly fainter; eyes dark brown, inner-double fold, side-glancing at camera; small dark mole on near cheek below-outside the eye, fixed, moving in/out of light with the cheek, size/darkness unchanged, "other small moles per the first frame." Skin fair, preserve sentence; lips natural pink with moist sheen, small highlight at lower-lip center, lightly closed, shape held, only extremely slight tightening/loosening with breath. Blink anatomy paragraph (§4.5). Long neck, tendon line showing slightly on turn, clear collarbone hollow; off-white satin camisole, thin strap on shoulder, soft draped-fold neckline, sheen flowing along folds.
- **Light:** one source, a window upper frame-right, natural daylight, soft but directional; even facial light, gentle lit planes on forehead/nose bridge/near cheek, soft shadow under chin and frame-left of neck; diagonal soft-edged bright patch on neck/collarbone/chest fixed in space, deforming slightly with body rise/fall, not moving with her; small soft window reflection in the eyes moving slightly with eyeball rotation, covered by upper lid on closure; turning frame-left, near cheek and ear take slightly more light, nose-bridge bright line moves. Neutral slightly-warm white balance; skin white-with-warmth, lips soft pink, satin warm off-white, background cool grey-green; exposure/direction/temperature stable; portrait-photography sharpness, slight motion softening only in turn frames.
- **Hair/breathing:** backlit flyaways at frame-left edge drifting extremely lightly; front long strands root-following head, tips sliding half a beat late on cheek/shoulder with inertia after stopping; thin hoop earring slight sway and highlight change; satin neckline sheen flowing slowly with breath, strap staying in place. Breathing pressed to collarbone/neck-side/neckline. Lag chain restated. Lips make no expression change.
- **Performance timeline (segments and frame-aligned beats):**
- `0.00-1.54 秒 | 侧眼看着镜头` (side-eye at camera): starts from first frame, head tilted, side-eye at camera, relaxed opening, calm; ≈0.88 s flyaways drift slightly, collarbone breath rise, satin sheen flows, rest still.
- `1.54-2.58 秒 | 视线垂向画面左下方` (gaze drops lower frame-left): ≈1.54 s eyeballs start moving lower-left, head not yet moving; ≈1.62 s incidental short blink, upper lid descends, 1.67 s closed, lashes pressed to a line, 1.83 s back to original opening with gaze already dropped; ≈1.83 s gaze settles with fine adjustment, upper lid slightly lower than opening, more lid and lash visible.
- `2.58-4.17 秒 | 头向画面左侧微转、下巴略收` (head micro-turns frame-left, chin tucks): ≈2.58 s gaze moves a little further lower-left; ≈2.79 s head starts following, slow micro-turn frame-left, chin tucking slightly toward shoulder, soft start, neck tendon line appears; ≈3.04 s front hair slides half a beat late, earring sways lightly; ≈3.58 s shallow blink, 3.67 s narrowed to a slit with pupil color visible, 3.92 s gradually opening from low position; ≈4.00 s head decelerates to stop, small angle, frame-right ear and near cheek more complete, mole still in place.
- `4.17-6.12 秒 | 在低垂的视线里慢慢闭眼` (slow eye-close within lowered gaze): holds lowered gaze and micro-turn; ≈4.50 s hair-tip and earring residual settles; ≈4.92 s upper lid gradually presses down, 5.12 s both eyes closed, lashes a fine line, held to 5.38 s; ≈5.17 s during closure only breath moves collarbone/neckline, flyaways drift slowly; ≈5.38 s upper lid leaves lower lid, fine slit and small lower iris first, ≈5.54 s back to lowered natural opening.
- `6.12-7.88 秒 | 眼神先抬回镜头，头随后回到开场角度` (gaze lifts to camera first, head returns after): ≈6.12 s eyeballs lift from lower-left toward camera, head still; ≈6.29 s short blink, 6.33 s closed, 6.54 s back to opening with gaze already on camera; ≈6.38 s head starts turning back, chin to original height, soft start; ≈6.67 s front hair and earring swing back half a beat late; ≈7.67 s head stops, face back to first-frame angle/position.
- `7.88-9.00 秒 | 侧眼看着镜头` (side-eye at camera — heading echoes opening): back to opening posture; ≈8.08 s hair/earring residual settles; ≈8.25 s only breath and extremely slow flyaway drift; ≈8.88 s upper lid descends again, 8.92 s closed, **video ends at 9.00 s mid-recovery of that blink**.
- Blink intervals in this example: closures at 1.67, 3.67 (shallow), 5.12 (slow), 6.33, 8.92 — irregular spacing, three blink types mixed.
- **Continuity:** segments join in one motion; each blink's speed/dwell differs; gaze → head → hair tips/earring; same person, face/features/mole/hairstyle/earring/strap consistent; light changes on eyes/nose bridge/neck/collarbone obey the one upper-frame-right window, collarbone patch fixed in space; camera locked throughout, real-time speed; mouth closed throughout.
- **Negatives:** the base list (§8) plus this frame's additions （吊带滑落， 吊带位置改变， 缎面变成哑光 — strap slips, strap position changes, satin turns matte) and — note — the historical example also contains mouth/expression bans （夸张表情，张嘴讲话，露齿，撅嘴，口型循环，嘴角抖动） which the current methodology explicitly **removed** from the base because they prohibit dialogue and emotional performance (§8.2). The example is a historical record; the current rule overrides it.

## 8. Dynamic negative list: method and actual items

### 8.1 Method

- Negatives **name real glitches one by one**; generic "low quality, blurry" （低画质、模糊） is useless and not written.
- **Closed loop with the body:** whatever the body locks, negatives forbid failing; whatever the first frame lacks, negatives delete in sync.
- **Dynamic trimming per first frame:** start from the anti-collapse base; no earring in frame → delete "earring disappears/deforms"; hairpin present → add "hairpin disappears/deforms"; no visible mole → delete "mole relocates/disappears," keep "new mole appears."
- The base is a **suggested base to add/remove per first frame and performance need, not mandatory** （建议底座…不是必选）.
- Roughly **~50 items** after trimming (README).

### 8.2 The base list, quoted in full (Chinese, with English gloss)

```text
换脸，脸部重绘，五官漂移，脸型变宽变圆，下颌变方，鼻子变大，鼻梁变塌，眼睛变小，眼型改变，眉毛变粗，痣换位，痣消失，新增痣，发型改变，发际线漂移，耳环消失，耳环变形，衣服颜色改变，异色瞳，虹膜贴图跳动，斗鸡眼，双眼朝向分离，眼睑闭合时虹膜浮在表面，瞬间开闭眼，频繁机械眨眼，脖子拉长，肩膀错位，蜡像皮肤，重度美颜磨皮，浮动毛孔，新增粗毛孔，肤色闪烁，发丝穿过皮肤或眼睛，整片头发随风甩动，光斑跟着人移动，光源换边，曝光跳动，强光斑，硬阴影，暖橙滤镜，背景平移，背景出现物件，虚化跳变，焦点抽动，突然推拉，手持晃动，转场，慢动作，叠影，边框，水印，字幕，贴纸，新人物，新道具
```

Gloss in order: face-swap; face redrawn; feature drift; face shape widening/rounding; jaw squaring; nose enlarging; nose bridge collapsing; eyes shrinking; eye shape changing; brows thickening; mole relocating; mole disappearing; new mole appearing; hairstyle changing; hairline drift; earring disappearing; earring deforming; clothing color changing; heterochromia (mismatched iris colors); iris texture/sticker jumping; cross-eyes; the two eyes' directions separating; **iris floating on the surface when lids close**; instantaneous eye open/close; frequent mechanical blinking; neck lengthening; shoulders misaligning; wax-figure skin; heavy beauty-filter smoothing; floating pores; new coarse pores appearing; skin-tone flicker; hair strands passing through skin or eyes; whole head of hair swinging in wind; **light patch moving with the person**; light source switching sides; exposure jumping; harsh light patch; hard shadows; warm-orange filter; background panning/translating; objects appearing in background; bokeh jumping; focus pumping （焦点抽动）; sudden push/pull zoom; handheld shake; transition; slow motion; ghosting/double image; border/frame; watermark; subtitles; stickers; new person; new prop.

**Explicitly removed from the base:** `张嘴讲话、露齿、撅嘴、口型循环、嘴角抖动、夸张表情` (mouth opening to speak, teeth showing, pouting, lip-sync looping, mouth-corner jitter, exaggerated expression) — because these prohibit dialogue and emotional performance. Instead:
- When performance needs dialogue/expression, negatives name **lip-sync glitches**, e.g. `口型与台词不同步，嘴型僵硬，牙齿穿出嘴唇，下颌错位` (lip movement out of sync with dialogue; stiff mouth shape; teeth piercing through lips; jaw misalignment) — rather than banning mouth-opening.
- When performance needs restrained expression (e.g. "must not break down herself"), write the restraint as **positive description**; don't stuff `夸张表情` (exaggerated expression) into negatives as a blanket ban.

### 8.3 Dynamic add/remove table (per real first-frame elements)

- No visible mole → delete `痣换位，痣消失` (mole relocates, mole disappears); keep only `新增痣` (new mole)
- Bangs/fringe or a clear parting present → add `刘海换边` (bangs switch sides)
- Earrings present → base already contains `耳环消失，耳环变形`; keep
- Hairpin / buyao （步摇， dangling hair ornament) / hair clip present → add `发簪消失，发簪变形` (hairpin disappears/deforms) or `发夹消失，发夹变形` (clip version)
- Glasses present → add `眼镜变形，镜片反光乱跳` (glasses deform; lens reflections jumping randomly)
- Necklace / camisole strap / scarf → respectively add `项链消失` (necklace disappears); strap/thin shoulder strap → `吊带滑落，吊带位置改变` (strap slips down; strap position changes); scarf → `围巾变形` (scarf deforms)
- Satin/silk material present → add `缎面变成哑光` (satin turns matte)
- Huadian （花钿， forehead floral ornament) / face paint or appliqué present → add `花钿消失，花钿变形` (huadian disappears/deforms)
- Note: base already contains `光斑跟着人移动` and `强光斑`, so a space-fixed light patch needs no extra item

Mode C writes **no negative section at all** (§3.1, §10.1).

## 9. Mode B: viral-prompt "surgery" rewrite

Input: user's own portrait + someone else's viral long prompt. Operation: **keep how it moves, excise what it looks like** （保留怎么动、删掉长什么样 / 保留运动、切除长相）, item by item:

1. **Keep** everything about "how it moves" (subject to the user's performance needs):
- irregular blink time points and types (short / shallow / slow-close)
- lag chain (gaze first → head → hair/accessories last → residual settling)
- anatomical blink description
- catchlight following the eyeball and lid-occlusion physics under the light source
- hair/accessory lag and inertia, breathing micro-rise/fall
- camera, lip movement, expression, ending style written per target performance (the original's "mouth closed / fixed camera / cut mid-blink" are historical reference, not mandatory)
2. **Completely excise** everything about "what it looks like":
- the other person's feature descriptions (e.g. "rounded nose tip," "thick brow body," "lower lip slightly full")
- the other person's measured composition coordinates (e.g. "near iris at 15% / 24%")
- the other person's moles, pores, peach-fuzz descriptions
- the other person's camera-distance words (e.g. "phone pressed to face")
- the other person's light direction, color temperature, background description
3. **Replace with the current first frame's real assets:**
- features uniformly replaced by the identity-lock sentence, no feature adjectives added
- only marks really visible in the current frame (parting, real mole relative position, accessories, clothing material/color)
- light source, background, composition, camera distance all rewritten from the current frame
4. **Rewrite the safe turn:** determine current frame's nose-tip direction and exposed half-side first; if the original prompt's turn direction is opposite to the current frame, **mirror it immediately** to small turns only toward the exposed / nose-tip side, ending back at first-frame angle.
5. **Handle the mouth and upgrade negatives:**
- mouth action kept or rewritten per target performance: dialogue → articulation and lip amplitude spelled out; emotion → lips tightening/loosening etc. **Forcing "mouth closed" on the user is wrong.**
- keep the original glitch negatives, complete the anti-face-swap base, precisely add/remove per current frame's real elements; **no mouth-opening/expression bans in negatives**.
6. **Keep the original prompt's segmented structure**, each heading on its own line, output the complete copyable version directly.

### 9.1 Mode A/B pre-delivery self-check (7 items)

1. **Feature adjectives:** avoided face-reshaping words like melon-seed face / high nose bridge / almond eyes?
2. **Safe turn:** follows nose-tip direction, no "her left/right" ambiguity?
3. **No invention:** mole, earring, hairpin, backlit flyaways, light patch — do they really exist in the first frame?
4. **Integer-frame and irregular:** time points on integer frames? Blink intervals varied? Short + shallow + slow-close present?
5. **Physical lag chain:** eyes first → head follows → hair tips/accessories last → residual settling?
6. **Performance/consumption balance:** lip movement, expression, finger amplitude fit the need?
7. **Ready to use as-is:** copyable body code block and negatives code block output?


## 10. Mode C: multi-shot story mode （分镜短片， 文 → 资 → 视 → 剪）

Pipeline: **Script （文） → Assets （资） → Video （视） → Edit （剪）**, then finished-film self-check.

```text
Story / outline
① 文 Script — each episode 15 s; shots begin with △; dialogue with emotion tags
② 资 Assets — character C01 (i2i, white background, face locked) · scene S01 (t2i, no people) · prop P01
assets reused across episodes: the only basis for no face/scene change across episodes
③ 视 Storyboard prompt (arc + timeline + verbatim dialogue + sound prose)
one generation = one video containing multiple shot segments; m2v with asset images attached
④ 剪 Edit — frame-extraction relay / extend video / repair defective shots
⑤ Finished-film check — extract 5 frames for consistency · shot-size change · key props · per-segment RMS for audio
```

### 10.1 Iron rules of Mode C

1. **The prompt is a story for a smart video AI, not a checklist.** Arc, axis, causality, continuity, camera movement are internal craft dissolved into sentences; never terminology labels pasted into the body. Banned label examples: `镜头一` (Shot One), `机位理由` (camera-position rationale), `发力→接触→受力反馈→余韵` (force → contact → reaction feedback → afterglow), `负空间声明` (negative-space declaration), `遵守180度轴线` (obey the 180-degree axis). The more concise, the fewer mistakes the AI makes. Construction-checklist counterexamples that get judged "stiff, stupid, clumsy": percentage coordinates, "composition follows the first frame entirely," a standalone negative section, a standalone section.
2. **Dialogue red line** (§12).
3. **Purity:** only the pure prompt body goes to the model (beginning `生成一段…`, "Generate a …"). Title, configuration, arc, dialogue table, check records, reference-image list, `---` separators are never fed in. Body saved separately as `E0X_prompt.txt`; whatever `cat` shows is what gets pushed. Reference images go via CLI `--ref res:<id>`, not written into the body. (The CLI supports inline `{{res:<resourceId>}}` references in the body, but the skill says don't: the "people and space" paragraph lets the model match references itself; inline markers only add parsing burden. Reference order also doesn't matter — scene image after character image is fine.)
4. **Consistency from reference images, not text prohibitions.** Don't write "consistent throughout / no face-swap / no axis-crossing" （全程一致 / 禁止换脸 / 禁止越轴）; no standalone section. A concrete cross-shot state that must persist (e.g. "the chalk is now broken" — 粉笔此刻已断） is written into the timeline segment it belongs to.
5. **Each piece of information written once.** Any label, repetition, or empty adjective ("cinematic-grade / premium feel / atmosphere maxed out" — 电影级 / 高级感 / 氛围感拉满） where deleting it makes things clearer, gets deleted.

### 10.2 Asset method (character / scene / prop)

**Character assets (C01, optionally C01b face close-up to prevent drift on push-ins):**
- **Must be derived by i2i from the target photo**; never t2i-regenerate a face. The face in the reference must be preserved untouched — any "optimization" is drift. Not regenerating a face is the key anti-drift move: i2i strips the person from the original background onto white, face intact.
- Spec: **pure white background, full body facing camera, neutral expression, holding nothing, real human proportions**, with skin/hair/fabric **imperfection** details spelled out.
- If the source is only half-body/close-up, i2i output follows the source shot size; state "pure-white-background bust" in the prompt and preserve identifying features (hair bun, accessories, neckline).

**Scene assets (S01, S01b):**
- **Must be t2i and contain no people.** Once a person is in the scene image, m2v takes that person as the frame's subject and character identity is ruined.
- Spec: **no people**; one each of front / reverse / side wide shot; ground material, light direction, background layering, and the concrete spot where a person can lie or lean, all spelled out.

**Prop assets (P01, P02):** pure white background, shown alone, to raise prop-shape fidelity (round fan, wine cup, hairpin, etc.).

**Asset iron rules:**

| Rule | Consequence of breaking |
|---|---|
| **One image, one job** | One image trying to lock face and scene → character's background contaminates later scenes |
| **Scene image must have no people** | Person present → that person becomes the subject, identity chaos |
| **Character must be i2i** | t2i-regenerated face = face-swap |
| **Assets must be reused across episodes** | Regenerating assets per episode = new face and scene every episode |

### 10.3 One-generation-many-shots argument

- Multiple independent clips have **no cross-shot constraint at all**, even sharing one reference image. Scene fracture, posture jumps, prop changes, and ambient-audio jumps at joins are the predictable result (§2.4 post-mortem).
- **Generate once, one video containing multiple shot segments inside it** — physically incapable of having seams. The storyboard is an editing concept, not a generation unit.
- **Cost does not argue for splitting:** cost follows **total duration only**; how many segments you cut into does not affect price. "Splitting saves money" is a false reason and must not be used as a decision argument. (Measured: 480p ≈ 7 credits/s; 5 s = 35, 15 s = 105, 30 s = 210.)
- For multi-episode continuity: episode 2 onward can use **last-frame description + `将@视频1延长15s`** ("extend @video1 by 15 s") with the previous episode uploaded; the same asset set is reused across all episodes. Editing stage also covers frame-extraction relay and repairing defective shots; if independent clips must be concatenated, audio needs crossfading at joins or ambient sound jumps.

### 10.4 Script format （文）

- Each episode **15 seconds**.
- Shots begin with `△ `; dialogue written `角色名（情绪）：台词` — "CharacterName (emotion): line".
- Scene breakdown under the episode number: `1-1 日/夜 内/外 场景名` (episode-scene, day/night, interior/exterior, scene name), listing props and appearing characters.
- **Arc established in one sentence:** from… to… finally… Every segment of the episode serves only it.
- First episode needs a "golden three seconds"; overall structure: conflict front-loaded + emotional tug + staged face-slapping reversal + hook ending. (Short-drama formula as stated.)

### 10.5 Storyboard prompt structure and template （视）

Structure: **one shot size per segment, one to two actions per segment, adjacent segments must change shot size** (§13). A 15 s single generation runs about **4–5 segments**.

Template, quoted (SKILL.md version; storyboard-protocol version is near-identical, with the overall-image line expanded and segment boundaries 00–03/03–06/06–09/11–15):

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

[一整段散文，不是音效清单也不需要精确到秒。……（见 §11）]
无旁白、无字幕、无水印。
```

Translation of slots:
- Line 1: "Generate a 15-second [genre] short, [aspect], [real-person live-action texture], [photographic feel]."
- Line 2 (arc): "The story revolves around [protagonist and predicament]: from [starting point], to [turning action], [key event], finally [landing point]."
- Line 3 (overall image): "[low-saturation color name], [color name], [light-position texture]; [skin and material detail]; [grain/highlights/motion blur]." Protocol version spells the last slot: `细腻胶片颗粒，克制的柔和高光，自然运动模糊，近景轻微手持呼吸感` — "fine film grain, restrained soft highlights, natural motion blur, slight handheld breathing feel in close shots."
- **People and space** paragraph: "[Character A appearance/age/costume/skin-and-hair], at frame [left/right], facing [right/left]; [Character B likewise], [distance between them and what sits between]; no other people or obstacles between them. The camera stays on the same side of this relationship line throughout. [Through-line item: the same prop / a shaft of light always on one side, one passing sentence.]" Protocol version adds "对视时视线衔接" (eyelines connect when they look at each other) and gives distance example "约三米" (about three meters) with a desk between. Blocking, distance, facing, and empty space are stated in plain words — the axis is honored in the writing, never named.
- ****: per segment, fluent short sentences: how the character moves, how expression changes, how the action completes, **with contact and pauses**; no camera/causality labels. **Each segment after the first opens with one sentence carrying over the previous segment's ending state**, then the new picture. One to two actions per segment. Dialogue verbatim at the moment of speaking (§12). Closing segment: how the camera moves and what picture it finally stops on, in one or two sentences — **never fobbed off with "cut to empty shot"** （切空镜）.
- ****: one prose paragraph (§11), ending with the lip-sync declaration and `无旁白、无字幕、无水印。` — "No narration, no subtitles, no watermark."

File outputs: `E0X_prompt.txt` = pure body fed to the model; `E0X_分镜提示词.md` = archive version for humans (document header with arc, dialogue table, check record, last-frame description).

## 11. Sound-as-prose method （声音散文）

"The section most easily written dead." Reference case (the "Feynman" series) sections read like prose following the picture, not an effects ledger. It does only three things; **beyond that, nothing is made precise.**

**① Sound hangs on the picture's physical events, not on "environment names."**
- Bad: 「风声和鸟鸣压成一层薄底，偶尔有脚步声」 — "wind and birdsong pressed into a thin base layer, occasional footsteps" (effects list; ambience unrelated to picture).
- Good: 「纸团砸地的闷响与粉笔落槽的脆响，紧跟着一声压着的叹息」 — "the dull thud of the paper ball hitting the floor and the crisp click of chalk dropping into its groove, followed closely by a suppressed sigh" (every sound corresponds to something that just happened on screen).
- Method: first list the physical contact points in the picture, then assign them sounds. This is the only place "correspondence" is required.

**② Sound swells and recedes with the picture; not one volume throughout.**
- Bad: whole segment "wind + scattered effects + score," same start to finish.
- Good (reference case): 「进入对话后，日午的安静退成薄薄一层底」 — "once the dialogue begins, the midday quiet recedes into a thin base layer"; dialogue ends, ambience rises back.
- Shape: opening foregrounds **near sounds** → during action **contact sounds hug the picture** → closing **distant sounds gradually open up, near sounds weaken**. SKILL.md phrasing: as she opens her mouth, ambience recedes to a thin base; when she stops speaking, ambience rises back.

**③ Pauses between lines have a concrete sound occupying them.**
- Reference: 「句间停顿里能听见远处课桌被碰动的一下轻响」 — "in the pause between sentences, a light knock of a distant desk being bumped can be heard." A pause is not blank; it is where sound lands. (SKILL.md example: a distant footstep.)

**Explicitly not made precise (precision makes it worse):**
- No "on which character of the line the breath breaks" — per-character control points make the model execute a construction instruction instead of performing.
- No "X seconds between two sounds" — sound density/rhythm is the model's judgment from the picture.
- No per-line score alignment ("when she says this line the music stops") — use reference instead: 「从她开口之前」("from before she opens her mouth"), 「中间停住」("stops in the middle"), 「末句落下才又响一下」("sounds once more only after the last line lands").
- No stacking effect entries — more and denser = more like an effects list = deader picture.

**Length/form:** four to six prose sentences, each a few dozen characters (per the Feynman five-episode reference); read aloud it should sound like human Chinese, not a technical document. **Layer order: dialogue first, score second, ambient action third** — written into sentences, not listed as a table.

**Score judged by genre (don't ask the user; never blanket no-score):**

| Film type | Score |
|---|---|
| Dialogue/performance-led realistic slice-of-life | extremely light piano touches, or none |
| Action/impact-led | usually none; let contact sounds and breathing form the rhythm |
| Emotional arc / long narrative | definite score, developing continuously across shots, not restarting at each cut |
| Ad / title sequence / beat-cut | definite beat and instrumentation; effects yield to key beats |

Specify instrument / entry moment / development with emotion / ending resolution / volume below dialogue. **Entry timing by reference** ("from the moment she first opens her mouth" — 从她第一次开口那一刻）, never by copying the dialogue text.

**Fixed ending:** `无旁白、无字幕、无水印。` (No narration, no subtitles, no watermark.) Plus the unified lip-sync declaration (§12).

## 12. Dialogue rules and speech-rate budgeting

**The red line (called a "blood case" 血案 — a lesson paid for):** Seedance natively generates voice and lip movement. Therefore:
- **Dialogue is written verbatim at the moment the character speaks** — inside the timeline segment, at the instant of opening the mouth: `他[语气]说："逐字台词"` ("He says [tone]: 'verbatim line'").
- The section uniformly declares (quoted): `对白均由本人同期开口说出、口型与台词同步、声线清晰可辨、不抢话` — "all dialogue is spoken on-camera by the person themselves, lip movement synchronized with the lines, voice clear and distinguishable, no talking over each other." SKILL.md short form: "同期声、口型同步、声线清晰" (sync sound, lip-sync, clear voice).
- **Dialogue is never copied a second time** (not in, not in a table fed to the model).
- **Writing only sound effects is forbidden** — it produces a completely mute film （成片全哑）. If there is dialogue, there must be "opens mouth and says" + the unified lip-sync declaration (anti-mute check).
- **Dialogue only in shot sizes where the mouth is visible** (close-up / medium / extreme close-up). Long shot, wide shot, back view: mouth invisible, so **don't put dialogue in that segment** — tighten the shot size or move the line; never write "mouth visible" to fight the wide shot. Reference distribution: in the Feynman 5 episodes every dialogue segment is close or medium; the sole wide closing (pull-back taking in the whole blackboard) has no dialogue.

**Speech-rate budgeting — the only number in the whole prompt that must be exact.** Sound, shot size, camera movement, score need no per-second precision; **but dialogue must be finishable** — unfinishable lines get swallowed characters, acceleration, or half the sentence swallowed outright.

- Poetry recitation / slow narration: estimate **3–3.5 characters per second** (Seedance measured baseline: **7 characters spoken in 1.98 s = 3.54 chars/s**).
- A 14-character poem line, with inhalation at the start and resonance at the end, actually needs **about 5–6 seconds**. Giving it 3 seconds is overload.
- Rough formula: **segment seconds ÷ 3.5 ≥ dialogue character count + 1** (1 second of trailing resonance reserved).
- If it doesn't fit, exactly three options: lengthen duration, split the segment, delete dialogue.
- Maxim: **宁可少念，不要念不完** — "Rather say less than fail to finish saying it."
- Budget **per segment**, not per film: every line must be finishable inside its own segment.

(Note: numbers are for Chinese characters at slow recitation pace; the repo gives no English words-per-second figure.)

## 13. Shot-size rhythm

- **One shot size per segment; one to two actions per segment.**
- **Adjacent segments must change shot size.** Given rhythm example: 近景→中景→近景→特写→后拉全景 (close → medium → close → extreme close-up → pull-back wide). SKILL.md check phrasing: medium → close → extreme close-up → close → pull-back in the measured test.
- A 15 s generation: about **4–5 segments**.
- Closing segment must have camera movement and stop on a stable picture; never "cut to empty shot."
- Multi-character eyelines must connect (kept in mind, not written into the body as terminology); camera stays one side of the relationship line, stated in plain words in "People and space."
- Dialogue placement constrains shot size (§12): speaking segments are close/medium/extreme-close-up only.

## 14. Platform / CLI measured facts (Seedance 2.5 Flash / Jimeng CLI)

All stated as measured on 2026-12-03 (Windows, `dreamina-canvas` CLI), not speculation; re-verify before use with `dreamina-canvas model list --type video --format json` (and `--type image`), `dreamina-canvas auth account --format json` for balance.

**Video modes:**

| mode | References | Semantics | Use |
|---|---|---|---|
| `t2v` | 0–4 | pure text-to-video | no reference material |
| `first_last_frame` | **1 or 2** (two variants) | 1 = composition pinned as first frame; 2 = first+last frame interpolation, order-sensitive | Mode A/B |
| **`m2v`** | **1–20** (image ≤10 / video ≤5 / audio ≤5) | multimodal reference: constrains only "who/what," composition free | **Mode C** |

Duration **4–30 s** (`--duration`); skill default **15 s**. Resolution **480p ≈ 7 credits/s**, **720p ≈ 19 credits/s**. References numbered in `--ref` order.

**Image model (Seedream 5.5):** `t2i` refs 0–14, `i2i` refs 1–10; `--resolution` 1.5K/2K/3K; prompt cap 5000 characters. Character assets i2i; scene assets t2i, no people. Image generation ≈4–6 credits each.

**Costs:** 480p video ≈7 credits/s (5 s=35, 15 s=105, 30 s=210). **Segment count does not affect cost; only total duration does.** `node quote` is the authoritative price source; never estimate.

**Material spec:** first-frame lightening — 2K PNG ≈4.8 MB, upload times out; convert to `1080×1920 JPEG(q88)` ≈240 KB: `magick <image> -resize 1080x1920 -quality 88 <output>.jpg`.

**Two must-know pitfalls:**
- `node run --credit-token` reusing an old token → `code=7 conflict`; **must call `confirm` again for a fresh token, then run**.
- Image generation must explicitly pass **`--count 1`** (CLI default generates **4 images, billed per image** — omitting it overcharges 3×; measured) and default `--resolution 1.5K` rather than 2K (2K PNG ≈4.8 MB times out on video-model upload; 1.5K balances clarity and size). (Note tension: the example asset commands in the CLI doc use `--resolution 2K` for C01/S01, and the measured test used 2K assets; the 1.5K advice is the general default.)

**Standard command sequence:** upload material as canvas resource (`resource upload --file … --project-id <PID> --name …`) → returns `data.resourceId`, referenced as `res:<resourceId>`; create image node (character: `--model seedream_5.5 --mode i2i --ratio 3:4 --count 1 --ref res:<source>`; scene: `--mode t2i --ratio 9:16 --count 1`); create video node (`--model seedance_2.5_flash --mode m2v --ratio 9:16 --resolution 480p --duration 15 --count 1 --ref res:<C01> --ref res:<S01> --prompt "$(cat E01_prompt.txt)"`); quote (`node quote` → `data.totalMaxCredits`) → report budget and wait for explicit user confirmation → confirm (`node confirm --credit-ceiling <total>` → `data.creditConfirmationToken`) → run (`node run --credit-token …`); wait (`operation wait <submitId> --timeout 8m --interval 12s`); download (`resource download <resourceId> -o output.mp4`); delete mistaken nodes (`node delete`). Other pitfalls: quote total differing from expectation (reference count/mode affect pricing — quote wins); `node find`/`node list` unavailable in some versions (use `node show --node-id`); `--dry-run` validates command shape at zero cost.

## 15. Iron rules (process; violation = rework)

Apply across modes; README's "general iron rules" plus SKILL.md's list:

1. **Quote first, wait for confirmation, then execute.** Any credit-consuming call (image, video, paid API): ① check balance ② compute with CLI `node quote` how much this batch costs and how many items ③ **report budget and count explicitly, wait for the user to reply "confirm / OK / continue"** ④ only then `confirm` + `run`. **"Having quoted" ≠ "having received confirmation."** Authorization is **project-level and cannot be inherited across projects** — last project's "no need to review each one" does not carry; a new project means asking again.
2. **Show the user the actual prompt being pushed before generating.** When the user says "I need a full check," deliver **the verbatim exported prompt text + actual reference-image list + actual bash invocation**, not a self-assessment summary. The user wants item-by-item verifiability.
3. **Deliver the finished film file itself**, not a frame-extraction collage in its place; wait for the user to watch and say "good/OK" before the next step. **If a problem is found, do not redo on your own** — explain the problem and redo plan, wait for confirmation. Credits are expensive; a redo is real money.
4. **Consistency from reference images, not text prohibitions** (Mode C form; §10.1.4).
5. **Dialogue red line** (§12).
6. **Dialogue length is the only thing to compute exactly** (§12).
7. **Watermarks ignored by default.** Platform behavior; prompts can't remove them. **Never sacrifice the picture to dodge a watermark** (e.g. forcing "darkened flower-branch shadow in the upper-left corner" into the prompt). Handle only if the user explicitly asks.

Mode C final output format: (1) plan explanation (what, why arranged this way, estimated cost, points awaiting user decision); (2) asset prompts, one `text` block each; (3) storyboard prompt archive `.md` (header: arc, dialogue table, check record, last-frame description — for humans); (4) storyboard prompt pure-body `.txt` (what `cat` shows is what gets pushed); (5) execution commands + quote (real `node quote` numbers), **run only after user confirmation**.

## 16. Verification method

### 16.1 Pre-generation write-check (Mode C; "review it as someone else's draft," fix in body and re-export `.txt` immediately)

- **Concision first pass:** read through; delete terminology labels the AI doesn't need, repetition, empty words, dialogue second copies. Finished product should read like a film novel, not a construction sheet.
- **Story and space-time:** ① arc stands in one sentence, segments serve it; ② **every line finishable in its own segment** (segment seconds ÷ 3.5 ≥ characters + 1), written once at the speaking moment; ③ blocking/distance/facing/empty space clear in plain words; ④ actions have contact and pauses, no teleporting; ⑤ prop states connect front to back, segment openings carry over the previous segment.
- **Camera:** ① one shot size per segment, one–two actions; ② adjacent segments change shot size; ③ multi-character eyelines connect (in mind, not in body); ④ closing has camera movement, stops on stable picture.
- **Sound:** ① one prose paragraph, not an effects list; ② hung on physical contact, swelling/receding with speech, pauses occupied by sound; ③ dialogue present ⇒ "opens mouth and says" + unified lip-sync declaration (anti-mute); ④ score judged by genre; ⑤ **no per-effect time points, no per-character control points**; ⑥ ends with no-narration/subtitles/watermark.
- **Purity:** `cat` of the `.txt` starts from `生成一段…`; no document header, no, no repeated dialogue, no section.

Mode A/B equivalent: the 7-item self-check in §9.1.

### 16.2 Finished-film acceptance (in order; "don't just look at the first frame")

1. **Extract frames for consistency:** at least **5 frames** (at segment midpoints); confirm same face, same hairstyle/costume, **same background/light position**.
2. **Check shot size actually changed per segment:** segment 3 written as extreme close-up must extract as extreme close-up. No change = prompt not executed.
3. **Check key props/events appeared:** written wine cup, butterfly, petals confirmed in extracted frames.
4. **Check the audio track:** `volumedetect` or per-segment RMS energy distribution; dialogue segments should show clear peaks; written contact sounds (crisp clicks) should appear at the corresponding seconds. **Audio present ≠ audio continuous.**
5. **Check the face:** in multi-segment material, especially push-in segments for face-swap.
6. **Do not redo on your own:** explain problem and redo plan, wait for user confirmation.

Verification commands given: `ffprobe` for video stream (width/height/frame rate/frame count/duration/size) and audio-stream presence; `ffmpeg -af volumedetect` for mean/max volume; 5-frame extraction grid (`select='eq(n,15)+eq(n,105)+eq(n,195)+eq(n,285)+eq(n,350)',scale=200:-1,tile=5x1`); concatenation via concat demuxer. Note: per-segment RMS locates "which second the dialogue is in" better than `volumedetect`; if `/dev/null` unsupported, use `-f null -` or export WAV and measure RMS per segment.

### 16.3 Common failure-mode quick table (Mode C)

| Symptom | Real cause | Correct approach |
|---|---|---|
| Multi-segment scenes completely different | Each segment generated independently, only 1 shared reference | Unify with scene asset image; or one generation containing multiple segments |
| Person looks like different people across segments | No character asset; original photo used as first frame only | Character i2i to C01 white-background image, shared by all segments |
| Stranger appears in scene image | Scene image contains a person; m2v takes them as subject | Scene image strictly no people |
| Finished film completely mute | Only effects written, no dialogue | Dialogue verbatim at speaking moment + lip-sync declaration |
| Film stiff, like a construction sheet | Prompt written as checklist | Rewrite as film novel: arc + overall image + people-and-space + timeline + sound |
| Abrupt ending | Closing written as "cut to empty shot" | One–two sentences: how camera moves, what picture it stops on |
| First-frame upload timeout | 2K PNG ≈4.8 MB | Convert to 1080×1920 JPEG(q88) |
| `node run` code=7 conflict | Reused old credit token | Re-`confirm` for fresh token, then run |
| Ambient sound jumps between segments | Independent clips' native tracks concatenated directly | One generation; or audio crossfade in edit |

## 17. Measured test results reported in the repo

**Single clip (Xiaoyunque/Pippit platform):**

| Model | Config | Result |
|---|---|---|
| Seedance 2.5 Flash | 480p · 4 s · first-frame mode | ✅ zero face-swap whole clip, action arc hit second by second |
| Seedance 2.0 Mini | 720p · 9 s · first-frame mode | ✅ same, 720p detail more solid |

Observation record from the two 2026-12-03 tests (that setting only, not a skill requirement): bone structure, huadian, buyao, earrings zero drift throughout; natural blink intervals (**1.96 / 1.33 / 1.38 / 2.58 s**); mouth closed throughout; single window light stable; fixed camera, no movement.

**Storyboard short (Jimeng CLI · Shi Xiangyun Dreaming of Butterflies · 2026-12-03):**

| Item | Config | Result |
|---|---|---|
| Character asset C01 | Seedream 5.5 · i2i · 3:4 · 2K | ✅ person stripped from original background to white; hair bun / silk flower / pearl tassels / earrings / costume all preserved, zero face drift |
| Scene asset S01 | Seedream 5.5 · t2i · 9:16 · 2K | ✅ no-people peony garden + bluestone slabs + white wall dark tiles, front camera position, light from upper right |
| Video E01 | Seedance 2.5 Flash · m2v · 480p · 15 s | ✅ all 5 shot segments executed (shot sizes medium → close → extreme close-up → close → pull-back); scene unified across five frames; no face-swap |

Frame-extraction record: frame 1 medium shot holding wine cup → frame 2 close, cup slipping → frame 3 face extreme close-up, eyeballs darting under lids → frame 4 butterfly stopped before nose tip, mouth open speaking the line → frame 5 pull-back wide, lying on stone slabs. **Background, light position, flower thicket, walls consistent throughout.** Audio verification (per-segment RMS): 4–5 s crisp peak of cup striking stone; **10–12 s clear dialogue-segment peak**; rest ambient base noise. Dialogue not swallowed. The previous version of the same project (3 independent 5 s clips stitched) was judged failed for total scene fracture; post-mortem written into storyboard-protocol §0 (§2.4 above).

## 18. Rule quick-reference (README §7, consolidated)

**General:** quote → explicit confirmation → execute (project-level authorization); show verbatim prompt + reference list + command before generating; deliver the film file itself; problems → propose, don't self-redo; watermarks ignored, never sacrifice picture for them.

**Mode A/B:** features = identity-lock sentence only, no morphology adjectives (unless user asks) — model obeys text over image; turn toward nose-tip side, don't flip out the unphotographed half-face (relax for performance); don't write what the photo doesn't have (mole/pores/fuzz/light patch) — text-vs-image fight → drift; integer-frame time points, unequal blink intervals — equal spacing = metronome; lag chain eyes → head → hair/accessories — synchronous = marionette; camera/lip/expression amplitude per work, large motion controlled by negatives + first-frame lock; negatives name real glitches one by one, dynamically trimmed to the photo — generic "low quality, blurry" useless.

**Mode C:** generate with **`m2v`**, not first-frame mode — first-frame pins composition, scene can't unfold; **one image one job**; **character asset i2i-derived from target photo** — t2i face = face-swap; **scene asset no people**; **one generation, multi-segment video**; prompt as **film novel**, no checklist/coordinates/negative section — construction-sheet genre gets judged stiff/stupid/clumsy; **dialogue verbatim at speaking moment** + lip-sync declaration — effects-only = mute film; consistency from **asset images**, no "consistent throughout / no face-swap" text bans — text prohibitions don't work on diffusion models, references do; cost follows **total duration**, segment count irrelevant.
