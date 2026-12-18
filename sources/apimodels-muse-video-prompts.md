# Extraction: apimodels/muse-video-prompts

Source repo: https://github.com/apimodels/muse-video-prompts
Local clone surveyed: `/tmp/repos/apimodels-muse-video-prompts`
Extraction date context: 2026-12-18. This note paraphrases explanatory prose, translates Chinese/Japanese prompt material into English, and quotes only short functional fragments, templates, parameters, and negative-list items. It is a pattern extraction, not a re-hosting of the 205 prompts.

## 1. What the repo is

The repo is a curated anthology, not a prompt-engineering manual written from scratch. Its README describes 205 prompts posted on X by 68 creators between 2026-09-17 and 2026-11-04, each said by its creator to have been run in Meta's Muse, quoted in full in its own file, credited, and linked back to the original post. Most prompts are Chinese; a minority are English or Japanese, and at least one template mixes English with Vietnamese placeholder text (MV075). Where a creator split a prompt across a post and their own replies, the curators rejoined it; duplicate reposts of the same prompt were merged into one entry with "also posted by" credits.

Important framing caveats:

- The curator is apimodels.app, a multi-model API gateway that sells access to a `muse-video` model. The README discloses this openly, but a large part of the README's back half is a sales/comparison section for that API (pricing, competitor table, benchmark claims, quickstart). Treat the API numbers as vendor claims, not neutral documentation.
- The prompts themselves are third-party creator text. The repo's own material (titles, category tables, "how these prompts are written" notes, data file, browser page) is licensed CC BY 4.0 (see `LICENSE`, the standard Creative Commons Attribution 4.0 International text). The README explicitly says every prompt belongs to its creator and every clip/image stays with its maker; media are linked, not copied into the repo. So: reuse techniques freely with attribution to apimodels.app for the curation; do not assume a commercial right to republish individual prompts verbatim without checking the original post.
- Curation rules stated in the README: a post was included only if the creator said it was made with Muse and the post contained the prompt itself; method threads, tips, image prompts, and prompts for other models (Seedance, Grok, Veo, Gemini Omni, etc.) were excluded. A second pass (2026-11-20, adding MV205) also excluded promotions, sexual content, anything involving minors, and real people's likenesses. Despite that stated filter, the collection is heavily weighted toward glamorous young-woman selfie/POV/dance content; many entries are flirtatious in tone even when not explicit. That skew matters when mining it for general UGC technique: the transferable value is in camera, timing, continuity, and flaw-specification, not in the subject matter.
- Length/aspect/reference flags in each file are read from the prompt text by the curators; "—" means the prompt does not state it. These metadata fields are occasionally wrong or auto-generated imperfectly (examples flagged in §9).

### Structure

- `README.md` (plus zh-CN, ja, pt-BR versions): intro, a short "How these prompts are written" analysis (six bullets), then one table per category listing every prompt with creator, stated length/aspect, original X link, and clip link; then the API section, collection method, and licensing.
- `prompts/<category>/MVnnn.md`: one file per prompt (205 files). Each has a metadata header (creator, date, original post, category, length·aspect, whether reference images are expected, an auto-detected "structure" line listing sections/blocks and timed-beat count, language, character count, clip/poster links, English title) followed by the full prompt in a fenced block, sometimes with a "How it was used / 用法" note.
- `data/prompts.json`: all 205 prompts in machine-readable form.
- `index.html`: a searchable/filterable/copyable browser page (GitHub Pages).
- `starter/muse_video_quickstart.py`: vendor API quickstart (not needed for technique extraction; not executed).
- `LICENSE`: CC BY 4.0.

### Prompt counts per category (205 total, 13 categories)

| Category (folder) | Count | IDs |
|---|---:|---|
| Multi-shot beat cut, reference-sheet template (`multi-shot-reference`) | 31 | MV001–MV031 |
| Boyfriend POV (`boyfriend-pov`) | 39 | MV032–MV070 |
| Selfie and vlog (`selfie-vlog`) | 28 | MV071–MV098 |
| Dance (`dance`) | 14 | MV099–MV112 |
| Fashion portrait (`fashion-portrait`) | 12 | MV113–MV124 |
| Transitions and outfit changes (`transitions`) | 5 | MV125–MV129 |
| Chinese period and historical (`period-historical`) | 23 | MV130–MV151, MV205 |
| Fantasy, animation and CG (`fantasy-animation`) | 14 | MV152–MV165 |
| Documentary and landscape (`documentary-landscape`) | 9 | MV166–MV174 |
| ASMR (`asmr`) | 2 | MV175–MV176 |
| Cinematic and story (`cinematic-story`) | 5 | MV177–MV181 |
| Long-form and multi-clip scripts (`long-form`) | 11 | MV182–MV192 |
| One-liners and chat instructions (`one-liners`) | 12 | MV193–MV204 |

There is **no dedicated e-commerce/product/UGC-ad category**. The closest product-adjacent material is: fashion-portrait close-ups (skin/product-detail realism), the ASMR food-object prompt MV175, outfit-showcase selfie vlogs (MV078), and transitions (MV125–MV129). Anyone mining this repo for product UGC has to transplant technique from portrait/selfie/POV formats; the repo will not supply hook–demo–CTA ad structure.

Dominant creators: @7998l201 (most boyfriend-POV, much period romance), @beizhi606 (most reference-sheet multi-shot), @sinvlo233 (reference-sheet + series), @sandmrk (English "Format lock / Master / Clip" long prompts across dance, period, fantasy, long-form), @hellsing00fl (long English phone-realism portrait/transition prompts), @HuanAIart (Vesper vlog series), @jarvis11x (one-liners + cinematic).

## 2. The six format families (README analysis, expanded from the files)

The README's own analysis names six patterns. Verified and expanded against the prompt files, they are:

1. **Reference-sheet template** (31 entries): one composite reference image — headshot on the left, three-view outfit sheet on the right — plus a fixed section order and a shot list choreographed in ~0.3-second steps, cuts on music beats.
2. **Boyfriend POV** (39): camera = boyfriend's eyes, 9:16, one 10-second take, boyfriend absent except possibly a hand/forearm, action in 0–2 / 2–5 / 5–8 / 8–10 s beats, one line of dialogue; later episodes lock the heroine to a named character reference.
3. **Format lock / Master / Clip** (the long English prompts, mostly @sandmrk): opening format lock (aspect + source resolution), a Master block pinning character/costume verbatim for reuse in every clip, then clip-by-clip shots each with its own Avoid list. Dance adds a tempo lock (BPM + downbeat timestamps). Longest run to six clips, ~60 s.
4. **Phone realism**: deliberate phone-camera flaws — handheld shake, focus breathing, noise-reduction smear, platform compression, 720p, explicit bans on HDR, studio retouching, perfectly sharp faces.
5. **Series continuity**: fixed reference images + an unchanging character paragraph; only plot/location swaps per episode (costume-romance series, two-swordswomen series, boyfriend-POV heroine, Vesper vlogs).
6. **One-liners**: chat-agent instructions that rely on Muse opening links and writing its own shot list; these work in the Muse app, not through a video API.

## 3. Reusable techniques in detail

### 3.1 The reference-sheet template and its section order

The single most-copied structure in the repo. The reference asset is one composite image with two zones, and the prompt addresses each zone separately:

- Face zone: `` — "the headshot on the left of the reference image" governs face shape, features, skin tone, hairstyle, hair colour (MV028).
- Body/outfit zone: `` — "the three-view sheet on the right" governs outfit style, colour, material, accessories, shoes, body proportions.
- A fallback outfit is often specified in text for the no-reference case ("如果没有服装参考，采用以下默认穿搭" — if there is no outfit reference, use this default outfit), itemised garment by garment including shoes and jewellery (MV015, MV028). This is a useful belt-and-braces pattern: reference owns identity, text owns a complete fallback so a missing/failed reference still produces a coherent person.
- A second, tighter face anchor is sometimes added: MV007's usage note describes generating from two references — the character sheet （定妆图） plus a face close-up cropped from the left headshot （脸锚裁图， "face-anchor crop") — explicitly *not* via a first frame, with the crop unaltered. The prompt text then says facial features and makeup detail follow the close-up.
- Consistency is restated as its own line, not assumed: e.g. "8 个镜头里人物的脸和服装不能变" (across all 8 shots, face and outfit must not change).

Canonical section order (Chinese headings, with translations):

1. 人物 (person/character) — identity lock, fallback outfit, consistency rule
2. 道具 (props) — itemised, sometimes with conditional removal ("if the reference already has a hair accessory, drop this item", MV001)
3. 场景 (scene) — location, set dressing, sometimes per-shot scene variants
4. 光线 (light) — source, direction, colour temperature, shadow behaviour
5. 机位 (camera position) — height, angle, shot size, handheld vs locked
6. 分镜 (shot list / storyboard) — the timed choreography (see §3.4)
7. 风格 (style) — platform genre, grade, depth of field, skin treatment
8. 音频 (audio) — music type or explicit silence/dialogue rules; cut points listed against beats
9. 参数 (parameters) — aspect, duration, fps, resolution, realism flag
10. 负面提示词 (negative prompt) — comma list (see §3.10)
11. 用法 (usage, optional) — how to feed references, post-production notes

Not every prompt uses all sections; MV001 omits 光线/机位 as separate headings (folding camera into 运镜， camera movement), MV028 uses numbered 一/二/三… sections. The invariant core is: **person → scene → shots → style → audio → parameters → negatives**, in that order, with identity first and negatives last.

### 3.2 Format lock / Master / Clip (long English prompts)

The @sandmrk family (dance MV104–MV112 in part, period MV148/MV150, long-form MV189/MV191/MV192, fantasy MV155/MV162/MV164) uses a different, more "directorial" skeleton:

- **Format lock** (verbatim pattern): `Format lock: Aspect ratio 9:16 (source 720x1280, 30 fps; generate at 1080x1920, 30 fps) — the output MUST use exactly this 9:16 vertical ratio; no cropping, no reframing, no letterbox change.` Followed by `Total runtime: about N seconds in K clips.`
- **Concept paragraph**: one or two sentences of premise + the governing conceit (e.g. MV189: "THE CAMERA IS THE MAN. He is never seen; only his voice is heard.").
- **Identity blocks**: `Identity — THE EMPRESS: …`, one per character, written to be pasted unchanged into every clip generation. In dance prompts this is labelled `Character (use verbatim in every clip): …`.
- **World & scenes**: lettered locations (A)/(B)/(C)… so clips can reference "scene A" instead of re-describing.
- **Music and sound** and **Camera** global blocks.
- **Per-clip blocks**: `CLIP k of K — source 0:00-0:09.5. <scene + beat title>`, then clip-local fields:
- `Sound (this clip): …`
- `THE RHYTHM & FORCE (this clip): …` — pace/energy rule, often phrased as a failure condition ("If she keeps a polite distance, it is wrong.")
- `EMOTION ARC (this clip): …`
- `Dialogue — <speaker> (~0:06-0:09, into the lens): "…"`
- Timestamped shots: `[0.0-5.5s] Shot 1 — POV wide, slow creeping drift, scene A: … Avoid: …`
- `Whole-clip Avoid: …`
- Dance variant adds **composition measurements** taken from a source video: subject fills ~85% of frame height, face centre at 50% width / 14% height, face ~13% of frame height, body axis stays within 44–58% width (MV111). This "measured framing" block is highly transferable to any remake-a-reference task.

Two stylistic devices worth stealing from this family:

- **Negative definition of performance**: "Nothing is conducted, nothing is crisp. If the pointing looks like an orchestra conductor — stiff arm, straight lines, on-the-nose timing — it is wrong." (MV111). Naming the wrong version concretely works better than adjectives for the right version.
- **Causality of expression**: "The expression causes the gestures, not the other way round." (MV111); "she exists to be scolded" for a minor character (MV189). One-line motivation beats a list of facial actions.

Note on completeness: several of these long prompts as archived appear truncated mid-clip (MV111 ends at 4 s of a stated 7.5 s; MV148 and MV189 end after clip 1–2 of 6). The README says prompts are quoted in full as posted, so the truncation may be in the original posts (creators posting clip 1's prompt as the example) — but a reuser should not assume the archived text covers the full stated runtime.

### 3.3 Boyfriend POV format

The 39-entry series is the most formulaic in the repo and therefore the easiest to templated-extract:

- **Premise lock** (later episodes, verbatim pattern): `严格第一人称男友POV（镜头=男友眼睛，男友绝不入镜）。竖屏9:16，约10秒，一镜到底无剪辑。` — strict first-person boyfriend POV (camera = boyfriend's eyes, boyfriend never enters frame), vertical 9:16, ~10 s, one take, no cuts (MV065).
- **Camera identity**: iPhone main camera, normal video mode, real handheld shake, slight auto-exposure and focus breathing; explicitly no gimbal feel, no big push/pull, no orbit, no slow motion (MV032). The camera *moves through space* as the boyfriend: door opens, he enters, she approaches; or "you walk over (camera moves closer), she notices, leans her head toward the lens" (MV065).
- **Beat structure**: 0–2 s establish/notice → 2–5 s approach + eye contact held on lens → 5–8 s closer, touch/gesture, gaze path specified (eyes → lips → eyes) → 8–10 s one whispered line + final lean-in, ending mid-approach with natural focus change. Later short episodes compress to 0–2 / 2–5 / 5–10.
- **Performance block** （人物表现）: emotional thesis in one sentence ("核心是'终于等到你，气你但又想贴着你'" — the core is "finally you're back; annoyed at you but wanting to be close"), plus gaze behaviour (locks onto lens, slow blink, eye-tail lift) and a restraint clause (intimate but not exaggerated/explicit).
- **Environment dynamics** （环境动态）: small physical truths — fabric and flyaway hair moving with the approach, keys/phone catching real reflections, warm light stable.
- **Sound design** （声音）: itemised diegetic list — door, keys rustling, air-conditioner noise floor, bare feet on wood, fabric friction, breath at close range; the single line "clear, breathy, with a trailing upturned ending".
- **Limits block** （限制）: a negative list tailored to the format (see §3.10).
- **Character lock evolution**: early episodes describe the heroine in text only; later ones name her and bind her to a reference image — "人物锁定角色参考图：林晚棠" (character locked to reference image: Lin Wantang) followed by a fixed beauty description repeated across episodes, with dialogue-delivery spec: standard Mandarin, professional voice-actor level, slowed pace, "严禁机械腔" (no mechanical tone), lip-sync frame-accurate, and the clean line repeated separately as `干净台词："…"` (MV065). Repeating the exact line twice — once in the beat, once as a clean isolated quote — is a recurring trick in this series.

Transferable core for any POV/talking-to-camera UGC: define whose eyes the camera is, forbid that person appearing, choreograph distance-to-lens as the emotional arc, give exactly one line late in the clip, and itemise diegetic sound.

### 3.4 0.3-second choreography and beat-cutting

The reference-sheet shot lists describe the body in sub-second steps. Typical granularity:

- MV007 (floor-level selfie, essentially one take): 16 timed beats across 10 s, steps of 0.2–1.4 s — e.g. 0.00–0.80 V-sign by chin, 0.80–1.40 head turns on carpet, 1.40–1.80 one-eye wink, 1.80–3.00 hold with finger movement; then hand-to-hair segment, then return-to-V-sign ending. Each beat specifies hand position, gaze target, mouth state.
- MV015 (8 shots, 10 s): shots of 0.7–1.5 s, each subdivided into 0.2–0.6 s sub-beats; transitions are themselves timed entries — "转场｜1.47–1.67秒：镜头快速横向甩动，画面完全动态模糊" (transition: fast horizontal whip, frame fully motion-blurred) — and the audio section lists exact cut timestamps to align to beats: 1.47, 2.37, 3.40, 4.30, 5.33, 6.10, 7.20.
- MV013 (reference-video person-swap): 8 beats over 10.11 s with centisecond boundaries (00.00–00.80, 00.80–01.80, … 09.40–10.11), because it is reverse-engineered from an existing video's timing. Dialogue is placed in a specific beat window (06.20–08.00 she turns back and starts speaking; 08.00–09.40 leans in and finishes the line; final beat holds the smile, no transition).
- MV001 is the coarse end: 5 shots over 10 s (0–1.5, 1.5–4.3, 4.3–6.3, 6.3–7.6, 7.6–10), each shot one pose/gesture, "每次切镜都卡在音乐节拍上，切换干脆利落" (every cut lands on a music beat, clean and decisive).

Patterns: (a) boundaries are given to two decimals when derived from a source video, round numbers when invented; (b) a "hold" beat is explicitly written ("姿势不变，看着镜头" — pose unchanged, looking at camera) rather than left as dead time; (c) the final beat is usually a settle/hold for the ending frame; (d) whip-blur and hard cut are the two sanctioned transitions, named per boundary; (e) camera instruction is attached per shot (height, angle, subject position in frame — "人物在画面中间偏左", subject centre-left), not only globally.

### 3.5 Tempo lock (dance)

MV111 is the exemplar: `TEMPO LOCK: 126 BPM, one beat = 0.48 seconds, downbeats at 0.1s, 2.0s, 3.9s, 5.8s. Every point lands ON a beat; the hips keep bouncing between beats and never stop. Real-time speed throughout — no slow drift, no pose holds.` Supporting devices:

- **Anti-metronome rule**: "no two points in a row land with the same energy; alternate sharp and lazy."
- **Counter-motion**: hips answer each point half a beat later; shoulder–hip counter-rotation ("shoulders follow the finger, hips refuse").
- **Support leg** named per phrase ("Support: right leg loaded, pelvis level"), anatomical left/right specified to avoid mirror confusion.
- Per-second phrase names ("Phrase 1 'Point & Pop', Bar 1, beats 1-2") tying choreography to musical bars.
- Per-beat Avoid items ("Avoid: a still opening frame; both hands rising").

The Chinese dance prompts do the same job more simply: MV099 divides 10 s into eight ~1.3 s beats, each ending "背景不变" (background unchanged), with global rules — real-time 1× speed, "严禁升格慢放" (slow motion strictly forbidden), motion blur on fast hands, hair trailing, eye contact throughout. MV079/MV092-style selfie dance specifies BPM range instead of exact tempo ("BPM约100-108", low bass + short electronic drums, pickup moment lands on the drum hit).

### 3.6 Phone-realism flaws (the repo's most transferable layer)

Selfie/vlog/POV prompts ask for phone flaws *by name*. Consolidated flaw vocabulary, with the Chinese terms where exact wording recurs:

- Handheld shake: 手持轻微晃动 / 呼吸晃动感 (breathing-like sway); "only slight natural shake, no violent jitter" (MV079).
- Focus breathing / autofocus hunting: 对焦呼吸， 自动对焦来回寻找焦点 (AF searching back and forth).
- Exposure/white-balance pumping: 曝光白平衡泵动， 自动曝光轻微漂移.
- Rolling shutter: 滚动快门.
- Noise-reduction smear: 降噪涂抹.
- Platform compression blocks retained: 平台压缩块保留； 移动端低码率压缩感 (low-bitrate mobile compression feel).
- Sensor/ISO noise: 手机ISO噪点， 暗部细小随机颗粒与少量彩噪 (fine random grain + slight colour noise in mid-tone shadows).
- Motion blur / trailing on fast moves: 动态拖影， 长发甩动有真实拖影.
- Wide-angle edge distortion: 画面边缘轻微广角畸变； arm's-length front-camera perspective.
- 720p as a deliberate ceiling: stated outright in MV078/MV079/MV092-family prompts.
- Beauty filter *included but bounded*: "抖音网红美颜滤镜的真实手机前置视频；美颜柔和提亮肤色" (Douyin influencer beauty-filter front-camera look; filter gently brightens skin) — realism here means "real platform selfie", not "no filter". Contrast MV071/MV093 which ban beauty filters entirely. The repo contains both schools; the choice is genre-dependent and always stated explicitly.
- Bans that define the look by exclusion: 禁止全程锐利 (no sharpness throughout), HDR, 影棚精修 (studio retouching), 电影级浅景深 (cinematic shallow depth of field), 商业广告写真感 (commercial-ad portrait feel), 影楼感/写真感 (photo-studio feel).

MV079 is the densest example: one sentence stacks beauty filter + shadow grain/colour noise + slight motion trailing + focus breathing + rolling shutter + exposure/WB pumping + NR smear + compression blocks + 720p, then "禁止：文字水印、全程锐利、HDR、影棚精修".

MV093 is the extreme "failed selfie" variant, structured in two stages: stage 1 generates a still — front-camera snapshot with no subject intent, slight motion blur, uneven light, slight overexposure, awkward slightly-low angle, messy composition, cluttered car back seat; stage 2 animates that still — same person/car/hoodie, half-face to lens, shy smile, hair touch, look out window, car pulls away, real street sliding past, real in-car ambient sound and voice. The lesson: generate the flawed *frame* first, then animate it, rather than asking video to invent flaws and motion simultaneously.

MV071 (early-2000s DV home video) applies the same logic to a different camera era: handheld shake, imperfect composition, AF hunting, exposure changes, soft digital quality, slight noise, natural motion blur, occasional clumsy zoom. Era-specific flaw lists are a reusable pattern: pick the capture device, then enumerate its failure modes.

Post-production realism notes appear in usage sections: MV007 notes generated audio is very quiet (~-50 LUFS) and should be normalised to about -16 LUFS, converted to 30 fps, trimmed to exactly 10.00 s locally — kept out of the generation prompt. MV079 specifies ffmpeg `deshake` (not `vidstab`, which "会出马赛克" — produces mosaic artefacts), deshaking each segment separately before splicing/re-encoding, and frame-checking the splice point before delivery. These are creator workflow notes, valuable precisely because they admit what the model does not do well.

### 3.7 Series continuity

Four continuity systems recur:

1. **Named character + reference + fixed paragraph** (boyfriend POV late episodes; Vesper vlogs MV096–MV098): "Use Vesper's provided character reference for her identity and body proportions. Never alter her identity." Outfit/hairstyle/makeup re-specified per episode; identity never re-described differently.
2. **Unchanging couple/duo paragraph, rotating location** (period romance MV140–MV145; two swordswomen MV133–MV139, MV205): same characters and costumes, new set/plot beat per 10 s episode.
3. **Verbatim character/scene cards** (documentary template MV167): person card and scene card pasted character-for-character into every shot prompt ("一个字都不要改" — don't change a single character); only the bracketed action changes. Two "定妆图" (character-lock stills) are generated first — one exterior main scene, one interior/completed state — and used as first-frame references for all shots; "不要每镜用文字重建人物" (don't rebuild the person from text every shot).
4. **Screenshot chaining** (MV079 part 2): part 2's image input is a clear frontal screenshot from the end of part 1, with face-shape constraints restated ("脸不得变长变窄" — face must not become longer or narrower) because the model drifts toward a narrower face in dance motion. MV182 chains clips with the keyword "continue" plus a repeated character bible; its author summarises the shared structure as format+style first, character bible + action + audio in the middle, "no cartoon, no text" at the end.

MV167 also gives a production QA rule: generate shots 1–2 first, check face/outfit drift side by side, only then batch the rest; if drift occurs, regenerate only that shot. And: keep subtitles/logos out of generation, add in post, because AI text blurs.

### 3.8 Dialogue, voice, and audio specification

- **One line, placed late, quoted exactly** (boyfriend POV; MV013; MV065). Clean-line repetition as its own field.
- **Voice casting spec**: language/dialect （普通话， no Korean/other language mixing in MV013), age/gender, delivery (breathy whisper, trailing upturn; or broadcast-standard, slowed, non-mechanical), lip-sync requirement stated separately from the line.
- **Audio replacement instruction** (MV013): completely replace the source video's audio track, keep none of the original voice; if the tool cannot replace audio, generate silent and add voice + lip-sync separately. Negative list then bans the wrong language, mixed language, wrong lip shape, background music.
- **Diegetic sound lists** instead of "ambient sound": keys, AC noise floor, fabric, breath (MV032); café: espresso machine, doorbell, quiet conversation, footsteps, traffic, wind, laughter (MV096); ASMR: knife crushing shell, cake-cutting friction, bite sounds, distant water/birds, no speech, no music (MV175).
- **Music spec**: genre + BPM (or BPM range) + instrumentation + where hits land; or explicit `AUDIO — NO MUSIC` / `AUDIO — STRICTLY NO MUSIC` with only room tone listed (MV124, MV127). Several English prompts treat "no music" as a headline constraint because the model defaults to adding a track.
- **Narration warning** (MV167): if language is unspecified the video model often adds English voiceover by itself; correct workflow is mute the generated track and add narration separately, one spoken line per shot, subtitles from the same text, narration starting at second 1 of each shot.

### 3.9 API constraints and parameters (vendor section, paraphrased)

The README's API section is marketing for apimodels.app, but its stated boundaries are the only concrete parameter data in the repo. It claims Meta has no public self-serve Muse Video API; the prompts were originally run inside the Muse app; apimodels exposes `muse-video` via REST (`POST /v1/video/generations`), a browser playground, and an MCP endpoint. Stated limits:

- **720p only**: 16:9 = 1280×720 or 9:16 = 720×1280, 24 fps, co-generated sound/dialogue. (Note the tension: many prompts request 1080×1920, 1920×1080, 4K, 30 fps — those requests cannot be honoured at these API limits, and presumably were not honoured in-app either; they function as quality-direction language, not literal parameters.)
- **Duration**: 4–20 integer seconds per request, default 10. 30–60 s prompts must be split into 10–20 s beats.
- **Step rounding**: outputs land on 5/6/8/10/15/20 s steps while billing is on requested seconds at a claimed $0.037/s; e.g. requesting 4 s delivers 5.0 s, requesting 11 s delivers 15.0 s. (Vendor pricing claim; verify before relying.)
- **Prompt cap**: 4,000 characters; 8 prompts in the collection exceed it and should be trimmed or split by clip. (MV127 at 6,063 chars and MV124 at 4,640 are examples.)
- **First frame vs character references are mutually exclusive**: either `image_url` (one opening frame) or `images` (1–4 character/subject reference URLs, claimed no surcharge; keeps face/outfit without starting on the reference image), never both (HTTP 400). This is the key structural constraint behind the reference-sheet template: the composite sheet is a character reference, not a first frame — matching MV007's usage note about generating from references directly, not via first frame.
- Claimed telemetry over 2,768 calls: 94.5% delivery, median latency 116 s, no charge on failed/moderated tasks. Vendor numbers; treat as advertising.
- Chat-agent instructions (open links, schedule daily posts) only work in the Muse app, not via API — directly relevant to the one-liners category.

Parameter language inside prompts themselves: aspect + duration + fps + resolution + "写实" (realistic) as a 参数 line; 24 fps and 30 fps both appear; 720×1280 "or higher" (MV013); source-resolution/generate-at pairs in format locks (source 480×864 → generate 1080×1920, MV111) reflecting reverse-engineering from a reference clip.

### 3.10 Negative prompt patterns

Negatives are almost always a final comma list （负面提示词 / 限制 / 禁止 / / Avoid / NEGATIVE CONSTRAINTS), ordered roughly: identity → anatomy → motion → image quality → text/branding → genre violations. Consolidated inventory (translated; Chinese originals for the most reused):

**Identity/continuity:** 换脸 (face swap/change), 面部漂移 (face drift), 五官变形/五官变化 (features deform/change), 身份混淆 (identity confusion), 发型服装变化 (hairstyle/outfit change), 服装颜色或款式变化 (outfit colour/style change), 眼镜忽有忽无 (glasses appearing/disappearing), 网红脸 (influencer face), 原视频人物的脸或身份 (source video person's face/identity, for swaps), 人物突然消失 (person suddenly disappears), 多人/路人出现 (extra people/passers-by), 重复人物 (duplicated person).

**Anatomy/hands:** 手指畸形 (malformed fingers), 多余手指/多余肢体/多余手臂 (extra fingers/limbs/arms), 肢体扭曲 (twisted limbs), 关节扭曲 (twisted joints), 膝盖反折 (knees bending backwards), 腿部比例异常 (abnormal leg proportions), 身体比例变化/失调 (body proportion change/imbalance), 脚部畸形 (malformed feet), 手部遮脸 (hand covering face), V字手势手指数量错误 (wrong finger count in V-sign), 嘴型错位 (lip-sync misalignment), 脸部变形， 虹膜变形 (iris deformation), 眼睛突然放大 (eyes suddenly enlarging).

**Motion/camera:** 动作跳变 (action jumps), 镜头突变 (sudden camera change), 画面闪烁 (flicker), 光影跳变 (light/shadow jumps), 头发闪烁 (hair flicker), 快速转头甩头 (fast head turn/hair whip, where banned), 瞬移 (teleporting), 动作抽搐 (twitching), 物体穿模 (objects clipping through each other), 夸张表情/夸张表演 (exaggerated expression/performance), 僵硬摆拍/走秀感 (stiff posing/runway feel), 升格慢放 (slow motion), 稳定器感 (gimbal feel), 环绕 (orbit shots).

**Skin/grade/quality:** 过度磨皮 (over-smoothing), 塑料皮肤/塑料皮 (plastic skin), 蜡像质感 (wax-figure texture), 玻璃肌/油腻水光肌 (glass skin/oily dewy skin), 过度美颜 (excess beauty filter), 假白 (fake whiteness), 过曝 (overexposure), 过度锐化 (over-sharpening), 全程锐利 (sharp throughout), HDR, 影棚精修 (studio retouching), 低清/低清晰度 (low resolution), 马赛克 (mosaic), 卡通质感/CG渲染 (cartoon/CG render), 二次元感 (anime feel, where banned), 假睫毛过重 (heavy false lashes), 浓妆 (heavy makeup, where banned).

**Scene/props:** 道具变形 (prop deformation, e.g. 吐司变形 toast deforming, 爱心形状消失 heart shape disappearing), 建筑结构错乱 (architecture scrambling), 背景场景改变 (background changing), 停车场结构变形 (car-park structure deforming), 鞋子变形/不一致 (shoes deforming/inconsistent), 丝袜颜色变化 (stocking colour change), floating objects/jewellery, duplicated props (MV127: duplicated spatula, residual apron after reveal).

**Text/branding:** 水印 (watermark), 字幕 (subtitles), 文字 (text), Logo, 乱码字幕 (garbled subtitles), 可读文字 (readable text), 贴纸 (stickers), 边框/界面元素 (borders/UI elements).

**Audio/language:** 背景音乐 (background music, where banned), 旁白 (narration), 环境杂音 (ambient noise, where banned), 非中文发音/混合语言 (non-Chinese/mixed language), 奇怪口音/机械音 (odd accent/mechanical voice), transformation whoosh (MV127).

**Genre/taste guards** (format-specific): 电影级浅景深 (cinematic shallow DOF) and 商业广告写真感 in phone-realism prompts; 影楼感/写真感； 刻意性感化/暴露服装 (deliberate sexualisation/revealing outfit) in MV013; 胸部或腿部局部特写 (chest/leg close-ups) in boyfriend POV; 现代物品 (modern objects) in period prompts; 闪光灯频闪不合理 (illogical flash strobing) in MV113.

Two structural observations: (1) the best negative lists are *derived from the specific failure modes of that prompt* (toast deforming, glasses flickering, spatula duplicating, apron surviving the transition) rather than generic quality words; (2) several prompts repeat key negatives in-line at the relevant beat (per-shot Avoid) as well as in the final list — belt and braces at the point of risk.

## 4. Category by category

### 4.1 Multi-shot beat cut — reference-sheet template (31, MV001–MV031)

Contents: 10-second (two at 8 s, one 10.11 s) fashion/selfie beat-cut shorts, mostly @beizhi606 with @sinvlo233 and one @qingshuzuo; settings rotate (apartment, metro, parking garage, garden, dessert shop, train, bar, rooftop) while the template stays fixed. Roughly half 9:16, half 16:9, one 4:3. All expect reference images/video. This category is the repo's best source for: reference-sheet addressing, section order, sub-second choreography, per-shot camera placement, cut-on-beat audio notes, and usage/post notes.

Patterns: identity block first with fallback outfit; scene described once with per-shot variants; 4–8 shots (up to 16 sub-beats); low-angle handheld is the house camera style; warm/cool grade named per location; negatives include prop-specific items; usage notes record real generation decisions (dual reference, deleting a jump cut, hair-rendering failure, audio loudness fix in MV007).

Best examples:

- **MV028 (fashion model cinematic short, @qingshuzuo)** — the cleanest statement of the reference sheet. Opening parameter line: "10.00秒｜9:16竖屏｜1080×1920｜30fps｜真人写实｜电影级摄影". Face follows ``, outfit/body follow ``, with a fully itemised default outfit if no reference. Four shots (0–2.40 low push-up from shoes to face; 2.40–4.50 walk toward lens; 4.50–6.50 wall half-squat side close-up; 6.50–10.00 frontal low-angle hold), each subdivided into ~0.7–1.0 s sub-beats; hard cuts only, no transition effects; cut points 2.40/4.50/6.50 to sync with music; closing priority statement: identity consistency first, then outfit, then realistic motion/camera continuity. Camera rules include "真实摄影机运动逻辑，不出现瞬间移动" (real camera-movement logic, no teleporting) and hair/jacket physical motion.
- **MV015 (industrial building, 8 shots, @beizhi606)** — densest choreography: 8 shots + 2 timed whip-blur transitions + a "supplement" extension beat (8.47–10.00) so the last shot fills the duration; per-shot framing (subject left/right/centre, shot size, tilt); glasses specified only in shots 4/5/8, with "眼镜忽有忽无" in negatives; audio section lists all seven cut timestamps for beat alignment. Also shows template decay: the person section has dangling fragments ("脸部：完全按" — "face: completely according to [missing reference]") where reference placeholders were lost in posting/copying.
- **MV013 (reference-video person swap, @sinvlo233)** — the talking-head-relevant one: replace the person in a reference video with a named character ("冰茶", Iced Tea) from a character sheet as sole identity reference; source video governs only action/camera/rhythm/scene; front-camera selfie framing, focus locked on eyes/face, no sudden push/pull or jump cuts; dialogue beat placement; full audio-track replacement; negatives ban source identity, wrong language, lip mismatch. Contains a stray garbage line ("饿了吗的22l'") mid-prompt — evidence these are raw creator texts, typos included.
- **MV007 (floor-level selfie)** — see §3.4/§3.6; its usage notes are among the most practically valuable text in the repo (dual-reference generation, hair failure mode, -50→-16 LUFS audio fix).

### 4.2 Boyfriend POV (39, MV032–MV070)

Contents: almost entirely @7998l201's long-running series (episode numbers in titles reach 94, 108), plus one each from @noahvisualsx, @xiaocao, @sinvlo233, @chlovelyn, @kusaionara0303 (Japanese). All ~10 s, 9:16 (a few unstated). Settings: entryway, living room, balcony, night market, beach, rooftop, metro, snow. This is the repo's largest category and its most repetitive — after ~6 entries the marginal technique gain is small; the value is the format (§3.3) and the evolution from text-only heroine to named reference-locked heroine with voice spec.

Patterns: premise lock; distance-to-lens arc; one late line; gaze choreography; diegetic sound list; limits list; restraint clause. Early entries are longer and more literary (MV032, 963 chars); later reference-locked entries compress to ~500 chars because identity moves into the reference image (MV065).

Best examples:

- **MV032 (waiting at the door)** — fullest early form: 0–2 door opens, she turns from the wall and comes to meet "you"; 2–5 she stops close, hooks a finger in your collar and pulls you nearer, slow blink; 5–8 hand on shoulder, half-step closer, gaze eyes→lips→eyes; 8–10 whispered line "……怎么现在才回来呀" ("…why are you only back now"), lean-in, focus change on approach, end. Camera/sound/limits blocks as in §3.3.
- **MV065 (balcony sunset)** — compact late form: premise lock + named reference heroine + 3 beats + voice-casting spec + clean-line repeat + one-line negative summary. The template to copy for series production.
- **MV068 (@chlovelyn, candid entryway)** — a cautionary example: despite POV categorisation and metadata claiming 5 timed beats, the archived text is a still-image-style character/scene description (person, hairstyle, outfit, pose, environment, light/camera, list) with "iPhone 主摄普通拍照模式" (normal *photo* mode) and no action beats or dialogue. Either an image prompt slipped through curation or the video portion was not captured. Its descriptive blocks are still a good character-card example (messy bun with flyaways, unbuttoned shirt over dress, bare feet, phone in hand, lived-in set dressing: smart lock, switch panel, magazines and cup on the coffee table).

### 4.3 Selfie and vlog (28, MV071–MV098)

Contents: the most heterogeneous relevant category — front-camera selfie templates, white-wall outfit vlogs, DV home video, taxi back-seat selfie, bakery wink, Toronto "Vesper" lifestyle vlogs (MV096–MV097), Tang-dynasty vlog (MV098), Japanese daily-selfie scheduling instruction (MV088), image-to-video turn-and-smile (MV085–MV086). Lengths 3–30 s, mostly 9:16. Best source for phone-flaw vocabulary, talking-to-camera structure, and multi-location vlog scripting.

Patterns: front camera + arm's length stated; one-take vs jump-cut declared; beauty-filter stance declared; flaw stack (§3.6); dialogue in short casual lines with reaction beats (sip → pause → eyebrows → verdict line, MV096); front/rear camera switching as vlog grammar; small accident beat (crumbs on sweater) for spontaneity.

Best examples:

- **MV096 (Vesper Toronto café vlog, 20 s, @HuanAIart)** — best talking-vlog script in the repo. Structure: concept + character reference lock; location; outfit; hair/makeup; timed segments 0–4 selfie intro walking (line: "早上好！今天出来找家好喝的咖啡" — morning! out to find good coffee; wind blows hair across face, brushed away), 4–8 rear-camera café discovery (door bell, off-camera line), 8–13 coffee moment (barista pour, croissant close-up, hand places cup; selfie sip + reaction line "嗯！这个真的可以"), 13–17 crumb accident (glance down, laugh, brush off, "spontaneous and slightly embarrassed, not exaggerated"), 17–20 ending walk + sign-off line + turn phone outward to street. Closing blocks: filming style, performance ("never like a model performing for a commercial"), lighting per location, audio (Mandarin + lip-sync + café ambience list, no artificial narrator), realism/continuity, Avoid list. Note: 3,930 chars — just under the stated 4,000 API cap.
- **MV079 (white-wall front-camera, two parts, @BlockInsight214)** — best phone-flaw stack (§3.6) plus production method: part 1 face-closeup hard/jump cuts on drum hits, BPM 100–108; part 2 dance seeded from a screenshot of part 1's ending; face-shape anti-drift constraints; ffmpeg deshake workflow note. Also shows the "no dialogue, no lip-sync" declaration used when music carries the clip.
- **MV093 (deliberately bad selfie, @leaf_sanren)** — two-stage flawed-still → animate method (§3.6). Short (389 chars) and highly transferable to UGC authenticity.
- **MV075 (all-purpose phone selfie template, @NeonScribe07)** — minimal fill-in template, quoted in full because it is a template: "Smartphone selfie, 9:16, arm's length, handheld shake, autofocus breathing, wide-angle distortion. [Character: age, ethnicity, skin detail, hair, outfit]. She [action]. Window light from left slightly blown out, real skin no filter, iPhone-type noise. Blurred bedroom background. Audio: room tone, breathing. NEGATIVE: airbrushed skin, CGI, cartoon, perfect symmetry, studio light, text, watermark." (Bracketed parts are Vietnamese in the original.) Ends with the stray line "AI-generated selfie".
- **MV071 (old Beijing Friday morning, DV home video)** — era-flaw list + multi-stop errand narrative with two English lines ("Hello!", "Happy Friday!") + sound-only-ambience list + negative stack. Contains an internal inconsistency (Beijing setting, "首尔住宅区" — Seoul residential area — in the sound line), another raw-text artefact.
- **MV094 (front-camera vlog one take, English)** — compact clean form: format line, character, room, action paragraph (hand sweeps across lens motion-blurred; shy look-down; hair tuck; side-profile laugh; lean-in ending face filling frame), Camera line, Style line. Good model for a ~1,300-char English selfie prompt. Note it asks for shallow depth of field/background blur, opposite to the Chinese phone-realism school — genre choice again.

### 4.4 Dance (14, MV099–MV112)

Contents: white-wall hand-gesture dances, studio dances, qipao dances, Dunhuang group dance (two parts, 20 s), virtual-idol stage fancam. Mostly 8–12 s, 9:16. Transferable technique: tempo lock (§3.5), measured composition, support-leg/weight language, anti-metronome variation, real-time-speed rule, background-unchanged refrain.

Best examples: **MV111** (126 BPM tempo lock, composition measurements, per-phrase Avoid — §3.5; archived text appears to stop at 4 s); **MV099** (Chinese beat-grid form: eight 1.3 s beats, ISO noise, hair trailing, edge distortion, low-bitrate compression, "禁超清锐利禁电影级禁完美打光" — no ultra-sharp, no cinematic, no perfect lighting).

### 4.5 Fashion portrait (12, MV113–MV124)

Contents: car-show/event close portrait, studio portrait, extreme facial close-up, street portraits (Japan morning, ferry, night street). 6–15 s, 9:16. This is the repo's skin-realism and close-up camera category — the closest thing to product/beauty close-up technique.

Patterns: "refined but not perfect" face spec; itemised skin flaws; flash-photography logic; slow arc/orbit micro-camera around the face; 3-second beat grids for expression change; anti-influencer/anti-plastic negatives.

Best examples:

- **MV113 (car-show fashion portrait, @leaf_sanren)** — skin spec quoted in substance: visible pores, slight skin texture, slight foundation caking （卡粉）, faint acne marks, very shallow acne pits, under-eye fine lines, natural nose-wing/cheek undulation, lip lines, flyaway hairs; makeup "精致但不完美" (refined but imperfect). Lighting: directional key + very light fill + cool rim; 2–3 brief on-camera flashes allowed, each must behave like a real event photographer's flash (instant, face not blown out, skin detail survives, no strobing). Camera: five 3 s beats arcing around the face (eyes/nose → nose/lips → cheek/nose-wing → lips/chin → final arc ending on eyes+nose+half-lips, "suitable as a cover first frame"). Negatives include illogical flash strobing and readable text.
- **MV116 (Japanese, @fuji_ai_)** — same skin list in Japanese (pores clearly visible, faint texture, slight powder float, faint acne scars, shallow craters, under-eye wrinkles, lip vertical lines, flyaways) and avoid list (influencer feel, plastic-surgery face, plastic skin, over-retouching, heavy false lashes, strong highlight, anime feel). Archived text ends with "…" — explicitly truncated in the original post.
- **MV118 (extreme facial close-up, 15 s)** — micro-expression choreography: 25–40 cm camera distance, face 80–90% of frame, 85 mm f/2.0 look, five 3 s beats (eyes closed→open; gaze down; lips part 1–2 mm, breath; gaze returns, one slow blink; glance right, near-imperceptible smile). Realism controls: iris size stable, eyelid mechanics, lip texture preserved while parting, breath only slight shoulder/neck change, hair micro-movement only. The best "talking-head stillness" reference in the repo, minus dialogue.
- **MV124 (night-street portrait, @hellsing00fl, 4,640 chars)** — phone-realism portrait with operator character: off-screen operator walks backward/forward, irregular framing, small tilts, no gimbal/orbit/slow motion; frontal phone light + beauty-filter smoothing + occasional overexposure on close approach + low-light colour noise + compressed shadows; a 0.17 s turn-into-the-cut beat (3.60–3.77) hiding a hard cut at 3.77 s; `AUDIO — STRICTLY NO MUSIC`, wind/footsteps/rustle only. Exceeds the stated 4,000-char API cap.

### 4.6 Transitions and outfit changes (5, MV125–MV129)

Contents: fashion lookbook MV, hair-whip outfit change, phone makeover transition, stairwell hard-cut two-shot, Japanese shopping-street outfit switching. Small category, high technique density for UGC editing grammar.

Best example: **MV127 (phone makeover, concealed hard cut, @hellsing00fl, 6,063 chars)** — the repo's best transition spec. Core device: she grips a glass sliding door's vertical frame; frame passing close to lens + forward motion blur conceals one hard cut at ~3.90 s; match central screen position and downward head angle across the cut; daylight casual kitchen look → night red-lit evening look in the *same* kitchen geometry; explicitly no morph/dissolve/flash/particles, no transformation whoosh, no music. Continuity block: exactly one cut, identity and room layout consistent, believable hand contact with door. Negatives are failure-derived: duplicated spatula, residual apron after reveal, floating jewellery, changing kitchen geometry. Way over the API prompt cap — would need splitting/trimming for API use.

### 4.7 Chinese period and historical (23, MV130–MV151, MV205)

Contents: sword dance, ink-wash poetry, Tang banquet (45 s), two-swordswomen xianxia series (MV133–MV139, MV205), costume-romance series (MV140–MV145), animated Qingming scroll (43 s), one-take period film 35 mm, empress transmigration (55 s, 6 clips), Northern Song night-market POV (1 min), emperor POV (49.6 s), 11-shot swordsman. Skimmed for transferable technique only.

Transferable: series continuity systems (§3.7); Format lock/Master/Clip at 6-clip scale (MV148: identity blocks with wardrobe-changes-by-scene declared as part of the montage, lettered scenes A–F, per-clip Rhythm & Force / Emotion Arc / dialogue with timestamps / per-shot Avoid / whole-clip Avoid); POV direct-address (MV150 emperor POV, MV149 night-market POV); period negatives (no modern objects). Subject matter itself is not UGC-relevant.

### 4.8 Fantasy, animation and CG (14, MV152–MV165)

Contents: animated Van Gogh, slice-of-life anime cycling, xianxia fairy, silver queen, glowing koi cave, 3D orange-cat comedy template, chibi sisters, storyboard food characters, doodle figure in real architecture, ink swordsman, ice-dragon tamer. Skimmed.

Transferable: **MV158** bracket-template form — format line, `Story: [simple visual comedy with reversal]`, beat structure 0–2 hook / 2–6 goal / 6–11 escalation / 11–15 punchline, visual style, camera (reaction close-ups + wide for physical comedy), `Audio: [ambience/effects/voice/music]`, avoid list; usage note says the workflow was video-link-to-prompt tool first, then Muse, brackets swapped. Beat-grid storytelling (hook/goal/escalation/punchline) transfers directly to short UGC. MV160's storyboard-first approach is the other reusable idea.

### 4.9 Documentary and landscape (9, MV166–MV174)

Contents: rainy village fields, wilderness-build template, stormy mountain pass, Tibetan town/yak, herders, fishing port, Sahel dawn, Ethiopian elder close-up, ginkgo avenue. Mostly 10 s, 16:9 or 4:3.

Best example by far: **MV167 (wilderness-build universal template, @starkljm)** — the only true *method* document in the collection, structured as a reusable production system: (1) character-lock stills first (two: exterior + interior/completed), used as first-frame references; (2) single-shot prompt template with verbatim person/scene cards and "Motion only: [the shot's one action]"; (3) 6-shot ~60 s script structure — shot 1 hook with conflict in 3 s (POV + danger + rhetorical question), shots 2–5 problem→visible-solution chain, one thing per shot, shot 6 contrast ending; (4) consistency rules — one action + one camera move per shot (multi-action blurs, hands deform first), QA shots 1–2 before batching, subtitles in post, shorten complex hand close-ups rather than keep flawed takes; (5) voiceover workflow — mute generated audio, add narration separately, one line per shot. Almost all of this transfers to product/UGC series production.

### 4.10 ASMR (2, MV175–MV176)

Contents: pebble-cake cutting (MV175), Qing-palace rainy lotus pond (MV176). Transferable: sound-first specification — name the exact sounds to capture (shell crack, cake friction, bite), ban speech/music, keep the visual description short and material-focused ("材质真实，动作自然" — real materials, natural action), phone-capture feel in daylight. MV175 is also the nearest thing to a product-demo prompt: object introduced, handled, cut open to reveal interior, tasted, reaction laugh.

### 4.11 Cinematic and story (5, MV177–MV181)

Contents: tears-of-joy close-up, funny-animal remake, Osaka street dusk follow-shot, folk-singer small-theatre concert, morning café (5 s). Transferable: **MV177** shot-state specification — each of 6 shots written as start state → process → end state, fixed camera repeated per shot, close-up throughout; useful for expression-arc talking heads. Its tail shows auto-generated artefacts (camera sentence repeated six times; "Ambient sound (inferred from the image, not from an audio track)") suggesting part of the text came from a video-to-prompt tool rather than a human author.

### 4.12 Long-form and multi-clip scripts (11, MV182–MV192)

Contents: Halloween 30 s/3 clips, 90s Hong Kong action 60 s, iPhone lock-screen interaction 29 s, qipao mahjong 30 s/8 shots, Peach Blossom Spring animation script (6 min), Japanese nikujaga cooking film 60 s, Painted Skin 90 s, sci-fi comedy POV 59 s/6 clips, longboard downhill, giant-creature daydream 58 s, clock-tower warrior 59.3 s.

Transferable: clip chaining with repeated character bible + "continue" keyword (MV182, whose author also states the shared structure explicitly); Format lock/Master/Clip at scale (MV189: identity blocks including a voice-only character, lettered worlds, per-clip sound/rhythm/emotion/dialogue/avoid); runtime arithmetic (6 clips ≈ 59 s implies ~10 s generations stitched). Several archived texts cover only the first clip(s) of the stated total.

### 4.13 One-liners and chat instructions (12, MV193–MV204)

Contents: Mars survival 180 s, "Ayubowan" greeting, fairytale cycling, remake-by-link, replace-the-person, close-up selfie request, post-images-to-video, Song-ci series 60 s, reference-image 3-min trailer, Douyin remake ×10, Song-dynasty morning labour, "unprecedented motorcycle" (English). These are instructions to the Muse *agent*, not video prompts: e.g. MV202 in full (translated): "Based on this Douyin video's style and shot content, remake 10 videos in the same style" — usage note: send the benchmark video's share link first, then this sentence, publish the best of the ten. Transferable lesson: in an agentic product, the prompt can delegate shot-list writing, link-opening, and variant generation; none of it ports to a raw video API. Quality varies from clever workflow (MV202, MV199, MV197) to content-free (MV204).

## 5. Cross-cutting observations

- **Duration reality**: the overwhelming default is 10 s; 15/20/30 s entries are usually explicitly multi-part (two 10 s segments, three clips, screenshot chaining). Prompts asking for 45–60 s in one text are scripts for stitching, whatever they claim.
- **Aspect**: 9:16 dominates selfie/POV/dance/fashion; 16:9 for reference-sheet half, documentary, fantasy; occasional 4:3/3:4 (format-lock prompts preserving a source ratio).
- **Resolution/fps language is aspirational**: 4K/1080×1920/30 fps requests coexist with a stated 720p/24 fps API ceiling. In-app results linked in the README are mostly 720×1280 or 1280×720, some 1080×1920/1920×1080, a few odd sizes (1152×768, 576×1024) — suggesting output size follows reference/source geometry more than prompt text.
- **Identity first, negatives last** is near-universal in structured prompts; audio is specified before parameters; dialogue is quoted exactly and often repeated clean.
- **Restraint clauses** are a distinct device: "intimate but not exaggerated", "spontaneous, not exaggerated", "refined but not perfect", "no pose holds", "never like a model performing for a commercial". The best prompts define the performance ceiling as carefully as the floor.
- **Failure-derived negatives** (§3.10) and **usage notes admitting model weaknesses** (quiet audio, hair rendering, face narrowing, vidstab artefacts, English voiceover defaults) are the highest-signal text in the repo.

## 6. Marketing, filler, and low-quality flags

- The README API section (pricing, competitor comparison table, benchmark/telemetry claims, free-credit mention, quickstart) is vendor marketing. Numbers are unverified here and time-sensitive.
- Category tables and metadata are auto-generated in part; structure lines occasionally misdescribe the prompt (MV068 "5 timed beats" for a still-image-style text; MV075 "blocks: Audio" for a template).
- Raw creator text artefacts: stray garbage line (MV013), Beijing/Seoul inconsistency (MV071), dangling reference placeholders (MV015), trailing "…" truncation (MV116), repeated camera sentence + inferred-audio note (MV177), several long prompts covering only early clips of their stated runtime (MV111, MV148, MV189).
- Repetition: boyfriend-POV (39) and reference-sheet (31) categories contain many near-identical entries differing only in setting/outfit; period series similarly. The repo's value density is highest in MV001–MV031 (template), MV071–MV098 (selfie/vlog), MV113–MV129 (portrait/transitions), MV167, and the @sandmrk format-lock exemplars.
- No e-commerce/product-ad, testimonial, unboxing, or talking-head-explainer category exists; dialogue-heavy UGC technique must be assembled from MV013/MV065/MV096/MV167 parts.
- Subject-matter skew: predominantly glamorous young women in selfie/POV/dance/fashion contexts. Techniques transfer; casting/framing defaults should not be copied uncritically into general UGC recipes.

## 7. What was read for this extraction

README in full (intro, analysis, all 13 category tables, API section, method, licensing); LICENSE head (CC BY 4.0); full text of 32 prompt files spanning all 13 categories, weighted to selfie-vlog, boyfriend POV, multi-shot reference, fashion portrait, dance, and transitions: MV001, MV007, MV013, MV015, MV028, MV032, MV065, MV068, MV071, MV075, MV078, MV079, MV081, MV083, MV093, MV094, MV096, MV099, MV111, MV113, MV116, MV118, MV124, MV127, MV148, MV158, MV167, MV175, MV177, MV182, MV189, MV202. Remaining entries were surveyed via the README tables (titles, creators, lengths, aspects) and category patterns established from the sample; period/fantasy/dance entries beyond the sample were skimmed at table level for transferable technique. The starter Python quickstart was not executed and its code is not reproduced.
