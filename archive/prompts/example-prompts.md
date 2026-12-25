# Example Prompts — Curated Best Across Eight Muse Video Prompt Repos

Merged from the eight exhaustive source extractions in `../sources/`. This is a
selection, not an anthology: the genuinely best 45 examples for realistic
portrait / UGC prompting, organised by format. Prompt text is quoted (functional
text) or given as essential structure where the original runs to thousands of
characters; Chinese is translated with load-bearing fragments kept bilingual.
Analysis prose is paraphrased from the extractions.

**How to read each entry:** source repo + entry ID/name + creator where credited,
then the prompt or its essential structure, then *Why it works / what to steal*.

**Coverage and honesty notes up front**

- The corpus is heavily skewed: young East Asian women in selfie / boyfriend-POV /
fashion contexts dominate apimodels (205 prompts) and museaigen (117 entries).
The mechanics transfer; the casting, makeup and framing defaults should not be
copied uncritically into general UGC.
- Several "different" examples are the same underlying X-posted prompt harvested
twice — e.g. apimodels MV127 ≈ museaigen `red-lit-kitchen-makeover-transition`,
apimodels MV113 ≈ museaigen `auto-show-flash-close-up-fashion-portrait`,
apimodels MV032 ≈ masonmosen Case 1. They are listed once, with the duplicate
noted, because the second extraction often adds useful structure.
- Provenance varies. apimodels and museaigen prompts are creator-posted texts
(claims, not verified outputs; apimodels prompts belong to their creators,
curation CC BY 4.0). aprilwu1988 entries are templated library entries (MIT).
imaginevid cases are mostly maintainer reconstructions of official previews —
only its Cases 2, 3, 5 are exact official prompts. masonmosen, liangdabiao,
dichenxiang and realyoking are skills/methods with worked examples and case
cards, several with measured results — the most evidence-backed material here.
- Resolution/fps language in many prompts (1080×1920, 4K, 30 fps) is aspirational
quality-direction, not a literal parameter; stated platform ceilings are lower
(720p class). Treat those numbers as look-spec, not settings.
- **Weak formats across the corpus:** product UGC / talking-head sales exist
almost only in aprilwu1988 (and one imaginevid commercial with no person);
live-selling exists only in aprilwu1988's Chinese-only final block; sustained
dialogue talking-head is thin everywhere (one strong museaigen entry, fragments
elsewhere). Each weak section below says which entries to transplant technique
from.

---

## 1. Selfie vlog

The strongest format in the corpus. The shared grammar: front camera declared in
the first two sentences, arm geometry doing the work of a camera move, gaze
choreographed screen → object → screen, one location reveal caused by arm
extension, expression arc ending on a held gentle smile, and an Avoid list that
mirrors every locked item.

### 1.1 museaigen — `city-park-stroll-front-camera-selfie` (7,524 chars)

Structure: [Subject Appearance & Makeup] (elongated oval face, brow/eye position,
cheek taper, bare-face makeup, matte skin, fine texture; rule: eyeballs move
first) → [Hairstyle & Clothing] (centre part; hair shifts half a beat behind on
head turn; knit texture/creases) → [Park Setting, Lighting & Authentic
Smartphone Look] (bench/fence/red flowers left, walkway and pedestrians behind,
canopy daylight, shared ambient light, ordinary smartphone sharpness + motion
blur) → [First Frame & Camera Position] (eye height, very close, crown near top
edge, gaze slightly down at screen; **one distance change only**: arm extends to
arm's length, extreme close-up → head-to-chest, focal length consistent) →
[10-Second Continuous Action] beats 0.0–0.7 / 0.7–1.5 / 1.5–3.4 / 3.4–4.4
(single Mandarin line "这里真舒服。" — "It's so comfortable here" — jaw and
lip-sync starting and ending together) / 4.4–5.7 / 5.7–6.6 / 6.6–10.0 (lower
gaze, lift eyes, head tilt, gentle closed-lip smile held to end) → [Audio &
Character Consistency] (one line only, soft leaves + distant park ambience).

*Why it works / what to steal:* the best single specimen of glance anatomy plus
arm logic combined. Distance change is caused by the elbow, never zoom; gaze
targets are named objects (bench, flowerbed), not directions; looking *at the
screen* (slightly below lens) and *into the lens* are different beats; the smile
starts only after the gaze returns. Steal the section order wholesale for any
walking selfie.

### 1.2 museaigen — `gallery-milk-tea-face-lock-selfie` (two-segment, 4,669 chars EN)

The two-segment identity-binding template instantiated. Head (ZH):
两段使用同一张人物参考图，严格保持面部骨骼、眼距、鼻唇比例、发际线及身材比例一致。
首帧图负责场景、构图、姿态与环境光照。("Character consistency lock: both segments
use the same character reference image; strictly maintain facial bone structure,
eye spacing, nose-to-lip ratio, hairline and body proportions. The first-frame
image is responsible for scene, composition, pose and ambient lighting.")
Segment 1, gallery 8s: white walls, dark wood floor, track spotlights, paintings,
sculpture pedestals, red barrier ropes, scattered visitors; arm extends then
elbow bends closer; gaze to artwork first, head follows. Segment 2, milk-tea
shop: red posters, menu light boxes, two named drinks with condensation on a
light-grey wood table; chin on palm; holding hand extends/raises so the drinks
enter frame; customers move independently. Realism block: "Ordinary phone
front-camera direct output, 24–26mm equivalent wide angle, 720P, 30fps" （普通手机
前置直出，24—26mm等效广角，720P，30fps); subject and environment share exposure,
colour temperature and light direction; preserve natural pores, slight redness
around nostrils, light shadows under eyes, realistic skin diffuse reflection,
fine grain in shadows, slight motion blur, phone compression texture. Hard cut
at similar frontal framing; ambient sound only, voiceover/music in post.

*Why it works / what to steal:* the corpus's best template for >10s UGC built
from segments. Identity binding is repeated at the head of *each* segment, each
segment gets its own first-frame image for scene/composition/light while identity
stays global, and segment 1 ends / segment 2 begins on near-frontal framing so
the hard cut matches. The shared-exposure sentence is the anti-compositing clause:
the face must not be lit by a different light than the room.

### 1.3 museaigen — `cafe-selfie-iced-latte` (Tier-A short form, 2,072 chars)

> "Front-facing phone camera selfie video: she sits in a bright cafe, one arm
> fully extended holding the phone, that arm always at the left edge of frame,
> slight high angle, phone about one arm's length in front of her, subtle
> handheld shake. She gestures only with her free hand."

Then: cheek-rest opening, slow blinks → pick up latte, sip through straw looking
up from below → put cup back, swirl, ice shifts → glance at cake, pause, back to
camera → cheek-rest again, head tilt, faint smile appears → table props, cafe
background with other customers, soft bokeh → "Realistic front phone camera look,
slight grain, photorealistic. Avoid: third-person view, zoom in, zoom out, arm
holding phone disappearing, face deformation, face swap, facial feature changes,
face shape changes, exaggerated expression, laughing, large head turns, looking
down, sunglasses disappearing or deforming, face obstruction, cup blocking face
for too long, blurry face, extra hands, extra arms, deformed fingers, fingers
merging into face or cup, cup deformation, straw disappearing, ice disappearing,
cake deformation, fast or sudden movement, violent camera shake, light flicker,
cartoon, plastic skin, over-smoothing."

*Why it works / what to steal:* proof the short form can carry the whole grammar
in one paragraph — identity-lock opening, arm sentence, four beats, background
recession, Avoid list. Note the Avoid list mirrors the positive spec item by item:
every locked prop (cup, straw, ice, sunglasses) gets its disappearance/deformation
negative. That mirroring rule is more valuable than any individual item.

### 1.4 apimodels — MV096, Vesper Toronto café vlog, 20s (@HuanAIart)

Structure: concept + character reference lock ("Use Vesper's provided character
reference for her identity and body proportions. Never alter her identity";
outfit/hairstyle/makeup re-specified per episode) → location → outfit →
hair/makeup → timed segments: 0–4 selfie intro walking (line: "早上好！今天出来找家
好喝的咖啡" — "Morning! Out to find good coffee today"; wind blows hair across
face, brushed away), 4–8 rear-camera café discovery (door bell, off-camera line),
8–13 coffee moment (barista pour, croissant close-up, hand places cup; selfie sip
+ reaction line "嗯！这个真的可以" — "Mm! This one's actually good"), 13–17 crumb
accident (glance down, laugh, brush off, "spontaneous and slightly embarrassed,
not exaggerated"), 17–20 ending walk + sign-off line + turn phone outward to
street. Closing blocks: filming style, performance ("never like a model
performing for a commercial"), lighting per location, audio (Mandarin + lip-sync +
café ambience list — espresso machine, doorbell, quiet conversation, footsteps,
traffic, wind, laughter — no artificial narrator), realism/continuity, Avoid list.

*Why it works / what to steal:* the best talking-vlog script in apimodels, and one
of the few with real dialogue structure: short casual lines with reaction beats
(sip → pause → eyebrows → verdict line), front/rear camera switching as vlog
grammar, and a small accident beat (crumbs on sweater) for spontaneity. The
restraint clause — performance ceiling defined as carefully as the floor — recurs
in all the best prompts in this corpus.

### 1.5 apimodels — MV093, deliberately bad selfie (@leaf_sanren, 389 chars)

Two stages. Stage 1 generates a still: front-camera snapshot with no subject
intent, slight motion blur, uneven light, slight overexposure, awkward slightly-low
angle, messy composition, cluttered car back seat. Stage 2 animates that still:
same person/car/hoodie, half-face to lens, shy smile, hair touch, look out window,
car pulls away, real street sliding past, real in-car ambient sound and voice.

*Why it works / what to steal:* generate the flawed *frame* first, then animate it,
rather than asking the video model to invent flaws and motion simultaneously. The
single most transferable authenticity trick in apimodels, and it is short. Pairs
with MV079's flaw stack (beauty filter + shadow grain/colour noise + motion
trailing + focus breathing + rolling shutter + exposure/white-balance pumping +
noise-reduction smear + compression blocks + deliberate 720p ceiling, then
"禁止：文字水印、全程锐利、HDR、影棚精修" — no watermark, no sharpness throughout,
no HDR, no studio retouching) for the vocabulary of phone flaws named one by one.

### 1.6 aprilwu1988 — MP065, selfie vlog: morning routine

ZH core: 竖屏9:16，全片10秒。自拍Vlog视角：人物手持手机自拍，镜头即手机视角，
以参考图为准：长相、发型、浅灰睡衣全片一致。("Vertical 9:16, 10 seconds.
Selfie-vlog perspective: the person films herself with a phone; the lens is the
phone's view. Per the reference image: face, hairstyle and light-grey pajamas
consistent throughout.") 24mm f/2.0 front-camera equivalent, eye height, person
centred slightly high, slight handheld shake, 真实生活感 (true-to-life feel).
Beats: 0–3s just waking, greeting the lens, rubbing sleepy eyes and stretching;
4–6s washing up, squeezing toothpaste, water splashing; 7–10s at the table
holding up coffee and toast, peace sign, smile.

*Why it works / what to steal:* keep the camera definition ("the lens is the
phone's view") and the greet → activity → sign-off beat shape; discard the
ring-light / slight-smoothing boilerplate pasted after it in the Chinese, which
contradicts the format. aprilwu1988 is a skeleton-and-failure-list source, not a
skin source — its default face is clean, luminous, centred and freeze-ended.

**Also worth mining:** apimodels MV075 (@NeonScribe07), the minimal fill-in selfie
template — "Smartphone selfie, 9:16, arm's length, handheld shake, autofocus
breathing, wide-angle distortion. [Character: age, ethnicity, skin detail, hair,
outfit]. She [action]. Window light from left slightly blown out, real skin no
filter, iPhone-type noise. Blurred bedroom background. Audio: room tone,
breathing. NEGATIVE: airbrushed skin, CGI, cartoon, perfect symmetry, studio
light, text, watermark." And museaigen
`overhead-chin-rest-selfie-micro-expression-closeup`, a 7s per-second
micro-expression script (eyelids, lips, brows, finger position only; face ~60% of
upper frame height; "no push/pull/pan/tilt/zoom… No waving, no standing, no
turning") — the extreme end of facial choreography, useful as a fragment bank for
blink/lip phrasing rather than as a whole prompt.

---

## 2. Talking head / talking-to-camera

Thin across the corpus: most selfie/POV prompts are silent or one-line. The
entries below are the exceptions, plus the two method sources (dichenxiang,
realyoking) that actually specify dialogue discipline.

### 2.1 museaigen — `close-up-chat` (3,591 chars)

Opening: "She immediately takes action and speaks at the start, without any static
waiting. She proactively moves closer to the camera, as if chatting face-to-face
with the audience… avoiding prolonged silent smiles in the latter half." Dialogue
quoted exactly; delivery rules: standard Mandarin without regional or foreign
accent, "Do not swallow words, omit words, repeat words, or add extra dialogue…
only brief natural pauses between sentences, avoiding word-by-word pauses or
deliberate emphasis"; voice "soft, approachable, slightly playful, avoids muffled
breathiness". Beats: 0–1 lean-in completing half-body → close-up / 1–4 sentence 1 /
4–6.5 sentence 2, expectation in eyes/brows / 6.5–9.5 sentence 3, tone inquiry →
honesty / 9.5–10 brief relaxed smile, do not drag ending. Camera fixed; distance
change by subject movement, no retreat to half-body; hands must not obscure face;
breathing/blinking/micro-expressions with speech; no held smile. Single voice, no
music/subtitles/watermarks. Anti-mechanical-timing clause: "The time frame is only
a rhythmic reference; prioritize delivering the lines completely and fluently.
Avoid mechanically timing the shots, deliberately slowing down, and avoiding
leaving several seconds of silence after finishing too early."

*Why it works / what to steal:* the only fully worked talking-head in museaigen.
Three steals: speak from frame one (kills the static-opening habit), distance by
leaning not zooming, and the explicit clause that timing serves speech, not vice
versa. The delivery negatives (swallow/omit/repeat/add words) are the speech
equivalent of failure-derived visual negatives.

### 2.2 apimodels — MV013, reference-video person swap (@sinvlo233)

Replace the person in a reference video with a named character ("冰茶", Iced Tea)
from a character sheet as sole identity reference; the source video governs only
action/camera/rhythm/scene. Front-camera selfie framing, focus locked on eyes/face,
no sudden push/pull or jump cuts. Eight beats over 10.11s with centisecond
boundaries (00.00–00.80, 00.80–01.80, … 09.40–10.11) reverse-engineered from the
source; dialogue placed in a specific window (06.20–08.00 she turns back and
starts speaking; 08.00–09.40 leans in and finishes the line; final beat holds the
smile, no transition). Audio: completely replace the source track, keep none of
the original voice; if the tool cannot replace audio, generate silent and add
voice + lip-sync separately. Voice spec: standard Mandarin, no language mixing,
lip-sync frame-accurate. Negatives ban source identity, wrong/mixed language, lip
mismatch, background music, deliberate sexualisation.

*Why it works / what to steal:* the division-of-labour principle at its cleanest —
identity reference owns who, source video owns how it moves, and the prompt says
which is which. Also the audio-replacement instruction with its silent fallback:
an honest workflow branch instead of hoping. (The archived text contains a stray
garbage line — raw creator text, typos included; clean before reuse.)

### 2.3 masonmosen — Cases 2+3, Yiqing vs Xiaoxiao talking heads (measured pair)

Case 2: night bedroom, character seated on sofa facing camera delivering lines,
reference image of Yiqing plus strong face-lock incantation at the prompt head:
"视频中的人物必须是参考图中的同一人。脸型、五官、眉眼间距、鼻唇比例、脸部轮廓与
参考图严格一致，全程不得漂移、不得变成另一张脸、不得网红脸化。以参考图的人脸
身份为最高优先级。" ("The person must be the same person as in the reference image.
Face shape, features, brow–eye spacing, nose–lip proportions and facial contour
strictly match; no drift, no becoming a different face, no influencer-face
beautification. Reference facial identity is highest priority.") Result: closer
than no-instruction, still judged "doesn't look like her"; accent mediocre.
Case 3: same scene, text-only, character renamed "Xiaoxiao" （晓晓）, line
"大家好，我是晓晓……" ("Hi everyone, I'm Xiaoxiao…"). Result: natural face, no
skin-smoothing, setting correct.

*Why it works / what to steal:* a measured negative/positive pair. When you do
not need a specific real person, text-only generation is *more* consistent — the
model free-associates instead of fighting a reference. The incantation is worth
keeping as "better than nothing" （聊胜于无）, attached at the start, but it improves
rather than solves. Talking-head variant rules from the same skill: gaze into
lens, state explicitly "非自拍，画面中不出现相机/手机" ("not a selfie; no
camera/phone appears in frame"), lines in quotation marks with tone and
sentence-final intonation specified, lip-sync requirement stated separately:
"（声音与画面同步，口型与台词对齐，无文字叠加）".

### 2.4 dichenxiang — Mode A multi-shot dialogue template (Lin Xi noodle shop)

```text
[全局头：30秒 16:9 写实电影质感，普通话对白。林溪来自 @Image1，整个场景发生在
@Image2 的雨夜面馆。]
1. [0–8s] 景别与机位 + 主体动作 + 说话神态与精准台词："……" + 触碰拟音
2. [8–18s] 切镜/推进 + 人物反应与动作变化 + 台词："……"
3. [18–30s] 收尾构图 + 情绪落点与镜头余韵
Sound: 贴近干爽的人声对白、具体环境声与拟音，无背景音乐。
```

("[Global header: 30s, 16:9, realistic cinematic texture, Mandarin dialogue. Lin Xi
comes from @Image1; the whole scene takes place in the rainy-night noodle shop in
@Image2.] 1. [0–8s] shot size + camera position + subject action + speaking
expression and exact line + contact foley… Sound: close, dry dialogue voice,
specific ambience and foley, no background music.") Worked line binding:
"林溪低头搅拌咖啡，语气平淡地说：'我把车卖了。'" ("Lin Xi looks down, stirring her
coffee, and says flatly: 'I sold the car.'") Shot-count guidance: each shot ≥3s;
15s → 2–4 shots, 30s → 3–6 shots, one core action per shot. Language and accent
declared in the header; each line written exactly once, bound to speaker + tone;
silence guards "无对白 / no speech", "无背景音乐 / no music" when unwanted,
because the model may invent speech otherwise.

*Why it works / what to steal:* the cleanest dialogue architecture in the corpus —
global header (format + language + reference division), numbered timecoded beats
with the line inside the beat at the speaking moment, closing soundscape line.
Note the direct conflict with apimodels' clean-line repetition trick (§3.1):
dichenxiang and liangdabiao both warn a line written twice may be spoken twice.
For Muse specifically, follow the write-once rule; repetition is a Seedance-era
habit from the boyfriend-POV series.

### 2.5 realyoking — worked script example, India street comedy (20s, 2 parts)

Character: 時因 (Si-yan) — glasses always on, school uniform, teenage boy,
medium-high bright voice, Hong Kong Cantonese, fast and cheerful. Place: busy
India street, tuk-tuks, Hindi signs, bright daylight. Timed shot list, every row
with camera movement （運鏡）, exact dialogue and sound: 0:00–0:03 selfie close-up
handheld sway, grins, 「Yo！大家好，我而家喺印度！」("Yo! Hi everyone, I'm in India
right now!"), street noise; 0:03–0:06 slow push-in, smile fades, 「聽講呢度啲人好
熱情……咦？」("I heard people here are really warm…… huh?"); 0:06–0:10 whip pan to
static wide, kids rush in, 「擦鞋！擦鞋！」("Shoe shine! Shoe shine!"); 0:10–0:14
medium slight handheld, hands up, 「喂唔使啦，我對鞋新買㗎！」("Hey, no need — my
shoes are brand new!"); 0:14–0:17 push-in on kids' hands, 「擦完啦！一百蚊，俾錢！」
("Done shining! A hundred dollars, pay up!"); 0:17–0:20 close-up static, deadpan
into camera, 「……真係好熱情。」("……Really *so* warm."). Production note: part
boundary at the 0:10 beat boundary, not mid-line; captions burned in post; end
check same face/glasses/uniform/street, voice consistent.

*Why it works / what to steal:* script-first discipline — whole timed shot list
with dialogue, timing *and* camera movement approved before any generation; beats
of 3–4s, one short line per beat, crowd lines kept to 2–4 repeated words,
setup → escalation → deadpan callback structure, numbers spelled as spoken
（一百蚊 not $100), 0.5s breathing room at part boundaries. The per-clip formula
that compiles each row: shot size + angle + protagonist with continuity anchors +
setting + aspect; timing line; speech line (language + accent + verbatim voice
profile + exact lines + pronunciation guide); one camera movement with start →
end framing; specific lighting; style anchor; ambient sound bed; Must keep;
Intentional change; Avoid.

---

## 3. POV (boyfriend POV and other)

Two camera grammars the corpus keeps separate and reusers constantly confuse:
**strict first-person** (camera = his eyes, he never appears, hand/forearm only at
frame edge, voice/laughter off-screen) and **co-selfie edge framing** (he holds
the phone front-facing, visible as sleeve/shoulder/jaw at the right edge, heroine
left-to-centre ~70% of frame). Pick one and declare it in its own paragraph.

### 3.1 apimodels — MV032, waiting at the door (fullest early form, @7998l201 series)

Beats: 0–2 door opens, she turns from the wall and comes to meet "you"; 2–5 she
stops close, hooks a finger in your collar and pulls you nearer, slow blink; 5–8
hand on shoulder, half-step closer, gaze path eyes → lips → eyes; 8–10 whispered
line "……怎么现在才回来呀" ("…why are you only back now"), lean-in, natural focus
change on approach, end mid-approach. Camera identity: iPhone main camera, normal
video mode, real handheld shake, slight auto-exposure and focus breathing;
explicitly no gimbal feel, no big push/pull, no orbit, no slow motion. Performance
block: emotional thesis in one sentence — 核心是"终于等到你，气你但又想贴着你"
("the core is 'finally you're back; annoyed at you but wanting to be close'") —
plus gaze behaviour (locks onto lens, slow blink, eye-tail lift) and restraint
clause. Environment dynamics: fabric and flyaway hair moving with the approach,
keys/phone catching real reflections, warm light stable. Sound itemised diegetic:
door, keys rustling, air-conditioner noise floor, bare feet on wood, fabric
friction, breath at close range; the line "clear, breathy, with a trailing
upturned ending". (masonmosen Case 1 is the same scenario run as a measured
experiment: v1 door-opening logic wrong, v2 smooth — action causal order must be
spelled out.)

*Why it works / what to steal:* distance-to-lens choreographed as the emotional
arc; exactly one line, late; diegetic sound list instead of "ambient sound". The
one-sentence emotional thesis beats a list of facial actions. Transferable core
for any POV/talking-to-camera UGC: define whose eyes the camera is, forbid that
person appearing, choreograph approach, one late line, itemised sound.

### 3.2 apimodels — MV065, balcony sunset (compact late/series form)

Premise lock verbatim pattern: "严格第一人称男友POV（镜头=男友眼睛，男友绝不入镜）。
竖屏9:16，约10秒，一镜到底无剪辑。" ("Strict first-person boyfriend POV — camera =
boyfriend's eyes, boyfriend never enters frame. Vertical 9:16, ~10s, one take, no
cuts.") Named reference heroine: "人物锁定角色参考图：林晚棠" (character locked to
reference image: Lin Wantang) with fixed beauty description repeated across
episodes; three beats (0–2 / 2–5 / 5–10); voice-casting spec (standard Mandarin,
professional voice-actor level, slowed pace, 严禁机械腔 — no mechanical tone —
lip-sync frame-accurate); clean line repeated separately as 干净台词："…"; one-line
negative summary. ~500 chars, because identity has moved into the reference image.

*Why it works / what to steal:* the template to copy for series production —
premise lock + named reference + fixed paragraph + only plot/location swaps per
episode. Two cautions: the clean-line repetition conflicts with dichenxiang/
liangdabiao write-once guidance (§2.4), and masonmosen's measured verdict is that
reference likeness on built-in Muse Video is weak, so the fixed paragraph must be
reused character-for-character as the real continuity device.

### 3.3 museaigen — `late-night-rock-paper-scissors-pov` (strict POV interaction, 3,944 chars)

"[Strict Perspective Rule: strict first-person POV throughout; the camera is the
boyfriend's eyes, the boyfriend himself never appears in frame, only his voice and
laughter can be heard.]" Beats 0–2 / 2–5 / 5–8 / 8–10 with exact dialogue; hand
throws specified per round (paper vs rock, scissors vs paper, rock vs paper);
camera sitting down with gentle sway; winning hand waved in front of camera;
sore-loser hand-grab; off-screen low chuckling line; whispered final line "peel
shrimp for me for the rest of our lives"; palm covering lens to end in
laughter/darkness. Performance: "cycling through four beats — excited, smug,
playfully cheating, and shy. Intimacy comes from hand-game interaction, leaning
close to the lens, and the final sweet confession." Camera: "iPhone main camera
standard video mode, genuine handheld feel at seated eye level, subtle shake and
focus breathing, slight follow-through motion on the throws, one continuous
10-second single take with no cuts. No gimbal smoothness, big zooms/pushes,
orbiting shots, or slow motion." Constraints include hand integrity ("frequent
hand visibility, strictly no deformed fingers, extra fingers, or distorted hands")
and POV guardrails (no exaggerated posing, no chest/leg close-ups).

*Why it works / what to steal:* the operator has a body — sitting sway, follow-
through on throws, nodding at the whispered line, palm-cover ending. Handheld is
never just "shake": wrist drift, walking bob, lagging recentering, chasing a hand
then catching up. Also the short strict-POV form, `riverside-evening-breeze-pov-lean`
(1,370 chars): hair tuck profile → camera closer, turn + smile → forearm enters to
hold windblown hair, head leans beside camera on his shoulder → watch river
together, whisper "This is so nice", camera subtly nods; river breeze, lapping
water; no subtitles/watermarks/logos.

### 3.4 museaigen — `boyfriend-pov-amusement-park-campus-date` (two-segment co-selfie, 5,629 chars)

Same two-segment architecture as §1.2 with POV camera. Segment 1, amusement park
8s: carousel, red-green decorations, gold carvings, warm bulbs, red fences,
balloons, passing visitors; boyfriend at right edge (olive-green sleeve/shoulder/
forearm/side profile), heroine left-to-centre waist-up, phone slightly above eye
level; cheek-support pose, gaze left first then head, sunlight briefly on
hair/cheek + squint, fingers slide cheek → chin, gaze returns. Segment 2, campus
9s: plane trees, willows, red-brick vine buildings, bulletin boards, bicycles,
students with backpacks; dark-blue sleeve + backpack strap (sleeve colour change
marks time/outfit change while identity holds); textbooks held to chest, look down
at books, adjust arms, look at passing classmates, dappled light sweep + squint,
brief look at phone then forward. Realism block: 24–26mm, 720P, 30fps, walking
bob/wrist drift/motion blur/exposure change, shared light, pores/nostril
redness/under-eye shadow/diffuse reflection, hair-shadow noise, clothing
wrinkles/gravity. Negatives add "creepy smiles, continuously staring at the
camera, limb clipping, book deformation". Hard cut at 8s; ambient only.

*Why it works / what to steal:* co-selfie geometry done properly — her share of
frame, his edge presence, sleeve as continuity/change marker — plus light events
(sun sweep + squint) as realism beats rather than grade words. Background extras
directed: independent trajectories, not looking at camera, blurred but recognisable.

### 3.5 aprilwu1988 — MP053, boyfriend POV: kitchen

ZH: 第一人称男友视角：男友全程不入镜，只偶尔出现手或前臂。女主以参考图为准：
长相、发型、碎花围裙全片一致。("First-person boyfriend POV: the boyfriend never
appears, only an occasional hand or forearm. The heroine per reference image: face,
hairstyle, floral apron consistent throughout.") 28mm f/2.0 first-person, eye-height
handheld slight shake. Beats: 0–2s she chops, knife work clean; 3–5s boyfriend's
hand passes a tomato, she takes it and smiles; 6–8s she tastes a bite, eyes curve,
nods approval. Sound: chopping, oil sizzling, soft laughter; no dialogue, only
laughter and room sound. Avoid: boyfriend on camera, face/outfit changes, deformed
limbs, flicker, watermarks/subtitles.

*Why it works / what to steal:* the fix is the lesson — if the boyfriend appears,
rewrite him as only a hand or forearm and **delete all full-body/face description
of him**. Subtraction as a prompting move. masonmosen Case 6 (rooftop sunset POV)
is the measured counterpart: under a weak constraint the boyfriend's denim-jacket
shoulder filled much of frame at 5s/8s; key constraints must be strong constraints
in their own separate paragraph, or the model ignores them.

### 3.6 imaginevid — Case 5, Night Walk Beside a Half-Frozen Pond (exact official prompt, Meta AI @AIatMeta)

> "First-person point of view strolling along the edge of a small half-frozen pond
> in a snowy suburban park at night. Snow-dusted reeds and cattails line the bank;
> fresh snow falls gently. Warm orange lamplight reflects softly on the dark open
> water. Serene and peaceful, with quiet nature sounds: the faint trickle of
> unfrozen water, a soft breeze through the reeds, distant snow-muffled stillness,
> and gentle footsteps in the snow. Natural handheld walking camera, cinematic,
> meditative."

*Why it works / what to steal:* non-romantic POV carried by gait, reflections and
layered quiet ambience rather than camera moves — the prompt has almost no move
verbs beyond strolling. One warm/cold colour contrast (orange lamplight on dark
water); mood words allowed *because* the observable details are already specified.
The transplant for product POV: hands, surface contact sounds and reflections do
the immersion work.

---

## 4. Fashion close-up / portrait

Skin realism and close-up camera live here — the closest thing in apimodels and
museaigen to beauty/product close-up technique. Shared grammar: "refined but not
perfect" face spec, itemised skin flaws, flash-photography logic, slow arc/orbit
micro-camera, 3-second beat grids, anti-influencer/anti-plastic negatives.

### 4.1 museaigen — `snowfield-white-beret-slow-glance-back` (1,877 chars, quoted in full)

> "9:16 continuous shot, real-time, with natural, slow movement. Use the earliest
> original vertical first frame generated in this chat as frame zero and as the
> character identity reference. The same adult woman wearing a white beret, a white
> knit scarf, twin black braids, and a blue wool coat, in the same snowfield,
> wooden cabin, and cold blue light. The existing first frame is a medium close-up
> with her body angled toward the viewer's left and her head turned back toward the
> camera. From 0–1.7s, at the pace of natural breathing, she slowly turns her
> shoulders and chin together toward the viewer's left by about 40 degrees — the
> gaze moves first, the face and shoulders follow, with a soft expression,
> revealing at most the side of her face. Around 1.7s the turn blends smoothly;
> then from 1.7–3.8s she slowly turns her shoulders and face back toward the
> camera while the camera operator steadily and evenly moves in by half a step to
> one full step. Her full face gradually drifts toward center, eyes around the
> upper third of the frame, the face in close-up taking up about two-thirds of the
> frame width, the white hat near the top of frame, the white scarf filling the
> lower part of the frame, holding a faint smile. Her white-gloved hands may come
> slightly toward the lower edge of the scarf with her arms, lifting and lowering
> slowly, never covering her face. From 4s onward, hold the continuing composition:
> faint smile, natural blinking, breathing… Throughout, absolutely no full turn of
> the back, no spinning head toss, no bouncy or stop-start motion, no teleporting,
> no whip pans, no fast push-in, no speed ramps, no cuts, no subtitles, and no
> music."

*Why it works / what to steal:* glance geometry in prose — turn angle in degrees,
operator movement in steps, face share as a fraction of frame width, eyes at upper
third, hands given a permitted zone and a forbidden one. Composition percentages
instead of "close-up" is the corpus-wide upgrade; this is its most readable form.

### 4.2 apimodels MV113 / museaigen `auto-show-flash-close-up-fashion-portrait` (@leaf_sanren; same prompt harvested twice)

Skin spec in substance: visible pores, slight skin texture, slight foundation
caking （卡粉）, faint acne marks, very shallow acne pits, under-eye fine lines,
natural nose-wing/cheek undulation, lip lines, flyaway hairs; makeup 精致但不完美
("refined but imperfect"). Lighting: directional key + very light fill + cool rim;
2–3 brief on-camera flashes allowed, each behaving like a real event photographer's
flash — instant, face not blown out, skin detail survives, no strobing. Camera:
five 3s beats arcing around the face (eyes/nose → nose/lips → cheek/nose-wing →
lips/chin → final arc ending on eyes+nose+half-lips, "suitable as a cover first
frame"). Negatives: "cartoon look, CG look, plastic skin, over-smoothing, heavy
beauty filter, distorted features, misaligned eyes, waxy skin, overexposure,
illogical flash strobing, facial jitter, low resolution, low-quality hair strands,
exaggerated filters, influencer-surgery face, overly heavy false lashes, heavy
makeup, shaky camera, limb distortion, cluttered background, readable text,
subtitles, stickers, watermarks."

*Why it works / what to steal:* the canonical skin-imperfection inventory — never
"realistic skin" alone, always named flaws — plus light *events* (flash pulse that
immediately subsides) with physics attached. The anti-influencer spec is explicit:
"No influencer look, no exaggerated cosmetic-surgery features… Not an influencer
selfie, not a livestream aesthetic, not overly smoothed K-beauty retouching."
Transplant the inventory directly into beauty UGC close-ups.

### 4.3 apimodels — MV118, extreme facial close-up, 15s

Micro-expression choreography: 25–40 cm camera distance, face 80–90% of frame,
85mm f/2.0 look, five 3s beats (eyes closed → open; gaze down; lips part 1–2 mm,
breath; gaze returns, one slow blink; glance right, near-imperceptible smile).
Realism controls: iris size stable, eyelid mechanics, lip texture preserved while
parting, breath only slight shoulder/neck change, hair micro-movement only.

*Why it works / what to steal:* the best "talking-head stillness" reference in
apimodels, minus dialogue — measurable amplitudes (1–2 mm lip part, face-share
percentage, centimetre distance) instead of "subtle". Pair with liangdabiao's blink
anatomy (§4.5) when a close-up must stay alive without performing.

### 4.4 museaigen — `subway-car-realistic-storyboard-short` (split sheet + storyboard, 6,246 chars)

Character block: "Face: strictly follow the left-side headshot in the reference
image. Facial features, face shape, hairstyle, and hair color must match the
headshot, and every shot must keep the same face… Clothing and body: strictly
follow the right-side three-view reference, including outfit style, colors,
accessories, shoes, and body proportions. The outfit from the original video is
only a fallback when no reference is available: [fallback outfit list].
Consistency: the face and outfit must remain unchanged across all 5 shots." Scene:
white interior, vertical grab poles, yellow-black warning strips, door signage;
passengers unposed, not looking at camera （乘客都是自然状态，不看镜头）; white
fluorescent ceiling light, even bright, cool white; all shots handheld smartphone,
eye-level or slightly low, vertical. Storyboard: 5 shots + supplement, sub-second
beats (shots at 0.00–1.97 / 1.97–3.37 / 3.37–5.33 / 5.33–7.27 / 7.27–8.73,
supplement 8.73–10.00; "cut points at 1.97, 3.37, 5.33, and 7.27 s land on the
music beat"), each shot re-specifying camera position, subject screen position,
foreground/background extras, prop state (bag on lap / on shoulder / on floor, milk
tea in left hand). Parameters: "10.00 s, 9:16 vertical, 1080×1920, 30 fps."
Negative: "face swap, facial distortion, hairstyle change, outfit color or style
change, missing work badge, extra fingers, twisted limbs, abnormal leg proportions,
passersby looking at the camera, deformed passerby faces, flickering, text
watermark, background distortion, subway car structure errors."

*Why it works / what to steal:* the split reference sheet — never say "use the
reference", assign each zone a job and forbid it the other jobs; text outfit
explicitly demoted to fallback. Also: transitions are timed entries, a "hold" beat
is written rather than left as dead time, the final supplement beat fills duration
without inventing action, and extras are directed (occupied, independent
trajectories, never looking at lens). apimodels MV028 (@qingshuzuo) is the cleanest
statement of the same sheet; MV015 (@beizhi606) the densest choreography (8 shots,
2 timed whip-blur transitions, seven cut timestamps listed for beat alignment,
glasses specified only in shots 4/5/8 with 眼镜忽有忽无 — "glasses appearing and
disappearing" — in negatives).

### 4.5 liangdabiao — worked example, grey-green wall side-shoulder portrait (9.00s @ 24fps)

Master control: "以首帧图为第一帧，生成一条时长严格为 9.00 秒的真人质感视频。9:16
竖屏，24 fps，共 216 帧，画幅以 720 × 1280 为基准。一镜到底，固定机位，拍摄首帧中
这位黑色长直发、穿米白色缎面吊带的年轻女性的胸像特写。" ("Using the first-frame
image as the first frame, generate a real-person-texture video of strictly 9.00
seconds. 9:16 vertical, 24 fps, 216 frames, 720×1280 basis. One continuous take,
fixed camera, bust close-up of this young woman with black long straight hair
wearing an off-white satin camisole" — identifying label contains only hairstyle/
clothing, no feature adjectives.) Composition with coordinates measured from that
frame (near iris ≈50%/25%, far iris ≈26%/29%, nose tip ≈38%/36%, lip centre
≈43%/43%, earring ≈84%/36%); one window light upper frame-right; diagonal
soft-edged bright patch on neck/collarbone **fixed in space**, deforming slightly
with body rise/fall, not moving with her; catchlight moving slightly with eyeball
rotation, covered by upper lid on closure. Performance segments with frame-aligned
irregular beats: `0.00-1.54 秒 | 侧眼看着镜头` (side-eye at camera) → `1.54-2.58 秒 |
视线垂向画面左下方` (gaze drops; eyeballs move at 1.54, head not yet; short blink
closed 1.67, reopened 1.83 with gaze already dropped) → `2.58-4.17 秒` head
micro-turns frame-left, chin tucks, hair slides half a beat late at 3.04, shallow
blink narrowed to a slit with pupil colour visible 3.67 → `4.17-6.12 秒` slow
eye-close (closed 5.12, held to 5.38, lower iris revealed first on reopening) →
`6.12-7.88 秒` gaze lifts to camera first, head returns after → `7.88-9.00 秒 |
侧眼看着镜头` (heading echoes opening; video ends at 9.00 mid-recovery of a blink).
Blink closures at 1.67 / 3.67 / 5.12 / 6.33 / 8.92 — irregular spacing, three blink
types. Negatives: ~50-item dynamic list trimmed to this frame (strap slips, strap
position changes, satin turns matte added; base includes 光斑跟着人移动 "light patch
moving with the person", 虹膜贴图跳动 "iris texture jumping", 眼睑闭合时虹膜浮在
表面 "iris floating on the surface when lids close").

*Why it works / what to steal:* the most rigorous portrait method in the corpus.
Core rules: write **not one word** about facial features by default (text overrides
image and causes face-swap); physical facts over adjectives; lag chain gaze →
head → hair tips/accessories → residual settling; anatomical blink writing
(upper-lid-led, fold flattening/re-folding, first-instant lower-iris reveal);
one light source derived everywhere; preserve skin, don't invent marks that aren't
in the frame; negatives name real glitches one by one and close the loop with the
body. Caveat: its "mouth closed, fixed camera, very small motion" are that clip's
settings, and its historical mouth/expression bans were explicitly removed from
the current method because they prohibit dialogue — do not copy those.
---

## 5. E-commerce / talking-head sales / live-selling

**Weak across the corpus — aprilwu1988 is effectively the only source.** apimodels
has no e-commerce/product/UGC-ad category at all; museaigen's product coverage is
one 57-char stub. What follows is aprilwu1988's selling grammar, which is strong
on structure and failure avoidance and weak on skin/voice realism: borrow the
skeleton, layer imperfection and voice design from §§1–4. Its talking-head format
is a strict three-beat structure: 0–4s hook + product in hand (audience call-out +
personal-use claim + verdict, one short line) → 4–8s demo on camera (claim shown,
not repeated) → 8–12s verdict + CTA + freeze (one spec number maximum, audience
named again, product raised). Camera 35mm f/2.0 eye/chest height, static medium
with slight handheld feel, push in only for the demo beat.

### 5.1 aprilwu1988 — MP014, UGC talking-head: blush (best talking-head entry)

ZH: 画幅9:16竖屏，时长12秒，全片锁定同一主体、同一场景，不换人、不换产品、不跳
背景。主体：女生手持一块[腮红]，以参考图为准，色号[蜜桃色]，对镜口播，妆容自然。
场景：卧室梳妆台，背景虚化，台面只留腮红与一支刷子。光线：柔和环形灯光4800K正面
打亮面部，眼神光清晰，肤色红润。运镜：35mm f/2.0前置自拍视角，轻微手持感，机位与
眼睛齐平。分镜动作：0-4秒人物举起产品打招呼，台词：姐妹们，这个腮红我挖到宝了；
4-8秒上脸试色，手指点涂晕染；8-12秒展示妆效，台词：显白又自然，冲它，定格笑容。
风格：闺蜜分享感，真实亲切，语速自然…声音：清晰人声口播为主，环境音轻，配轻音乐。
避免：口型不同步、面部扭曲、产品变形。执行要点：全程锁定白平衡与曝光，主体始终居中
构图，关键动作放慢一档并停留半秒，成片逐帧检查产品完整与文字清晰。

("9:16 vertical, 12 seconds, same subject and scene locked throughout — no person
swap, no product swap, no background jump. Subject: young woman holding a [blush],
per reference image, shade [peach], talking to camera, natural makeup. Scene:
bedroom vanity, blurred background, only the blush and one brush on the surface.
Light: soft ring light 4800K frontal, catchlights clear. Camera: 35mm f/2.0
front/selfie angle, slight handheld feel, eye height. Beats: 0–4s raise product,
greet — 'Girls, I found a gem of a blush'; 4–8s apply on cheek, dab and blend with
finger; 8–12s show finish — 'Brightening and so natural, go get it', hold smile.
Style: best-friend sharing feel… Execution: lock white balance and exposure
throughout, subject centred, key action slowed one notch and held half a second,
frame-by-frame check of product integrity and text legibility.") Negative:
口型不同步、面部扭曲、产品变形、logo错误、背景杂乱、字幕错字、手部畸形、收音浑浊、
表情僵硬、画面抖动过度 (lip-sync mismatch, face distortion, product deformation,
wrong logo, clutter, subtitle typos, hand deformity, muffled audio, stiff
expression, excessive shake). Fix: lines ≤8 Chinese characters or record audio
first and sync lips to it; lock 4800K for shade truth; lavalier close-mic, air
conditioner off.

*Why it works / what to steal:* hook–demo–verdict/CTA in 12s with every production
variable named (Kelvin, focal length, surface dressing reduced to product + one
tool). Keep the colour-temperature lock for shade truth; drop the centred-subject
+ locked-exposure + freeze-smile defaults for face/room realism, and add voice
design (accent, distance-to-mic, room echo, speech imperfections), which this
library lacks entirely.

### 5.2 aprilwu1988 — MP015, UGC talking-head: Bluetooth speaker (verdict-first)

Beats: 0–4s opening line 这音箱我用了半个月，先说结论，值 ("I've used this speaker
for two weeks — verdict first: worth it"); 4–8s press play, speaker vibration
close-up, show the bass; 8–12s summary 续航30小时，宿舍党闭眼入 ("30-hour battery,
dorm essential — buy it blind"), raise product, freeze. Style line: 数码博主测评感，
语速利落，结论先行 ("tech-creator review feel, brisk pace, verdict first"). Light:
daylight + warm desk lamp. Fix: spec caption shows only one number （续航30小时） and
is checked twice; split lines into short sentences, record in segments, splice.

*Why it works / what to steal:* verdict-first structure and the one-number-on-screen
rule — the library's text discipline generally (exact strings locked, one number
maximum, static caption in system font lower-third instead of animated price tags,
which are exactly the rendered-text failure the negatives warn about). MP016
(desktop organizer) is the same grammar with audience call-out 租房党看过来，这个
收纳架绝了 ("Renters, look at this — this organizer is genius"), assembly proof
(snap together and load it), CTA 链接在左下角 ("link bottom-left").

### 5.3 aprilwu1988 — MP305, live-commerce detail demo (Chinese only; repo English untranslated)

ZH: 竖屏9:16，时长12秒。主体：一位细心的主播坐在演示桌前，双手展示一款护手霜的
质地与包装。场景：干净明亮的演示桌，白色背景板，产品与试用装一字排开，旁边放着
绿植点缀。光线：柔光箱从两侧打亮，顶部补光消除阴影，产品表面无刺眼反光。镜头：
85mm中长焦，光圈f/2.0，俯拍与平拍结合，近景为主，运镜缓慢推近到手部特写，横移
展示包装细节，再回到中景。分镜：0-3秒中景，主播微笑打招呼并拿起产品，镜头缓慢推近；
3-7秒手部特写，她挤出膏体涂抹，展示质地与吸收效果；7-10秒镜头横移扫过包装文字与
成分说明；10-12秒回到中景，她举起产品总结卖点并看向镜头。台词："质地很轻盈，吸收
很快，成分都写在这里"。避免画面抖动、过曝、杂乱背景与口播不同步。

("12s vertical; host at a demo table shows hand-cream texture and packaging;
softboxes both sides, top fill kills shadows, no harsh product glare; 85mm f/2.0,
push to hand close-up, pan across packaging text, return to medium; beats: greet
and pick up → squeeze and spread, show absorption → pan the ingredient text → hold
up, summarise, look at camera; one line: 'The texture is light, it absorbs fast,
the ingredients are all written here.'")

*Why it works / what to steal:* the best of the live-commerce eight because the
product is *used* while the line makes one claim, and the camera grammar (medium →
hand close-up → packaging pan → medium) is a complete demo arc. Weaknesses to fix
when transplanting: no reference-lock language in the text, generic "young female
host, bright smile" subject with no identity description, identical negatives/fixes
across all eight live entries. Live-selling generally: three/four beats ending by
pointing below screen / at the cart icon （指向屏幕下方/左下角小黄车）, one written
line only — transplant identity lock from §1.2 and skin from §4.2.

**Bridge format — aprilwu1988 MP187, hotpot local-discovery （探店）.**

Handheld 35mm follow-in with slight breathing feel, host reference-locked, greet
at the door, show the signature thing in close-up, one short line to camera
（走，涮起来 — "come on, let's dip it"), freeze. Negatives entry-specific and
physical: 毛肚消失 (the tripe vanishing), 筷子畸形 (deformed chopsticks), 老板变样
(the owner changing appearance).

*Why it works / what to steal:* the closest thing to a real UGC talking format
outside e-commerce in this library — follow-in camera, door greeting, signature
close-up, one line — and a model of failure-derived negatives for food/hand
content. Food grammar generally: backlight for steam, oil sheen, one bite with
reaction, foley louder than music.

---

## 6. Product UGC / product demo

**The weakest format in the corpus.** museaigen has no usable product prompt (its
`lipstick-e-commerce` is a 57-char stub); apimodels has none either — product
technique there must be transplanted from prop continuity in selfie/POV prompts
(cups, latte, pizza slice, books, badge, spatula: named state before/after,
disappearance/deformation negatives, hand division of labour). The real sources
are aprilwu1988's demo/unboxing/before-after grammar and imaginevid's one
commercial. Credibility grammar to steal whole: symmetric equal light for
comparisons, same arm/angle/light for Day 0 vs Day 14, **one continuous take, no
cut** （一镜到底不剪辑） for proof actions (absorption, suction, assembly, tasting),
texture close-up beat, foley-first sound.

### 6.1 aprilwu1988 — MP001, product unboxing: lipstick gift box

Beats: 0–3s 丝带缓缓抽开，礼盒盖移开，产品露出 (ribbon slowly drawn, lid moves
aside, product revealed); 3–6s 手指旋转膏体或按压泵头，质地特写，膏体表面光泽清晰
(fingers twist the bullet or press the pump, texture close-up, surface sheen
clear); 6–10s 产品立于掌心，镜头环绕半圈展示包装反光 (product standing in palm,
camera orbits half a circle catching packaging sheen). Light: window key 5200K from
left 45°; LED fill stick right 4500K at 40% to soften shadows; white bounce board
on table lifting the base. Style: 肤质细腻无磨皮感 (fine skin texture, no smoothing
look), low-saturation warm white, soft highlights, slight film grain. Sound: paper
friction and cap click clear, ambience very light, no dialogue.

*Why it works / what to steal:* texture grammar — twist/press/droplet/stretch beats
named as physical events, two-light recipe with Kelvin and percentages, foley-first
sound with dialogue explicitly absent. Placeholder discipline from the same
library: product noun + 1–3 verifiable spec slots (size/colour/capacity/on-screen
number), pre-filled with plausible values.

### 6.2 aprilwu1988 — MP006, blind-box unboxing (most "real vlog" e-commerce entry)

Camera: 35mm f/1.8 手持微晃开场，2秒后稳定推近，机位贴近桌面高度 (slight handheld
wobble opening, stabilising into a push-in at 2s, near table height). Beats: 0–2s
手指摇晃盲盒，凑近耳朵听 (fingers shake the box, hold it to the ear); 2–5s 撕开封口
抽出卡片，先看卡不看娃 (tear seal, pull card out, card first, figure unseen);
5–8s 手办亮相，人物惊喜捂嘴，定格手办特写 (figure revealed, gasp, hand over mouth,
freeze on figure close-up). Style: 真实开箱vlog感，情绪饱满，手持真实感 (real
unboxing-vlog feel, full emotion, handheld realism). Sound: 摇晃沙沙声、撕包装声与
惊喜轻呼真实 (shake rattle, tearing packaging, surprised gasp, all real).

*Why it works / what to steal:* deliberate imperfection arc — wobble first,
stabilise for the reveal; suspense beat (card before figure); reaction before
product freeze. This wobble → stabilise shape is the usable compromise between
aprilwu1988's rationed handheld and raw-UGC shake.

### 6.3 aprilwu1988 — MP011, before/after: concealer (comparison discipline)

ZH key lines: 主体：一支[遮瑕]，以参考图为准，色号[自然色]，与同一张脸左右对比，
左右光线完全一致。光线：均匀面光5200K左右对称打亮，左右肤色一致，无单侧阴影。
分镜：0-3秒手指点涂遮瑕于左脸痘印；3-5秒海绵蛋轻拍晕开，边缘融合；5-8秒左右脸
同框，左脸瑕疵隐形、右脸保留原样；8-10秒人物微笑转头，展示自然妆效。风格：真实
美妆测评，拒绝滤镜感…左右肤色零断层，遮瑕边缘柔和，高光克制。("Subject: a
[concealer], per reference, shade [natural], left-vs-right comparison on the same
face, light identical both sides. Even facial light 5200K, symmetric both sides,
consistent skin tone, no one-sided shadow. 0–3s dab onto left-cheek blemish; 3–5s
sponge pats and blends, edges fuse; 5–8s both sides in frame, left flawless, right
untouched; 8–10s smile and turn, show natural finish. Honest beauty review, no
filter look… zero skin-tone break across the split, soft concealer edges,
restrained highlight.") Fix: matched lamps both sides, locked camera; less product,
many light pats; if mask-like, halve the amount and turn off beauty smoothing,
keep only natural light.

*Why it works / what to steal:* comparison discipline — symmetric light, same
face/angle, labels only "Day 0 / Day 14" in the 14-day variant, tissue-press proof
and thermometer-number-held-in-frame in sibling demos. The fix repertoire generalises:
reframe to hide the failure (garbled packaging → blank side or partial close-up;
deformed fingers → palm-up flat hold, fingertips out of frame), simplify the action
(slow one notch, hold half a second), lock the variable (Kelvin/WB/exposure, tape
marks, one number), prove it continuous (one take), relight instead of reshooting
the subject (backlight for steam, dim/diffuse for glare).

### 6.4 imaginevid — Case 6, Blush Fizz Sparkling Lemonade Product Film (reconstruction; creator Ishan Misra @imisra_)

> "Create a bright ten-second tabletop commercial for a fictional sparkling pink
> lemonade named 'BLUSH FIZZ'. Open on a cold glass bottle lying diagonally in
> crushed ice with lemon halves, raspberries, mint leaves, pale rose petals, and
> condensation beads. Keep the cream label and the exact words 'BLUSH FIZZ' and
> 'SPARKLING LEMONADE' readable and unchanged. Cut to a side macro shot as the
> bottle tilts and pours translucent blush-pink lemonade into a clear highball
> glass filled with ice, lemon slices, raspberries, and mint. Show a continuous
> liquid stream, rising bubbles, realistic refraction, wet glass, and small
> splashes without changing the bottle or garnish count. Finish on a close hero
> shot of the full sparkling glass with a lemon wheel, raspberry, mint sprig, and
> the same fictional logo in the lower right. Soft pink and mint studio set,
> high-key diffused light, shallow depth of field, smooth product-camera motion,
> crisp pour and fizz sounds, no hands or people, no warped label, no extra text,
> no duplicate fruit."

*Why it works / what to steal:* the commercial template fully instantiated —
fictional brand (avoids trademark), exact label text locked and positioned, liquid/
bubble/refraction physics named, garnish count locked across cuts, deliberate
finishing hero frame, product foley only, negative tail aimed at the shot's actual
drifts. Best product-*motion* specimen in the corpus; note it has no person, so
for product-in-hand UGC graft its label/count/hero discipline onto MP014's
talking-head skeleton. realyoking's product-hero template is the minimal version:
"Macro close-up of [object] on [surface], slow orbit 90 degrees, light sweeping
across the surface, shallow depth of field, premium commercial grade, soft
reflections, no text, no hands unless scripted."

**Nearest product demo in apimodels — MV175, ASMR pebble-cake cutting.**

Sound-first specification: name the exact sounds to capture (knife crushing shell,
cake-cutting friction, bite sounds, distant water/birds), ban speech and music,
keep visual description short and material-focused （材质真实，动作自然 — "real
materials, natural action"), phone-capture feel in daylight. Object introduced,
handled, cut open to reveal interior, tasted, reaction laugh.

*Why it works / what to steal:* reveal-by-cutting structure and foley as the primary
spec — the same shape as a texture demo (open → interior → taste/use → reaction)
with the sound list doing the realism work. Transplant for food/supplement UGC
where the crunch/pour/sizzle is the proof.

---

## 7. Transitions / concealed cuts

Small category, high technique density. Three mechanisms, each fully specified in
the corpus: foreground-object concealed hard cut, hair-flip instant change,
whip-pan rotation on the downbeat. Shared rules: locked camera or matched position
across the cut, identical light before/after so the swap doesn't jump in
brightness, outfit change allowed only at the named switch point, scene-1 props
explicitly deleted after the cut.

### 7.1 apimodels MV127 / museaigen `red-lit-kitchen-makeover-transition` (@hellsing00fl, 6,063 chars; same prompt twice)

Core device: she grips a glass sliding door's vertical frame; frame passing close
to lens + forward motion blur conceals one hard cut at ~3.90s; match central screen
position and downward head angle across the cut; daylight casual kitchen look →
night red-lit evening look in the *same* kitchen geometry; explicitly no
morph/dissolve/flash/particles, no transformation whoosh, no music. Beats:
0.00–0.80 spatula flick / 0.80–1.80 turn, notice camera, questioning expression /
1.80–2.70 approach glass door, full-body → waist-up, mouth opens in surprise, no
speech / 2.70–3.90 grip frame, slide panel, frame passes lens with blur, head dip
→ concealed cut ~3.90 / 3.90–10.00 red-lit reveal, beauty-filter phone texture,
frontal phone light vs red ambient. Continuity block: exactly one cut, identity and
room layout consistent, believable hand contact with door; props from scene 1
deleted after cut: "Apron, pajamas, hair clip, spatula disappear after cut."
Negative: "No music, extra cuts, slow costume morphing, flashing transition, face
replacement, extra hands, warped fingers, duplicated spatula, residual apron after
reveal, changing kitchen geometry, floating jewelry, exaggerated dancing, plastic
facial anatomy, subtitles, logos, or watermarks." `AUDIO — STRICTLY NO MUSIC`
headline constraint, because the model defaults to adding a track.

*Why it works / what to steal:* the corpus's best transition spec — concealment
mechanism, cut timestamp, matched position/head angle, preserved set geometry, and
failure-derived negatives (duplicated spatula, residual apron, floating jewellery).
Way over stated API prompt caps; split/trim for API use. Template shape: CORE
[mechanism + concealed cut time] / IDENTITY [same across change] / FIXED SET /
SCENE 1 beats / CONCEALED HARD CUT AT ~t: match position + head angle, delete
scene-1 props / SCENE 2 beats / LIGHT/TEXTURE / AUDIO / NEGATIVE.

### 7.2 museaigen — `hair-flip-outfit-change-seaside-red-dress`

0–2.5 pajamas/bun/no makeup → 2.5–4 flip, hair falls → 4–6 makeup shift → 6–7
outfit complete, scene cuts to seaside → 7–10 slow-motion film ending. Identity
across change: same face/body proportions, styling change enumerated item by item.

*Why it works / what to steal:* the change is staged as a sequence of partial
states (hair first, then makeup, then outfit, then scene) rather than one morph —
each state given its own time window so the model has somewhere to put the
intermediate frames. Enumerate the styling delta item by item; "she transforms"
invites morphing.

### 7.3 museaigen — `overpass-whip-pan-transition-street-style`

Low-angle waist-height → 360° phone spin 2–3s, ground/feet/sky flash past, image
flips upside down → side low-angle 3–4s → face 4–5s → arm's-length selfie 5–10s.
Timing locked to music: "exactly at the 2-second mark, on the musical downbeat,
she immediately whips the phone around… no delay… camera comes back exactly at the
3-second mark." Negatives include "delayed whip pan, hard cuts" — timing failure
itself is a negative. Second reference image assigned to facial detail: "The second
image is a close-up of her face: facial features and makeup details (heavy eye
makeup, aegyo-sal under-eye fullness, the white cross-shaped band-aid on her cheek)
follow the close-up image."

*Why it works / what to steal:* whip as transition only works with downbeat timing
stated to the second and delay explicitly banned; elsewhere whip pans are a
negative. Also split-reference roles again (§4.4) — main reference locks
features/hairstyle/makeup/outfit, close-up reference owns the distinguishing mark.

### 7.4 apimodels — MV124, night-street portrait, turn into the cut (@hellsing00fl, 4,640 chars)

Phone-realism portrait with operator character: off-screen operator walks
backward/forward, irregular framing, small tilts, no gimbal/orbit/slow motion;
frontal phone light + beauty-filter smoothing + occasional overexposure on close
approach + low-light colour noise + compressed shadows. A 0.17s turn-into-the-cut
beat (3.60–3.77) hides a hard cut at 3.77s. `AUDIO — STRICTLY NO MUSIC`, wind/
footsteps/rustle only. Negatives include constant sharp focus as a *failure* for
phone footage, focus hunting, bokeh popping, exposure flicker.

*Why it works / what to steal:* sub-second concealment — the cut hides inside a
fast turn's motion blur, timed to two decimals. Also the clearest statement that
beauty-filter smoothing can be specified *as* the realism (the filtered social
pipeline), opposite to the raw pipeline: pick one phone pipeline and specify its
artifacts; "realistic" alone specifies neither.
---

## 8. Cinematic portrait

16:9 / 4:3, 24fps, film grain, glance-back as the story beat, environment given
left/right spatial layout and weather state, audio wind/fabric/breathing only.
Sectioned form: [Character & First-Frame Lock] / [Hair & Outfit] / [Location &
Space] / shots / [Lighting & Color] / [Audio] / [Consistency] / [Quality] /
Negative.

### 8.1 museaigen — `cinematic-single-tear-snow-closeup` (857 chars, quoted in full)

> "Locked 16:9 cinematic extreme close-up, 10 continuous seconds. For the first 3
> seconds, her downcast eyes remain exactly as in the first frame — dry cheeks,
> still lips, holding it together. At 3 seconds, she raises only her eyes to meet
> the camera as a single bright tear instantly spills over her lower eyelid and
> races down her cheek in the same motion. Eye contact releases the tear; it
> visibly rolls down as her eyes widen, catching the bright side light and reaching
> the side of her nose within half a second. She holds the camera's gaze with a
> quiet, composed, unreadable expression and one glistening tear track. No sobbing,
> frowning, lip movement, or new tears; her head barely moves. Maintain the bright
> warm light from frame left, black cap, freckles, fine blowing snow, and dark
> green background throughout. Fixed framing, no cuts, text, or speech."

*Why it works / what to steal:* one facial event, everything else frozen; the
trigger is causal ("Eye contact releases the tear") and timed to half a second;
restraint negatives (no sobbing/frowning/new tears) define the performance ceiling.
Minimal prompt, maximal control — the counterweight to Tier-C mega-prompts.

### 8.2 museaigen — `blue-hour-snow-mountain-cinematic-portrait` (2,820 chars)

[Overall Style] 35mm grain, cobalt sky, pink-purple afterglow → [Character]
cold-flushed nose/cheeks/lips, pores, lip lines, no smoothing → [Environment]
layered peaks, amber valley lights, cabin lower right → [Shot 1: 0–4s] medium,
subject right of centre, handheld as if filmed beside her → [Shot 2: 4–8s] profile
to valley, tracking pan, skylight line on lashes → [Shot 3: 8–12s] turn back, push
to close-up, strand across lips, reddened moist eyes → [Lighting & Color] cool
base, snow bounce, warm restricted to cabin/lights/lips/nose → [Audio]
wind/fabric/breathing → [Consistency] → [Quality] → Negative list.

*Why it works / what to steal:* colour assigned by region — warm restricted to
named objects against a cool base — and cold written on the body (flushed nose/
cheeks/lips) rather than as grade. Three shots, each with one camera behaviour;
the strand across lips is a permitted imperfection placed in the closing beat.

### 8.3 masonmosen — Case 11, Wes Anderson travel short 10s (measured, one-shot success)

35mm frontal wide shot, camera parallel to wall, strict central-axis symmetry
(pink arch + teal-green shutters + central sea horizon), extremely slow axial
push-in; pastel palette limited to four colours (peach pink / teal-green /
mustard-yellow suitcase / cream-white dress); beats 0–3s static tableau → 3–7s
turn head to camera (slight asymmetric small movement) → 7–10s pick up suitcase,
step forward. Result: 5 extracted frames all correct — symmetry, pastels, frontal
camera, axial push, head-turn beat present; no rework. Case 5 (bamboo-grove sword
dance) is the action counterpart: full routine (flourish → horizontal slash → spin
→ flick-up → thrust → body spin → leap → diagonal flick) + camera moves
(dolly-in → tracking → orbit → slow-motion → tilt → push-in), excellent texture,
teal-grey low-saturation grade.

*Why it works / what to steal:* the more strongly stylised the constraints
(symmetry, four-colour palette, axial geometry), the higher the reproduction
fidelity, because the constraints are more specific. Director-name-as-style is
useless; the executable phrasing underneath it (geometry, palette count, camera
path) is the prompt. dichenxiang makes the same point for brutalist/reference
stills: describe light/composition/texture directly.

### 8.4 liangdabiao — Mode C storyboard short, Shi Xiangyun Dreaming of Butterflies (measured)

One generation, 15s, five shot segments inside it (shot sizes medium → close →
extreme close-up → close → pull-back wide), character asset C01 derived i2i from
the target photo onto white (hair bun / silk flower / pearl tassels / earrings /
costume preserved, zero face drift), scene asset S01 t2i with **no people**
(peony garden, bluestone slabs, white wall dark tiles, light from upper right).
Prompt written as a film novel, not a checklist — arc sentence ("from… to… finally…"),
overall-image line, people-and-space paragraph (blocking/distance/facing in plain
words, axis honoured in the writing, never named), timeline segments each opening
with one sentence carrying over the previous segment's ending state, dialogue
verbatim at the speaking moment, sound-as-prose paragraph, ending
无旁白、无字幕、无水印 ("No narration, no subtitles, no watermark"). Frame record:
medium holding wine cup → close, cup slipping → face extreme close-up, eyeballs
darting under lids → butterfly stopped before nose tip, mouth open speaking the
line → pull-back wide lying on stone slabs; background/light/walls consistent;
audio RMS peaks at cup striking stone (4–5s) and dialogue segment (10–12s).

*Why it works / what to steal:* the opposite pole from §4.5's construction-sheet
precision, for multi-shot story: consistency from asset images, not text
prohibitions ("one image, one job"; scene image must contain no people or that
person becomes the subject; t2i-regenerated face = face-swap); one generation
containing multiple shots has no seams to fracture; adjacent segments must change
shot size; dialogue only where the mouth is visible. The previous version — three
independent 5s clips stitched — failed with total scene fracture. Note the direct
method conflict with Mode A/B (coordinates, negative section) — liangdabiao's own
routing rule is that mixing the two genres is the documented cause of failure.

---

## 9. Other instructive cases

Count-lock, audio design, minimal vs maximal pairs, and negative cases — the
entries whose value is the lesson rather than the format.

### 9.1 imaginevid — Case 4, Exactly Five Ducklings Climb a Step (count-lock; Meta AI @AIatMeta)

> "A mother duck leads a line of exactly FIVE ducklings toward a curb; the fifth
> and smallest duckling struggles at the step, then hops up to rejoin the others.
> There are exactly five ducklings in total — the same five throughout the entire
> video. Never add, remove, duplicate, or change the number of ducklings; keep all
> five visible and consistent from start to finish. Cozy indoor lamplight,
> authentic home-video look, slightly imperfect handheld framing with natural
> shake. One continuous approximately 10-second moment with a clear beginning,
> obstacle, and payoff. Audio: soft webbed footsteps, tiny chirps, room tone, a
> small scrape at the curb, then a bright chirp when the last duckling succeeds."

*Why it works / what to steal:* the canonical count-lock — count stated four ways:
exact count emphasised → same N throughout → never add/remove/duplicate/change →
all N visible and consistent start to finish. Plus delayed-subject arc (the fifth
struggles while the group holds as continuity reference) and beat-sequenced foley
ending in a payoff chirp. Direct transplant: product count, garnish count, people
in frame, fingers in a V-sign.

### 9.2 imaginevid — Cases 2 vs 8, baby panda minimal vs maximal pair

Minimal (exact official prompt, Meta Superintelligence Labs @AIatMeta):
> "A baby panda tumbling head over heels down a small grassy slope."

Maximal (reconstruction, Chris @ChrisGPT): "Create an 8-second photorealistic
nature video of a baby panda tumbling gently down a soft grassy slope in a bright
meadow. Keep the panda's facial features, fur pattern, body proportions, and eye
line consistent through every movement. Start with a medium close-up as it loses
balance and rolls naturally, then follow with a low, slightly wider camera move as
it settles on the grass and looks toward the lens. Preserve one continuous meadow
geography, stable daylight, believable contact with the ground, soft fur motion,
and realistic inertia. Use clean natural ambience: light wind, grass rustle, small
impacts, and a quiet panda vocalization. No cuts, morphing, duplicated animals,
floating limbs, text, subtitles, or watermarks."

*Why it works / what to steal:* same action at both poles. One subject, one
unambiguous action, one setting can carry a clip with no constraint stacking; the
maximal version names every continuity surface (face, fur, proportions, eyeline,
geography, daylight) and is best read as a post-hoc constraint inventory — a
checklist of everything that had to stay true. Method: start minimal, add clauses
only against a visible failure, change one variable per generation. Case 3
(four-orange juggle, exact official: "A man juggles three oranges, adds a fourth,
drops them all, and takes a bow anyway… clear beginning, turn, and payoff. AUDIO:
quiet room tone with crisp foley… Not a cartoon, not stylized.") shows the middle:
complete arc in one sentence, count change as plot, labelled minimal audio,
register lock at the end.

### 9.3 imaginevid — Case 1, Elephant at an Awkward Dinner Party (reconstruction; Alexandr Wang @alexandr_wang)

> "A photorealistic elephant stands improbably inside a small, warmly lit dining
> room during a formal dinner party. Six adults sit around a table with roast
> dinner, candles, flowers, and wine glasses. The elephant fills the back of the
> room without breaking the walls or furniture; its trunk reaches forward as the
> guests notice it and react with restrained surprise, then laughter. One continuous
> eye-level shot with subtle handheld drift, natural eyelines, believable contact
> shadows, consistent elephant scale, warm practical lamps, room tone, quiet
> cutlery, chair movement, and a soft elephant breath. No cuts, no duplicated
> guests, no changing table layout."

*Why it works / what to steal:* impossible subject disciplined by ordinary
continuity — exact guest count, set-dressing inventory, "without breaking the walls
or furniture" as physical-consequence constraint, two-step reaction (restrained
surprise → laughter), social foley plus the impossible subject's breath as the tell.
Reaction direction for UGC: restrained first, released second reads as real.

### 9.4 imaginevid — Case 9, courier capability probe (audio sync; AI at Meta @AIatMeta)

> "Create an 8-second photorealistic video that tests prompt adherence, visual
> fidelity, temporal consistency, audio-video synchronization, and physically
> accurate fast motion. A courier sprints through a rain-slick urban plaza, vaults
> a low barrier, and slides to a stop beside a ringing bicycle bell. Keep the same
> subject, clothing, architecture, lighting, and wet-ground geometry throughout one
> continuous shot. Sync footsteps, fabric movement, water splashes, and the bell
> with visible actions. Use a stabilized handheld camera move with believable
> inertia, contact, and motion blur. No cuts, duplicated limbs, geometry drift,
> invented captions, or watermarks."

*Why it works / what to steal:* sound sources planted visibly (the ringing bell is
in the action sentence) then sync instructed per sound. Audio formula across the
repo: ambience bed + foley bound to visible actions + one payoff sound. The repo's
only dialogue specimens are test fixtures, both worth stealing: "Slow dolly toward
the performer as she delivers one quiet line. Keep her face stable, place rain
ambience behind the dialogue, and time a distant thunder hit to the final glance"
(ambience explicitly *behind* dialogue in the mix; one effect timed to a facial
beat) and the labelled-clause form "Camera: low tracking shot, then a sharp orbit
at the corner. Audio: footsteps, rain, one passing train. Preserve the red jacket
and facial identity."

### 9.5 liangdabiao — sound-as-prose, Feynman series reference (audio design)

Bad: 「风声和鸟鸣压成一层薄底，偶尔有脚步声」("wind and birdsong pressed into a thin
base layer, occasional footsteps" — effects list, ambience unrelated to picture).
Good: 「纸团砸地的闷响与粉笔落槽的脆响，紧跟着一声压着的叹息」("the dull thud of the
paper ball hitting the floor and the crisp click of chalk dropping into its groove,
followed closely by a suppressed sigh" — every sound corresponds to something that
just happened on screen). Shape: opening foregrounds near sounds → contact sounds
hug the picture during action → closing distant sounds open up; 「进入对话后，日午的
安静退成薄薄一层底」("once the dialogue begins, the midday quiet recedes into a thin
base layer"); pauses occupied by concrete sound: 「句间停顿里能听见远处课桌被碰动的
一下轻响」("in the pause between sentences, a light knock of a distant desk being
bumped"). Explicitly not made precise: no per-character breath points, no "X seconds
between sounds", no per-line score alignment — use reference instead
（从她开口之前 "from before she opens her mouth", 末句落下才又响一下 "sounds once more
only after the last line lands"). Four to six prose sentences; layer order dialogue
first, score second, ambient action third. Dialogue budgeting, the one exact
number: segment seconds ÷ 3.5 ≥ dialogue characters + 1 (measured baseline 7
characters in 1.98s = 3.54 chars/s at slow recitation); 宁可少念，不要念不完
("rather say less than fail to finish saying it").

*Why it works / what to steal:* sound hung on physical contact points, swelling and
receding with speech, pauses filled — written as prose, not a ledger. Directly
opposite to apimodels' itemised diegetic lists (§3.1); both work, for different
genres: list for POV intimacy, prose for dialogue scenes. Writing only sound
effects with no "opens mouth and says" produces a completely mute film — the
anti-mute check.

### 9.6 masonmosen — Case 8, qipao mahjong 30s (THE negative case) + Case 10 face-lock four-test

Method: 8 shots split into 3 segments, each an independent prompt +
`resume_from_snapshot_id` chaining, ffmpeg concat to 30s 1280×720. Corrected
verdict: the three segments' people are completely different; the ensemble cast
changed entirely. Snapshot passes context/style-continuation probability only; it
does not guarantee identity, face or clothing. (An earlier "three segments
coherent" judgment was a frame-extraction misjudgment, corrected in the repo.)
Case 10: external photo + strong face-lock → doesn't look like her; ID photo +
highest-priority lock → face shape/features completely changed; Muse-generated
portrait as reference → still doesn't look like it, mole gone; 4 frames of same
person as references → yet another face. Conclusion: the model redraws a demographic
average face; the reference contributes hairstyle and rough vibe. Case 9 (Hangzhou
30s) is the positive control: single character, verbatim description locked across
three segments ("22岁中国男大学生 Mason，短黑发，牛仔外套+白T+黑双肩包"), simple
shots — same person across segments, partly luck.

*Why it works / what to steal:* the corpus's most important honesty evidence.
Stitching solves duration and narrative, not identity; multi-person ensembles are
the disaster zone; verbatim character-block reuse (rewriting is the #1 face-change
trigger) + fewer people + simple shots + accept re-rolls is the stable combination.
Any recipe promising face-lock on built-in Muse Video contradicts this measured
result — route fixed-identity work to reference-strong models instead.

### 9.7 dichenxiang — seam anchor, last-3-frames method (continuity engineering)

Template: `接缝前 3 帧锚点：<稳定项 1>、<稳定项 2>、<稳定项 3>、<运动趋势>。以上在
S0X 首 <时长> 内保持；仅允许 <变量项> 继续 <方向>。` Worked example:
`接缝前 3 帧锚点：左侧窗光 4300K 偏暖、地面湿反射率约 30%、女主右手仍握伞柄下 1/3、
镜头以约 4px/帧向右平移并开始减速。以上在 S03 首 1.5 秒保持；仅允许雨丝密度继续增加。`
("Seam anchor from the last 3 frames: left window light 4300K warm, wet-ground
reflectance ≈30%, the lead's right hand still gripping the lower third of the
umbrella handle, camera panning right ≈4 px/frame and beginning to decelerate. Hold
for the first 1.5s of S03; only rain density may keep increasing.") Method: sample
decoded frames N-2/N-1/N by frame number (never estimate from nominal duration ×
fps), difference table with verdicts stable / slowly changing / fast changing /
indeterminate; only stable items enter the lock list as checkable assertions;
slowly-changing items lock direction and rate, not endpoint; fast-changing items
get trend and ceiling only; always list allowed-change variables or the next
segment freezes.

*Why it works / what to steal:* one frame aligns composition only; three frames show
where the image is heading (camera decelerating, light recovering, hair swing
phase). For UGC segment joins: anchor light temperature, hand/product contact
point, camera trend and one permitted variable, pasted at the head of the next
segment's prompt. Extension rules from the same repo: call it 前一段视频 / "the
previous video", never @Video1; re-attach the character sheet every segment; open
continuous action with 无缝延续前一段视频 ("Continue seamlessly from the previous
video") and do *not* re-attach the last frame; write only what happens next.
Local-edit counterpart: say plainly what to change （把主角的外套改成深红色 "change
the lead's coat to deep red") — piling up "keep 100% of everything else identical"
makes the model return the unmodified video.

### 9.8 apimodels — MV167, wilderness-build universal template (@starkljm) + MV111 tempo lock

MV167, the only true method document in apimodels: (1) character-lock stills first
(two: exterior main scene + interior/completed state), used as first-frame
references for all shots — 不要每镜用文字重建人物 ("don't rebuild the person from
text every shot"); (2) single-shot template with person/scene cards pasted
character-for-character （一个字都不要改 — "don't change a single character") and
"Motion only: [the shot's one action]"; (3) 6-shot ~60s script — shot 1 hook with
conflict in 3s (POV + danger + rhetorical question), shots 2–5 problem → visible-
solution chain, one thing per shot, shot 6 contrast ending; (4) one action + one
camera move per shot (multi-action blurs, hands deform first), QA shots 1–2 side by
side before batching, subtitles in post because AI text blurs, shorten complex hand
close-ups rather than keep flawed takes; (5) mute generated audio, add narration
separately, one line per shot, narration from second 1 — unspecified language makes
the model add English voiceover by itself. MV111 (dance, @sandmrk family) adds the
tempo lock: "TEMPO LOCK: 126 BPM, one beat = 0.48 seconds, downbeats at 0.1s, 2.0s,
3.9s, 5.8s. Every point lands ON a beat; the hips keep bouncing between beats and
never stop." Anti-metronome rule ("no two points in a row land with the same
energy; alternate sharp and lazy"), counter-motion (hips answer half a beat later;
"shoulders follow the finger, hips refuse"), measured composition (subject ~85% of
frame height, face centre 50% width / 14% height), negative definition of
performance ("If the pointing looks like an orchestra conductor — stiff arm,
straight lines, on-the-nose timing — it is wrong"), causality of expression ("The
expression causes the gestures, not the other way round").

*Why it works / what to steal:* MV167 transfers almost whole to product/UGC series
production (lock stills, verbatim cards, hook-first shot chain, QA before batching,
post subtitles/VO). MV111's devices — tempo lock, anti-metronome variation, naming
the wrong version concretely, measured framing from a source video — transplant to
any beat-cut or remake-a-reference task. Format-lock header from the same family:
"Format lock: Aspect ratio 9:16 (source 720x1280, 30 fps; generate at 1080x1920,
30 fps) — the output MUST use exactly this 9:16 vertical ratio; no cropping, no
reframing, no letterbox change."

---

## Cross-format synthesis: what to transplant where

- **Product UGC (weakest):** skeleton from MP014/MP015 (§5), texture/proof grammar
  from MP001/MP006/MP011 (§6), label/count/hero discipline from Blush Fizz (§6.4),
  skin inventory from §4.2, arm/gaze grammar from §1.1, voice design from §2.5
  (verbatim voice profile: age + gender + pitch + timbre + accent + speed + energy;
  pronunciation guides for names/punchline words; write for the mouth, not the page).
- **Talking head (thin):** close-up-chat delivery rules (§2.1) + dichenxiang header/
  beat/soundscape architecture (§2.4) + liangdabiao dialogue budget and sound prose
  (§9.5) + masonmosen honesty about identity (§2.3, §9.6).
- **Live-selling (aprilwu1988 only, Chinese):** MP305 camera arc (§5.3) + identity
  binding (§1.2) + one-number text rule (§5.2); replace generic host description
  with a locked character paragraph.
- **Series continuity:** named character + reference + verbatim fixed paragraph
  (§3.2), two-segment binding with matched frontal cut (§1.2), seam anchor (§9.7),
  verbatim cards + QA-before-batching (§9.8). Accept re-rolls; snapshot ≠ face-lock.
- **Realism texture:** pick one phone pipeline — raw (24–26mm, 720P, grain, pores,
  shared exposure, no smoothing) or filtered social (beauty smoothing, frontal phone
  light, overexposure on approach, compressed shadows) — and specify its artifacts
  by name (§§1.5, 7.4). Flawed-still-first (§1.5) beats flaw vocabulary alone.
- **Negatives:** failure-derived and mirrored to the positive spec (§1.3), grouped
  by system at the long end, dynamically trimmed to what is actually in frame
  (§4.5); protect desired imperfections by banning their removal (freckles
  disappearing, constant sharp focus, auto-centering).
- **Audio:** never unspecified. Itemised diegetic list for POV (§3.1), prose for
  dialogue (§9.5), bed + action-bound foley + payoff sound generally (§9.4),
  `AUDIO — STRICTLY NO MUSIC` / 无对白 guards when silence is the design (§§2.4, 7.1).
