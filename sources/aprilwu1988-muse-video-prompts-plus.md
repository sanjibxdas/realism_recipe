# aprilwu1988/muse-video-prompts-plus — exhaustive extraction

Source: https://github.com/aprilwu1988/muse-video-prompts-plus
Cloned copy examined: `README.md` (71 lines, read in full), `LICENSE` (read in full), and `prompts.json` (1,801,897 bytes, parsed programmatically; every entry counted and cross-tabulated, all e-commerce / live-commerce / selfie / fashion / beauty / outfit / tech-review entries read in full, plus samples from every other category).

## 1. What the repo is

A Chinese-language library of paste-ready prompts for Meta's Muse video generator, titled in the README "Muse 视频提示词库 Pro" (Muse Video Prompt Library Pro). It contains exactly three files: a short README, an MIT licence, and one large JSON array. There is no code, no website, and no generator in the repo itself — the README refers to a web "Space" with search/copy and a fill-in-the-blank generator, but gives no URL for it, so that part cannot be verified or extracted from the clone. What can be extracted is the placeholder system inside the JSON (Section 6), which is presumably what the generator fills.

The README positions the library against `apimodels/muse-video-prompts` (credited as inspiration, CC BY 4.0), claiming more entries, full text for every entry rather than excerpts, more categories, an e-commerce/product-advertising category the other library lacks, a negative prompt for every entry, recommended aspect/duration/reference-image flags for every entry, a Chinese and an English version of every prompt, and the web generator. It also claims all prompts are original writing and none were copied from the inspiration library; that claim cannot be checked from this repo alone.

**Licence:** MIT, copyright "(c) 2026 kkvlove" (note: the copyright holder name does not match the GitHub account name aprilwu1988). The README paraphrases this as "随便用，署名就行" — use it freely, just give attribution. Prompt fragments quoted below are therefore licence-compatible with attribution to this repo.

## 2. Exact counts (parsed, not README claims)

- **366 entries**, IDs `MP001`–`MP366`, all unique, no gaps.
- **41 categories.**
- Every entry has all 19 fields (Section 4); no empty fields.
- Aspect ratio: **9:16 × 238, 16:9 × 128**.
- Duration: **6s × 1, 8s × 60, 10s × 208, 12s × 87, 15s × 5, 20s × 5**. The library is overwhelmingly a 10-second library (57%); only the long-form category (15–20s), two tech reviews, one live-commerce entry and one food entry exceed 12s.
- `needs_reference`: **true × 243 (66%), false × 123**.
- Difficulty: 新手 beginner × 136, 进阶 intermediate × 171, 高阶 advanced × 59.
- Chinese prompt length: min 400, median 432, mean 460, max 580 characters. The suspiciously clean 400-character floor and narrow band are a first sign of programmatic generation/expansion to a length target rather than hand-written prompts of natural varying length.
- English prompt length: min 109, median 654, max 1,231 characters (but see the untranslated final block, Section 11).
- Negative prompts: 8–12 items each (8 × 36 entries, 10 × 76, 11 × 72, 12 × 182; none has 9), 4,024 negative tokens in total, 856 distinct items.
- `shots`: 3 shots × 197 entries, 4 shots × 169. The final shot's end time equals the entry's `seconds` in all 366 cases.
- `variants`: exactly 3 per entry, 1,098 variant prompts, all textually unique.
- `tags`: 2–4 per entry (mostly 3), 695 distinct tags.
- Titles: 365 distinct; 午夜来电 ("Midnight call") is used twice (cinematic MP105 and horror).

### Category table (all 41, with counts, parameters, reference flags)

| Category (EN slug) | 中文 | n | IDs | Aspect | Seconds | Ref | Difficulty mix |
|---|---|---|---|---|---|---|---|
| ecommerce | 电商带货 | 24 | MP001–024 | 9:16 all | 8/10/12 | 24/24 | 13 beg, 11 int |
| multi-shot | 多镜头卡点 | 12 | MP041–052 | 9:16 all | 10 all | 12/12 | 11 int, 1 adv |
| boyfriend-pov | 情侣POV | 12 | MP053–064 | 9:16 all | 8 all | 12/12 | 9 beg, 3 int |
| selfie-vlog | 自拍与Vlog | 12 | MP065–076 | 9:16 all | 10 (11), 12 (1) | 12/12 | 10 beg, 2 int |
| local-discovery | 探店本地生活 | 12 | MP187–198 | 9:16 all | 10/12 | 11/12 | 9 int, 3 beg |
| period | 古风历史 | 10 | MP085–094 | 16:9 all | 10/12 | 2/10 | 7 adv, 3 int |
| fantasy | 奇幻动画 | 10 | MP095–104 | 16:9 all | 10/12 | 1/10 | 7 adv, 3 int |
| fashion | 时尚人像 | 10 | MP127–136 | 9:16 all | 8/10/12 | 10/10 | 9 int, 1 adv |
| one-liners | 一句话指令 | 10 | MP177–186 | 16:9 all | 6/8/10 | 0/10 | 7 beg, 2 int, 1 adv |
| education | 教育科普 | 10 | MP215–224 | 9:16 ×5, 16:9 ×5 | 8/10/12 | 1/10 | 4 beg, 2 int, 4 adv |
| drama | 剧情短剧 | 10 | MP257–266 | 9:16 all | 10/12 | 10/10 | 4 beg, 5 int, 1 adv |
| beauty | 美妆护肤 | 10 | MP267–276 | 9:16 all | 10/12 | 10/10 | 6 beg, 3 int, 1 adv |
| food | 美食 | 9 | MP033–040, MP301 | 9:16 all | 8/10/12/15 | 7/9 | 2 beg, 6 int, 1 adv |
| documentary | 纪实与风光 | 9 | MP113–120, MP302 | 16:9 all | 10/12 | 0/9 | 9 int |
| tech-review | 科技测评 | 8 | MP025–032 | 9:16 all | 10/12/15 | 8/8 | 2 beg, 5 int, 1 adv |
| transitions | 转场变装 | 8 | MP077–084 | 9:16 all | 8 (7), 10 (1) | 8/8 | 8 int |
| cinematic | 电影感剧情 | 8 | MP105–112 | 16:9 ×7, 9:16 ×1 | 10/12 | 5/8 | 5 int, 3 adv |
| dance | 舞蹈 | 8 | MP137–144 | 9:16 all | 10/12 | 8/8 | 5 int, 3 adv |
| pets | 宠物 | 8 | MP145–152 | 9:16 all | 8/10 | 0/8 | 7 beg, 1 int |
| wedding | 婚礼 | 8 | MP199–206 | 9:16 ×5, 16:9 ×3 | 8/10/12 | 8/8 | 3 beg, 5 int |
| real-estate | 房产家居 | 8 | MP207–214 | 16:9 all | 10/12 | 0/8 | 5 beg, 3 int |
| parenting | 母婴 | 8 | MP225–232 | 9:16 all | 8/10 | 8/8 | 7 beg, 1 int |
| auto | 汽车 | 8 | MP233–240 | 16:9 ×5, 9:16 ×3 | 10/12 | 8/8 | 3 beg, 3 int, 2 adv |
| gaming | 游戏电竞 | 8 | MP241–248 | 16:9 all | 10/12 | 1/8 | 3 beg, 3 int, 2 adv |
| music-mv | 音乐MV | 8 | MP249–256 | 16:9 all | 10/12 | 0/8 | 1 beg, 6 int, 1 adv |
| outfit | 穿搭 | 8 | MP277–284 | 9:16 all | 10 all | 8/8 | 6 beg, 2 int |
| career | 职场 | 8 | MP285–292 | 9:16 all | 10 all | 8/8 | 5 beg, 3 int |
| outdoors | 户外运动 | 8 | MP293–300 | 16:9 ×5, 9:16 ×3 | 10/12 | 8/8 | 1 beg, 2 int, 5 adv |
| live-commerce | 直播带货 | 8 | MP303–310 | 9:16 all | 10/12/15 | 8/8 | 2 beg, 5 int, 1 adv |
| health | 健康医疗 | 8 | MP311–318 | 9:16 all | 10/12 | 7/8 | 3 beg, 4 int, 1 adv |
| finance | 金融理财 | 8 | MP319–326 | 9:16 all | 8/10/12 | 6/8 | 5 beg, 3 int |
| crafts | 手工 DIY | 8 | MP327–334 | 9:16 all | 8/10/12 | 3/8 | 3 beg, 5 int |
| anime | 二次元动漫 | 8 | MP335–342 | 16:9 all | 8/10/12 | 6/8 | 3 beg, 3 int, 2 adv |
| brand-film | 品牌宣传片 | 8 | MP343–350 | 16:9 all | 8/10/12 | 1/8 | 5 beg, 3 int |
| horror | 恐怖悬疑 | 8 | MP351–358 | 9:16 all | 10/12 | 0/8 | 6 int, 2 adv |
| wuxia | 武侠仙侠 | 8 | MP359–366 | 16:9 all | 8/10/12 | 3/8 | 3 beg, 2 int, 3 adv |
| asmr | ASMR | 6 | MP121–126 | 16:9 ×5, 9:16 ×1 | 8/10 | 1/6 | 6 beg |
| travel | 旅行 | 6 | MP153–158 | 16:9 ×5, 9:16 ×1 | 10/12 | 6/6 | 4 int, 2 adv |
| fitness | 运动健身 | 6 | MP159–164 | 9:16 all | 8/10 | 6/6 | 2/2/2 |
| comedy | 搞笑短剧 | 6 | MP165–170 | 9:16 all | 10 all | 6/6 | 3 beg, 3 int |
| long-form | 长视频脚本 | 6 | MP171–176 | 16:9 all | 15/20 | 0/6 | 1 int, 5 adv |

Two structural facts fall out of the table. First, aspect ratio is decided by genre, not by shot: everything social/commercial/portrait is 9:16; everything landscape/cinematic/animated is 16:9; only wedding, education, auto and outdoors mix. Second, the reference-image flag is also genre-decided: person- and product-led categories are 100% reference-required, scenery/animal/music categories are 0%. The flag is a category property wearing per-entry clothing.

## 3. How to use it (README's method, paraphrased)

1. Search by category or keyword in the web version and copy.
2. Person and product prompts need a reference image prepared first: one reference image locks a person's face and clothing; a product image locks the product's appearance, colour and logo.
3. Paste into Muse, select the matching aspect ratio and duration, generate.
4. **If something goes wrong, look at the negative prompt first**: add the failure point to the negative prompt and re-run; the README claims this works faster than rewriting the positive prompt. This "negative-first debugging" is the repo's one explicit methodological claim, and the per-entry `fix` field (Section 8) is its detailed form.
5. In e-commerce prompts, bracketed items such as (product name), size and price are placeholders to replace with your own product information.

## 4. Per-entry schema and metadata

The README documents only 11 fields (`id, category, category_zh, title, prompt_zh, prompt_en, negative, aspect, seconds, needs_reference, tags`). The actual JSON has **19 fields on every entry**, so the README's data-format section is stale:

- Identity: `id` (MP001…), `category` (English slug), `category_zh`, `title` (short Chinese title, median 7 characters), `tags` (2–4).
- The two paste-ready prompts: `prompt_zh`, `prompt_en`.
- Structured decomposition of the same prompt: `shots` (list of `{t, action, camera}` — time range, action, camera for each beat), `camera`, `lighting`, `sound`, `grading` (colour grade). These largely duplicate material already inside `prompt_zh`; they are a machine-readable breakdown, not extra instructions, though the `sound` field is consistently more layered than the sound sentence in the prompt (Section 7).
- `variants`: exactly three alternative versions of the prompt, each `{name, prompt_zh}` only — no English variant, no negative, no parameters. Variant names are dominated by a small set of restyle axes: 快节奏版 fast-paced ×135, 电影感版 cinematic ×122, 温馨版 warm/cozy ×53, 晨光版 morning-light ×33, 夜色版 night ×33, 节奏加快版 sped-up ×32, 温馨慢节奏版 warm-slow ×32, 特写（细节）版 close-up-detail ×64 combined, then a long tail of one-off scene-specific names. Variant prompts are short (median 112 characters) and heavily templated (Section 5.3).
- `fix`: three troubleshooting recipes for that entry's likeliest failures. Type is inconsistent: a single string with three "如果… " (if…) clauses for MP001–MP302, a list of three strings for MP303–MP366.
- `negative`: comma-separated Chinese negative items (、 separator).
- Parameters: `aspect`, `seconds`, `needs_reference`, `difficulty` （新手/进阶/高阶）.

There are no seed, model-version, CFG, motion-strength or sampler parameters anywhere — "recommended parameters" in this repo means only aspect, duration, reference flag and difficulty. Anyone merging this into a recipe should not expect generation hyperparameters.

## 5. The fixed prompt structure

### 5.1 The canonical order

The README states the structure every entry follows, and parsing confirms it is broadly real:

> 画幅 + 时长 → 主体（参考图锁定）→ 场景 → 光线 → 运镜 → 分镜动作（按秒写节拍）→ 风格质感 → 声音（环境音 / 台词 / 音效）→ 避免项
> Aspect + duration → subject (locked by reference image) → scene → lighting → camera movement → shot-by-shot action (beats written by the second) → style/texture → sound (ambience / dialogue / effects) → avoid-list.

Marker frequencies in `prompt_zh` show how literally the template is applied: 场景： (scene) in 328/366, 光线： (lighting) 334, 风格： (style) 334, 声音： (sound) 334, 运镜： (camera) 301, 画幅 (aspect) 282, 时长 (duration) 315, 主体： (subject) 246, 避免： (avoid) 202. The English prompts use a parallel labelled structure (Subject / Setting / Lighting / Camera / Timeline / Style / Audio / Avoid), though less consistently labelled (Camera: 329, Lighting: 241, Style: 241, Avoid: 223, Setting: 143, Audio: 172, Subject: 72, Timeline: 40).

Three structural commitments matter most for reuse:

1. **Parameters first.** Aspect and duration open the prompt, before any content — e.g. "画幅9:16竖屏，时长10秒" / "Vertical 9:16 video, 10 seconds."
2. **Beats by the second.** Action is never a paragraph of vibes; it is 3–4 timed beats that tile the full duration (0–3s / 3–6s / 6–10s), each beat one action plus one camera behaviour. This is the single most transferable habit in the library.
3. **Avoid-list inside the positive prompt, then again as a field.** Most prompts end with a short 避免： clause naming 3–5 top failures, and the separate `negative` field expands that to 8–12 items. The in-prompt version is a curated top-3; the field is the full list.

### 5.2 Seven production strata (blocks of ~50)

The 366 entries were clearly produced in batches with different expansion templates. Recognising the strata explains most inconsistencies and tells a merger which blocks to trust:

- **MP001–MP050** (e-commerce, tech review, food, first 10 multi-shot): the most disciplined block. Every prompt opens "画幅9:16竖屏，时长N秒，全片锁定同一主体、同一场景，不换人、不换产品、不跳背景" ("lock the same subject and same scene for the whole film; no changing person, no changing product, no background jumps") and closes with an 执行要点 (execution points) sentence: "全程锁定白平衡与曝光，主体始终居中构图，关键动作放慢一档并停留半秒，成片逐帧检查产品完整与文字清晰" ("lock white balance and exposure throughout; subject always centred; slow key actions one notch and hold half a second; check the finished film frame by frame for product integrity and legible text"). In 30 of the 50 a 收尾检查 (final check) sentence is appended: replay and verify no product deformation, no garbled text, complete fingers, clear sound layers; re-shoot the offending shot per the fix recipes. Median Chinese length 430, negatives median 10, and negatives/fixes are entry-specific (e-commerce: 24 distinct negative sets and 24 distinct fix sets for 24 entries).
- **MP051–MP100** (rest of multi-shot, boyfriend POV, selfie/vlog, transitions, period, first 6 fantasy): prompts are built from a short core prompt plus five bracketed section expansions — (aspect+duration / lens parameters / lighting setup / grade+sound / avoid-list) — which restate and pad the core. Median Chinese length jumps to 563. The English versions translate only the core, so **the English prompt is cleaner than the Chinese one in this block**. Negatives become one identical 12-item set per category.
- **MP101–MP150** (fantasy rest, cinematic, documentary, ASMR, fashion, dance, first pets): a "片名《…》，一则…短片" ("titled …, a … short film") opener, subject placed at a rule-of-thirds intersection （主体居三分法交点）, foreground/midground/background layering, a three-point lighting rig described the same way every time (key softbox at 45° left, reflector fill right, rim light from behind-above), and sound specified with relative levels ("声压低于动作音" — ambience below action sound). Fashion's grading field is literally identical for all 10 entries.
- **MP151–MP200** (pets rest, travel, fitness, comedy, long-form, one-liners, local-discovery, first wedding): adds 道具细节 (prop details — one or two concrete props) and a 剪辑节奏 (editing rhythm) closing note, typically prescribing a half-second establishing cutaway at a transition and a two-second freeze-frame ending with an emotion label. The one-liners live here: their English is a true one-liner (109–149 characters) while their Chinese is a full 400+ character structured prompt — the "one-line" claim applies only to the English.
- **MP201–MP250** (wedding rest, real-estate, education, parenting, auto, gaming, music MV): leaner prompts (median English 484, negatives median 8), more dialogue and narration, category-specific compliance negatives begin (gaming/music: lip-sync and audio-sync failures).
- **MP251–MP300** (music MV rest, drama, beauty, outfit, career, outdoors; plus MP301 food and MP302 documentary as bridge entries): adds a performance/craft note suffix （表演注意/成片注意/拍摄注意/走位注意 — performance notes / finished-film notes / shooting notes / blocking notes) and an editing note. This block contains the library's best realism language (beauty, Section 10) because the suffix talks about pores, smoothing, cut points and colour-temperature locking.
- **MP303–MP366** (live-commerce, health, finance, crafts, anime, brand-film, horror, wuxia): a later append. `fix` becomes a list; negatives are one identical 10–12 item set per category (8 entries share one set); camera/lighting/grading are identical across whole categories in anime/brand/horror/wuxia; and **`prompt_en` is not translated** — it is an English template with the Chinese subject/scene/lighting/camera/shots/style/sound pasted in untranslated (median 176 Chinese characters inside the "English" prompt). Only the avoid-sentence at the end is real English, and it is the same sentence for all 64.

### 5.3 Variants as a restyle system

Each entry's three variants apply named transformations while explicitly holding identity constant. The recurring variant grammar is: keep the scene/subject, change one axis (pace, grade, light, music, shot scale), restate duration/aspect, and re-assert "主体与服装全程不变" (subject and outfit unchanged throughout) plus "避免穿帮与换人" (avoid continuity breaks and person-swaps). The three dominant axes are pace (fast-cut every ~2s vs slowed cinematic), temperature (warm/cozy vs night/cool), and scale (close-up detail version). For a realism recipe the useful lesson is the discipline: **a variant changes exactly one named axis and re-states the invariants**; the variants themselves are too templated to quote as creative prompts (150 of them share the same closing boilerplate).

## 6. Reference discipline and the fill-in-the-blank system

### 6.1 Reference-image discipline

The README's rule: people and products are locked by reference image — same image for face/clothing, product image for appearance/colour/logo. Inside the prompts this becomes a set of repeated formulas:

- "以参考图为准" (the reference image is authoritative) — 178 prompts contain 参考图； "match the reference image" / "identical to the reference image" in English.
- Enumerate what is locked: 长相、发型、服装 (face, hairstyle, outfit) for people; for products, colour/shade/size/material plus "完好无损" (intact, undamaged). Fashion locks 面孔、发型、妆容、身材 (face, hairstyle, makeup, build); beauty locks 长相、妆容、发型 (face, makeup, hairstyle); outfit locks 身材、服装、发型 (build, outfit, hairstyle) — i.e. each category names its own lock-list.
- Pair the lock with its negation: "不换人、不换产品、不跳背景" (no person change, no product change, no background jump), "全片同一人物、同一服装、同一场景，不跳变、不闪烁" (same person, same outfit, same scene throughout; no jumps, no flicker).
- One entry (MP275, makeup imitation) uses **two** references with divided authority: face follows reference image 1, the makeup look follows reference image 2. That division-of-authority pattern is rare here but valuable.
- The fix recipes operationalise the discipline: if the face changes, put the reference image first in the prompt, write "同一张脸、同一发型" (same face, same hairstyle), and delete every word that alters appearance; repeat the outfit description at the start of every shot; raise the reference weight and cap face close-ups at 2 seconds (fashion), or shorten close-ups and lock the camera (drama).

Caveat: 66 entries flagged `needs_reference: true` never mention 参考图 in the Chinese prompt (the lock is implied by the flag), and one entry flagged false (MP198) mentions it. The flag and the text are not perfectly reconciled.

### 6.2 Placeholders

Two different bracket systems exist and should not be confused:

1. **Product/spec placeholders** — 39 entries (all 24 e-commerce, all 8 tech-review, 7 of 9 food), 83 bracketed slots in Chinese, mirrored in English with square brackets. Slots name the product and its verifiable specs: ([lipstick/foundation], [shade], [color]);;; (benchmark score);. The pattern is: product noun + 1–3 spec slots (size, colour, capacity, a number that will be shown on screen). Notably the placeholders are pre-filled with plausible example values （墨绿 dark green, 500ml, 68℃) rather than left blank — the user edits values rather than filling blanks, which makes the prompts runnable as-is.
2. **Section-label brackets** — the 50 entries MP051–MP100 use etc. as headings, not fill-ins. A naive placeholder parser (or generator) would mistake these for slots.

There is no placeholder for price in the JSON despite the README mentioning 价格 (price): the two promo entries hard-code ¥199→¥79 and a 23:59:59 countdown. There is also no placeholder for the person's name, dialogue, brand, or CTA link — dialogue is written out in full. So the "fill-in-the-blank generator" implied by the data is a product-spec swapper, not a general prompt builder.

## 7. Parameter and craft distributions

**Camera.** The `camera` field names a focal length in all 366 entries: 35mm ×130 mentions, 50mm ×102, 85mm ×45, 24mm ×28, 28mm ×18, 100mm macro ×3 (plus more macro mentions in prompt text), 70mm ×2. Aperture is specified almost as often: f/2.0 ×185, f/1.8 ×117, f/2.8 ×90, f/4.0 ×16, f/1.4 ×4. The defaults are legible: 24mm f/2.0 = front-camera selfie equivalent (all 12 selfie entries), 28mm f/2.0 = boyfriend-POV "close to real vision", 35mm f/1.8–2.0 = general vertical workhorse, 50mm = product/portrait, 85mm f/1.4–1.8 = beauty/fashion close-up, 100mm macro = texture. Camera height is specified relative to the subject's body or furniture （机位与眼睛齐平 eye level, 与桌面齐平 table level, 贴近地面15厘米 15cm from the floor) far more often than as an abstract angle — a genuinely useful habit. Movement vocabulary by entry count: 特写 close-up 142, 推近 push-in 133, 中景 medium shot 130, 跟拍 tracking/follow 111, 近景 close shot 64, 手持 handheld 59, 环绕 orbit 47, 航拍 aerial 47, 固定机位 locked-off 41, 仰拍 low angle 34, 俯拍 top-down 31, 拉远 pull-back 29, 微距 macro 25. Handheld appears in only 59 camera fields and is usually qualified "轻微晃动/轻微呼吸感" (slight shake / slight breathing feel); the library's default is smooth, slow, uniform movement （全程匀速不抖 — uniform speed, no shake).

**Lighting.** 231 lighting fields give a colour temperature: 5600K ×52, 3200K ×44, 5500K ×32, 5000K ×24, 3500K ×19, 3000K ×18, 4500K ×16, then a tail. The rig grammar is key/fill/rim with positions (45° side-front key, reflector or LED fill, rim for hair/shoulders) and a background-exposure offset （背景压暗一档/两档 — background one/two stops darker). Practical tricks recur: bounce board under the product to lift the base, dark cloth to absorb reflections on metal, backlight to make steam/mist/rain visible （逆光显形 — "backlight makes it take shape"), symmetric equal-brightness face lights for before/after comparisons, lock white balance and exposure so skin tone and product colour cannot drift. The weakness is boilerplate: the same frontal ring-light sentence is pasted into selfie entries set in a metro, an airport and a night market where no ring light could exist.

**Grading.** Warm dominates （暖 in 212 grading fields vs 冷 in 67); 颗粒 grain in 84, 高光 highlights 82, 暗部 shadows 66, 肤色 skin tone 113, 对比 contrast 132, 胶片 film 56, 低饱和 low saturation 26. The recurring grade formula is: temperature family + saturation restraint + highlight behaviour ("高光柔和不过曝" soft highlights, no blow-out) + shadow behaviour ("暗部不死黑" shadows not crushed to dead black) + skin-tone guard ("肤色红润自然/暖而不黄" ruddy and natural / warm but not yellow) + slight grain. Product entries add a colour-truth guard for the product itself （白色机身不死白 white body not blown to dead white; 黑色有层次 black with layering; 红色不溢出 red not overflowing).

**Sound.** Every entry's `sound` field has the same four layers: 环境音 ambience, 动作音 action sounds, 音乐 music, and (in 318) 台词 dialogue. The discipline is in the relative levels and the specificity of action sounds: ambience is "极轻/轻微底噪" (very light room tone) and explicitly below action sound; music is "垫底，音量低不抢台词" (underneath, low, not stealing the dialogue); action sounds are the exact foley of the beats (ribbon friction, cap click, magnetic lid snap, chip crunch, sizzle, page turns). Dialogue policy by genre: product/demo entries mostly 无台词 (no dialogue, foley + music carry it); talking entries get one or two short lines; selfie entries are told "台词只留一到两句口播短句，其余用环境音与音乐衔接" (keep only one or two short spoken lines; bridge the rest with ambience and music). There is almost no voice description — no accent, age, timbre, pace beyond 语速自然/利落 (natural/brisk pace), and no room-acoustics logic beyond "close-mic/lavalier if muffled" in one fix. For UGC realism this is the library's thinnest layer.

**Performance.** Smiling is the default expression （微笑 in 86 prompts); 表情 expression in 61, 呼吸 breathing in 80 (mostly "只留呼吸与动作气口" — only breathing and action breaths, i.e. no dialogue), 眼神 gaze in 11, 眨眼 blinking in 6. The drama block adds the best performance direction in the repo: emotion in stages （神态从茫然转为震惊再转为坚定 — blank → shocked → resolute), "眼神层次先行，台词只在情绪顶点出口，哭笑都要收着演不要过火" (let the eyes lead; the line comes only at the emotional peak; keep crying and laughing restrained, don't overact). Elsewhere performance is mostly a smile, a nod, a wink and a freeze-frame.

## 8. Negative-prompt analysis

### 8.1 Most frequent items (exact counts across 366 entries)

| # | Negative item | Count | English |
|---|---|---|---|
| 1 | 水印 | 278 | watermark |
| 2 | 画面闪烁 | 221 | frame flicker |
| 3 | 字幕 | 220 | subtitles |
| 4 | 换脸 | 113 | face change / identity swap |
| 5 | 光影跳变 | 108 | light-and-shadow jumping (exposure/light discontinuity) |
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
| 21 | 背景穿帮 | 38 | background continuity break （穿帮 = "the trick shows") |
| 22 | 色彩失真 | 37 | colour distortion |
| 23 | 面部变形 | 37 | face deformation |
| 24 | 多余肢体 | 35 | extra limbs |
| 25 | 字幕水印 | 32 | subtitles-and-watermark (combined item) |
| 26 | 色彩过艳 | 32 | over-vivid colour |
| 27 | 动作卡顿 | 32 | stuttering/choppy motion |
| 28 | 变形 | 32 | deformation (generic) |
| 29 | logo | 32 | logo (bare; in anime/brand/horror/wuxia sets) |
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
| 49 | 男友入镜 | 12 | boyfriend entering frame (POV category) |
| 50 | 视角混乱 | 12 | confused viewpoint |
| 51 | 手机穿帮 | 12 | phone visible (selfie category) |

Below that: 镜头硬切 hard cuts 11, 动作僵硬 stiff movement 11, then a long tail — 856 distinct items, of which **622 appear exactly once**. The tail is where the entry-specific intelligence lives （耳机左右颠倒 left/right earbuds swapped; 吸水效果造假 fake-looking absorption; 左右肤色断层 left/right skin-tone banding; 毛肚消失 the tripe disappearing mid-dip; 妆效假面感 mask-like makeup finish).

**Read the frequencies with suspicion.** They are inflated by category-level copy-paste: entire categories share one identical negative set, so an item's count often means "this was in a template pasted 8–12 times," not "this failure was observed 12 times." 水印/字幕/画面闪烁 top the list because they are in nearly every template, not because they are the hardest failures. Synonyms also split counts: face-swap appears as 换脸 113 + 人物换脸 52; hand failure as 手部畸形 71 + 手指异常 44 + 手指畸形 23 + 多余手指 26 + 手部多指； subtitles/watermark as 字幕 220 + 水印 278 + 字幕水印 32 + 字幕错误/错别字/错字. Merged, the true ranking is: text/watermark artefacts ≫ flicker/light-jumps > identity/face failure ≈ hand/limb failure > blur/noise/low-res > shake/stutter > background/continuity > colour/exposure > stiffness > audio sync.

### 8.2 Negatives organised by failure type

Counting entries whose negative field contains at least one item from each cluster (clusters overlap):

- **Text, watermark, logo, numbers (355/366):** watermark, subtitles, garbled packaging text, wrong logo, wrong price/countdown/temperature/benchmark numbers, subtitle typos, text covering the face. The library's #1 enemy is rendered text. Its countermeasures are mostly avoidance (turn the box to the blank side, show only one number, use a plain system font, check twice) rather than hoping the model renders text.
- **Deformation/warping (321):** generic 变形， product deformation, face deformation/distortion, limb/hand/finger deformation, extra limbs/fingers, ghosting, clipping-through （穿模： skirt, hoodie, gown, furniture, candles).
- **Identity and continuity (face cluster 234; background/continuity 237):** face swap, outfit change/colour change, makeup change, hairstyle jump, background jump/break, person ghosting, boyfriend/phone/camera entering frame, viewpoint confusion.
- **Temporal instability (flicker/light-jump 238; shake/stutter 132):** frame flicker, light jumps, background jumps, camera shake, choppy motion, hard cuts, harsh transitions, dragging or rushed pace (47).
- **Image quality (blur/low-res/noise 191; exposure/colour 205):** blur, low clarity, excess noise, overexposure, colour distortion/over-vivid/oversaturated/banding, dim light, perspective errors, tilted composition.
- **Hands specifically (235 with limbs):** deformed hands/fingers, extra fingers, abnormal fingers, fingers covering the key step (crafts), wrist deformity.
- **Performance stiffness (103):** stiff expression, stiff movement, stiff gait, mask-like expression （表情假面）, fake-looking demo （演示造假）.
- **Audio (92):** lip-sync mismatch, spoken-line mismatch, audio–video desync, sound misalignment, muffled recording （收音浑浊）, noise interference.
- **Compliance/content (16 + horror 16):** health entries ban 误导性断言 misleading claims, 夸大疗效 exaggerated efficacy, 诊疗承诺 treatment promises, 隐私泄露 privacy leaks, 血腥画面 gore; finance entries ban 具体个股推荐 specific stock tips, 收益承诺 return promises, 误导性收益数字 misleading return figures, 诱导投资 inducing investment; horror bans 血腥/虐杀 gore/slaughter, 过度惊吓 excessive scares, 廉价恐怖 cheap horror, 跳脸突兀 abrupt jump-scares. These are the only negatives aimed at what the video *says* rather than how it *looks*, and they appear only in the final appended block.

### 8.3 Category negative signatures

- **E-commerce (24):** the most entry-specific set in the repo — 105 distinct items. Core: 画面抖动 shake ×22, 背景杂乱 clutter ×20, 手部畸形 hand deformity ×20, 字幕水印 ×16, 产品变形 ×13, logo错误 ×12, 节奏拖沓 dragging pace ×11; then product-specific failures (shade distortion, left/right swap, fake absorption, egg sticking to the pan, melted chocolate). Talking entries swap in 口型不同步 lip-sync, 收音浑浊 muffled audio, 表情僵硬 stiff expression, 字幕错字 subtitle typos.
- **Live-commerce (8):** one identical 10-item set for all 8 — shake, overexposure, cluttered background, lip-sync mismatch, text covering face, oversaturation, product glare, noise interference, continuity-break props, subtitle typos. Serviceable but generic; nothing about hands, face identity or product deformation, which is odd for a selling category.
- **Selfie/vlog (12) and boyfriend-POV (12) and multi-shot (12) and transitions (8):** one identical 12-item identity/continuity set each, differing only in the category-specific item （手机穿帮 phone visible / 男友入镜 boyfriend in frame / 色彩过曝+噪点 / 转场穿帮+服装残影 transition break + outfit ghosting). No audio, pacing or skin items at all.
- **Fashion (10):** face swap, face deformation, limb deformity, flicker, watermark, subtitles, blur in all 10; noise ×7, colour banding and outfit colour change ×5, extra fingers ×4. Portrait-specific items exist but are diluted by template items.
- **Beauty (10):** flicker, light jumps, low clarity, watermark, subtitles in all 10; face swap ×9, finger deformity ×8, 妆容变化 makeup change ×7, extra limbs ×5, 肤色跳变 skin-tone jumping ×4; then genuinely specific items: lip-shape deformation, brow disorder, shade jumping, teeth discolouration, eyeshadow block-jumping, lash clumping, patchy base, sponge deformation. This is the best negative design after e-commerce: a stability core plus a per-look failure list.
- **Outfit (8):** stability core in all 8; outfit change ×5, 发丝穿帮 hair break ×4, skirt/hem clipping and hairstyle jumping ×3, stiff gait ×2, shoe jumping ×2.
- **Tech review (8):** logo错误， 背景杂乱， 字幕水印 in all 8; hand deformity and shake ×7; then screen-content garbling, spec-caption errors, dial-number garbling, wearing continuity, typing misalignment. Text/number failure is the category's real risk and the negatives know it.
- **Drama/comedy/gaming/music (talking/performance):** lip-sync and audio-sync items move to the core （台词口型错位 in all 6 comedy; 音画不同步 in all 8 gaming), plus stiff expression.
- **Anime/brand/horror/wuxia (final block):** generic quality sets — 低质量 low quality, 模糊 blur, 变形 deformation, 比例失调 proportions, 水印， logo, 过度曝光 — the least useful negatives in the repo, closer to Stable-Diffusion-style quality tags than to video failure modes.

## 9. Negative-first debugging and the `fix` field

The README's method — add the failure to the negative prompt and re-run before touching the positive prompt — is only half of what the data actually teaches. Each entry's three `fix` recipes show the fuller method, and most fixes are **not** negative-prompt edits. They fall into five moves:

1. **Reframe to hide the failure.** Garbled packaging text → turn the box to its blank side or push into a partial close-up. Deformed fingers → palm-up flat hold, fingers together, fingertips out of frame. Face distortion → medium/long shot or profile, face close-up under 1–2 seconds, half-cover the face with hair or shadow. Label garbling → plain unlabelled bottle, label facing away. This is the dominant move: shrink, turn, blur or crop the thing the model cannot do.
2. **Simplify the action.** Slow the key action one notch and hold half a second; split a turn into two steps; slow the spin and keep the skirt's outer silhouette only; one finger at a time in nail close-ups; add a half-second pause between routine steps; keep each spoken line under ~8 Chinese characters, split lines into short sentences and record/splice in segments.
3. **Lock the variable.** Lock white balance/exposure/colour temperature (named Kelvin value) so skin, shade and product colour cannot drift; same lamp positions for before/after; tape marks on the floor for arm/product position; repeat the outfit description at every shot head; write the number as the only number on screen and check it twice; fix the indicator light to one named colour/state.
4. **Make it continuous to prove it.** For demo credibility: 一镜到底不剪辑 — one continuous take, no cut (absorption test, assembly, suction test, tasting reaction). If it looks fake, remove the edit that could be hiding the trick.
5. **Change the light, not the subject.** Steam/mist/rain invisible → move to the backlight side. Metal glare → dim the top light 30%, add diffusion. Yellow skin → drop fill to 4500K and lower saturation. Red blow-out → dim the red light 20%.

Two honest caveats. First, many fixes are real-world shooting advice ("iron the hoodie first", "use a fresh egg", "lower the room below 20°C so the chocolate doesn't melt", "turn off the air conditioner for clean audio") pasted into a generation-prompt library — useful as shot-design thinking, not executable as prompt text. Second, the final block's fixes are identical for all 8 entries in each category (live-commerce's three fixes are about shake, lip-sync and glare even for the Q&A and raffle entries), so the method degrades exactly where the English translation also stops.

## 10. Category-by-category patterns

### 10.1 E-commerce / talking-head sales （电商带货 24 + 直播带货 8) — the core for UGC

The 24 e-commerce entries are organised as six selling formats × ~4: **unboxing** （美妆/3C/零食/服饰/悬浮定格/盲盒）, **product demo** （地垫吸水/不粘锅煎蛋/保温杯防漏/精华液质地）, **before/after** （遮瑕/美白精华14天/衣柜收纳）, **UGC talking-head** （腮红种草/蓝牙音箱测评/桌面收纳架）, **scene placement** （香薰机/置物架）, **promo mechanics** （价格锚点/限时倒计时/直播切片×2/节日礼物×2). All 9:16, all reference-locked, 8–12s.

The talking-head format (MP014–MP016) has a strict three-beat sales structure worth stealing whole:

- **0–4s hook + product in hand:** greet, name the find, verdict first. "姐妹们，这个腮红我挖到宝了" (Girls, I found a gem of a blush); "这音箱我用了半个月，先说结论，值" (I've used this speaker for two weeks — verdict first: worth it); "租房党看过来，这个收纳架绝了" (Renters, look at this — this organizer is genius). Audience call-out + personal-use claim + verdict, in one short line.
- **4–8s demo on camera:** apply it / press play and show the bass vibration / snap the organizer together and load it. The claim is shown, not repeated.
- **8–12s verdict + CTA + freeze:** "显白又自然，冲它" (Brightening and so natural — go get it); "续航30小时，宿舍党闭眼入" (30-hour battery, dorm essential); "免打孔、承重稳，链接在左下角" (No drilling, rock solid, link bottom-left). One spec number maximum, audience named again, product raised, smile held.

Camera for talking-head: 35mm f/2.0, eye or chest height, static medium shot with slight handheld feel, push in only for the demo beat, pull back for the verdict. Light: frontal soft light (ring light 4800K for beauty, daylight + warm desk lamp for tech, warm 3500K home light for lifestyle) with catchlights named （眼神光清晰）. Sound: clear voice first, room tone light, action sounds (dabbing, button click, snap-fit click) distinct, music underneath. Negatives: lip-sync, muffled audio, stiff expression, subtitle typos, hand deformity, clutter. Fixes: shorten lines to ≤8 characters, record-then-sync or segment-and-splice, lavalier close-mic, lock colour temperature for shade truth.

The live-commerce 8 (MP303–MP310) cover opening hook, flash-sale countdown, detail demo, co-host Q&A, raffle, clearance, talent-plus-product, and after-sales Q&A. Each has exactly one written line, delivered inside a three/four-beat structure that ends by pointing at the screen （指向屏幕下方/左下角小黄车 — point below the screen / at the cart icon). The best of them (MP305 detail demo, MP309 talent demo) show the product being used while the line makes one claim: "质地很轻盈，吸收很快，成分都写在这里" (The texture is light, it absorbs fast, the ingredients are all written here); "这副耳机听现场弹奏特别清楚，戴着也不夹耳朵" (These earphones make live playing sound especially clear, and they don't pinch your ears). Weaknesses: no reference-lock language in the prompt text despite the flag, identical negatives/fixes, untranslated English, and a generic "young female host, bright smile" subject with no identity description — the reference image is expected to do all the work.

Demo and before/after entries contribute the credibility grammar: symmetric equal light for comparisons, same arm/angle/light for Day 0 vs Day 14, one continuous take for absorption/suction/assembly, tissue-press proof, thermometer number held in frame, "标注只写Day 0与Day 14" (labels say only Day 0 and Day 14). Unboxing entries contribute foley-first sound (ribbon, magnetic snap, crinkle, crunch) and the texture close-up beat (twist the lipstick bullet, droplet hanging on the dropper, serum stretching on the back of the hand). Promo entries are the weakest for realism — animated price tags and ticking countdowns are exactly the rendered-text failure the negatives warn about — but their fix (static caption, one number, system font, lower-third placement) is the right retreat.

### 10.2 Selfie / vlog / POV (12 + 12)

Selfie entries define the camera as the phone itself: "自拍Vlog视角：人物手持手机自拍，镜头即手机视角" (Selfie-vlog perspective: the person films herself with a phone; the lens is the phone's view), 24mm f/2.0 front-camera equivalent, eye height, person centred slightly high, slight handheld shake, "真实生活感" (true-to-life feel). Beats are greet → activity → sign-off, with one or two short spoken lines and the rest carried by ambience and music. Boyfriend-POV inverts it: 28mm f/2.0 first-person, the boyfriend never in frame except a hand or forearm, eye-height handheld with slight shake, no dialogue, only laughter and room sound. Both are strong camera-grammar templates and weak everything-else templates: identical negatives, identical fixes, identical grade ("明亮通透的日系质感，肤色干净透亮，饱和度适中，轻微磨皮不过度" — bright translucent Japanese look, clean luminous skin, moderate saturation, slight smoothing but not excessive) and a ring-light sentence pasted into metros and airports. The slight-smoothing line is also the opposite of an imperfection-first realism recipe; borrow the camera, not the skin.

### 10.3 Fashion portrait / outfit / beauty (10 + 8 + 10)

Fashion is editorial posing grammar: reference-locked face/hairstyle/makeup/build, rule-of-thirds placement, walk → orbit → look-back freeze → push-in, three-point softbox rig, film grain, muted premium grade. Beautiful structure, zero spontaneity; every entry ends in a freeze. Outfit entries are the same grammar at lower intensity (walk, turn, freeze; garment motion must not be cut mid-swing; wrinkles left natural, not smoothed away — "服装褶皱自然不要刻意抚平" is a rare imperfection-positive instruction). Beauty is the realism high point of the whole library: "肤质保留真实毛孔感，磨皮不要过重，妆容边缘不要锐化过度" (keep real pore texture in the skin, don't over-smooth, don't over-sharpen makeup edges), "特写只在妆容完成处停留，不要全程贴脸" (close-ups only where the makeup is finished, don't stay glued to the face), slow the hands half a beat, lock colour temperature, product/makeup colour truth first, hold the final reveal one second, no stickers, no filter switch before the end. If one block of this repo feeds a realism recipe, it is MP267–MP276.

### 10.4 Product / tech review / food / local discovery (8 + 9 + 12)

Tech review is e-commerce demo grammar applied to specs: rotate the body, macro the screen, one number on screen (benchmark, 120Hz, 120bpm, 1.2kg, 200AW, 42,000 vibrations/min, 1,000 lumens), night-mode sample pop-up, freeze on the body. Food is steam-and-sizzle grammar: backlight for steam, oil sheen, one bite with a reaction, foley louder than music. Local-discovery （探店） is the closest thing to a real UGC talking format outside e-commerce: handheld 35mm follow-in with slight breathing feel, host reference-locked, greet at the door, show the signature thing in close-up, one short line to camera ("走，涮起来" — come on, let's dip it), freeze. Its negatives are entry-specific and physical （毛肚消失 the tripe vanishing, 筷子畸形 deformed chopsticks, 老板变样 the owner changing appearance).

### 10.5 The rest, briefly

- **Multi-shot beat-cut (12):** four 2–3s vignettes, same person/outfit/home, cuts on the beat; fix = open each vignette with a same-angle reference close-up to re-lock the face. Useful for segmented generation.
- **Transitions/outfit-change (8):** locked camera, blink/turn/mirror/door as the cut point, identical light before/after so the swap doesn't jump in brightness; outfit change allowed only at the named switch point.
- **Period/fantasy/wuxia/anime (10+10+8+8):** 16:9 spectacle, low reference use, perspective/colour-oversaturation negatives; little UGC transfer except rim-light and grade language.
- **Cinematic/drama/comedy (8+10+6):** the performance block — staged emotion, restrained acting, line only at the peak, lip-sync negatives, practical-light motivation (warm lamp vs cold window). Comedy adds real-life imperfection: dark circles kept consistent all film, coffee spilled on the shirt, tired skin under 6500K fluorescents.
- **Documentary/travel/outdoors/fitness/dance/pets (9+6+8+6+8+8):** movement and environment grammar; dance/fitness negatives centre on choppy motion and limb deformity; pets on eye placement and body deformation.
- **Wedding/parenting/career/real-estate/auto/gaming/music-MV/education (8×7+10):** genre templates; gaming/music contribute audio-sync discipline, education contributes text/formula garbling avoidance, real-estate contributes "distortion controlled so edges don't bend" and window-exposure control.
- **Long-form (6):** three/four-act 15–20s structures with voiceover lines per act and camera grammar that progresses (push-in → orbit → pull-back); the only entries that think beyond 12 seconds.
- **One-liners (10):** English one-liners over full Chinese structure — a reminder that the short prompt is a summary, not the recipe.
- **Health/finance/crafts/brand/horror (8×5):** final-block templates; health/finance contribute compliance negatives, crafts contributes "fingers must not cover the key step", brand/horror contribute generic quality negatives of little value.

## 11. Best example prompts (quoted, MIT with attribution)

### MP014 — UGC talking-head: blush (the single best talking-head entry)

ZH: 画幅9:16竖屏，时长12秒，全片锁定同一主体、同一场景，不换人、不换产品、不跳背景。主体：女生手持一块，以参考图为准，色号，对镜口播，妆容自然。场景：卧室梳妆台，背景虚化，台面只留腮红与一支刷子。光线：柔和环形灯光4800K正面打亮面部，眼神光清晰，肤色红润。运镜：35mm f/2.0前置自拍视角，轻微手持感，机位与眼睛齐平。分镜动作：0-4秒人物举起产品打招呼，台词：姐妹们，这个腮红我挖到宝了；4-8秒上脸试色，手指点涂晕染；8-12秒展示妆效，台词：显白又自然，冲它，定格笑容。风格：闺蜜分享感，真实亲切，语速自然，暖调柔光，蜜桃色腮红自然不突兀，肤色红润，背景虚化干净。声音：清晰人声口播为主，环境音轻，配轻音乐。避免：口型不同步、面部扭曲、产品变形。执行要点：全程锁定白平衡与曝光，主体始终居中构图，关键动作放慢一档并停留半秒，成片逐帧检查产品完整与文字清晰。

EN: "Vertical 9:16 video, 12 seconds. Subject: a young woman holding a [blush] (match the reference image; shade [peach]) and talking to camera. Setting: a bedroom vanity, soft blurred background. Lighting: gentle ring light, bright face. Camera: front-facing selfie angle with a slight handheld feel. Timeline: 0-4s, she raises the product and greets: 'Girls, I found a gem of a blush'; 4-8s, she applies it on her cheek, blending with a finger; 8-12s, she shows the finish: 'Brightening and so natural, go get it', holding a smile. Style: best-friend sharing vibe, real and warm. Audio: clear voiceover-style speech, quiet ambience, light music. Avoid: lip-sync mismatch, distorted face, warped product."

Negative: 口型不同步、面部扭曲、产品变形、logo错误、背景杂乱、字幕错字、手部畸形、收音浑浊、表情僵硬、画面抖动过度 (lip-sync mismatch, face distortion, product deformation, wrong logo, cluttered background, subtitle typos, hand deformity, muffled audio, stiff expression, excessive shake). Fix: shorten each line to ≤8 characters or record audio first and sync lips to it; lock ring light at 4800K for shade truth; lavalier close-mic and turn off the air conditioner.

### MP015 — UGC talking-head: Bluetooth speaker (verdict-first structure)

ZH beats: 0-4秒人物开场白：这音箱我用了半个月，先说结论，值；4-8秒按下播放键，音箱震动特写，展示低音；8-12秒总结：续航30小时，宿舍党闭眼入，举起产品定格。Style line: 数码博主测评感，语速利落，结论先行 (tech-creator review feel, brisk pace, verdict first). EN: "0-4s, he opens: 'I have used this speaker for two weeks, verdict first: worth it'; 4-8s, he hits play, close-up of the speaker vibrating with bass; 8-12s, he wraps up: '30-hour battery, dorm essential', raising the product for the freeze frame." Fix worth keeping: the spec caption shows only one number （续航30小时） and is checked twice; split lines into short sentences, record in segments, splice.

### MP011 — Before/after: concealer (comparison discipline)

ZH (key lines): 主体：一支，以参考图为准，色号，与同一张脸左右对比，左右光线完全一致。光线：均匀面光5200K左右对称打亮，左右肤色一致，无单侧阴影。分镜动作：0-3秒手指点涂遮瑕于左脸痘印；3-5秒海绵蛋轻拍晕开，边缘融合；5-8秒左右脸同框，左脸瑕疵隐形、右脸保留原样；8-10秒人物微笑转头，展示自然妆效。风格：真实美妆测评，拒绝滤镜感，妆效自然…左右肤色零断层，遮瑕边缘柔和，高光克制。
EN: "Subject: a [concealer] (match the reference image; shade [natural]) shown in a left-vs-right split on the same face… Lighting: even facial light, consistent skin tone both sides… 5-8s, both sides in frame, left side flawless, right side untouched… Style: honest beauty review, no heavy-filter look. Avoid: mismatched skin tone across the split, visible concealer edges, distorted face."
Fix: matched lamps both sides, locked camera; less product, many light pats; halve the amount and turn off beauty smoothing, keep only natural light, if it looks mask-like.

### MP001 — Product unboxing: lipstick gift box (texture grammar)

ZH beats: 0-3秒丝带缓缓抽开，礼盒盖移开，产品露出；3-6秒手指旋转膏体或按压泵头，质地特写，膏体表面光泽清晰；6-10秒产品立于掌心，镜头环绕半圈展示包装反光。Light: 窗光为主光，色温5200K从左侧45度打入；右侧LED补光棒色温4500K、亮度40%压暗阴影；台面铺白色反光板提亮底部。Style: 肤质细腻无磨皮感 (fine skin texture, no smoothing look), low-saturation warm white, soft highlights, slight film grain. Sound: paper friction and cap click clear, ambience very light, no dialogue. EN mirrors this cleanly ("opens on a macro top-down close-up… fingers twist the bullet or press the pump for a texture close-up… camera orbits halfway around it, catching the packaging sheen").

### MP006 — Blind-box unboxing (the most "real vlog" e-commerce entry)

ZH: 运镜：35mm f/1.8手持微晃开场，2秒后稳定推近，机位贴近桌面高度。分镜动作：0-2秒手指摇晃盲盒，凑近耳朵听；2-5秒撕开封口抽出卡片，先看卡不看娃；5-8秒手办亮相，人物惊喜捂嘴，定格手办特写。风格：真实开箱vlog感，情绪饱满，手持真实感…声音：摇晃沙沙声、撕包装声与惊喜轻呼真实。EN: "Camera: slight handheld wobble, stabilizing into a push-in at 2s… 0-2s, fingers shake the box and hold it to the ear; 2-5s, the seal is torn and the card is pulled out, card first, figure unseen; 5-8s, the figure is revealed, the person gasps and covers their mouth." Note the deliberate imperfection arc: wobble first, stabilise for the reveal; suspense beat (card before figure); reaction before product freeze.

### MP065 — Selfie vlog: morning routine (camera grammar)

ZH: 竖屏9:16，全片10秒。自拍Vlog视角：人物手持手机自拍，镜头即手机视角，以参考图为准：长相、发型、浅灰睡衣全片一致。场景：清晨卧室与卫生间，阳光透过窗帘。光线：晨光暖金，柔和明亮。运镜：自拍手持，轻微晃动，真实生活感。分镜：0-3秒刚睡醒对镜头打招呼，揉眼睛伸懒腰；4-6秒卫生间洗漱，挤牙膏、水花飞溅；7-10秒餐桌前举起咖啡和吐司，对镜头比耶微笑。…镜头用24mm f/2.0前置视角，等效自拍焦段…机位保持自拍视线高度，人物居中偏上。
EN: "Vertical 9:16, 10 seconds. Selfie vlog perspective: the person films herself with a phone, the lens is the phone's view. Keep her identical to the reference image throughout: same face, hairstyle and light-grey pajamas… Camera: selfie handheld, slight shake, true-to-life feel. Shots: 0-3s just waking up, greeting the lens, rubbing sleepy eyes and stretching; 4-6s washing up in the bathroom, squeezing toothpaste, water splashing; 7-10s at the table holding up coffee and toast, flashing a peace sign and smiling."
Keep the camera definition and beat shape; discard the pasted ring-light/smoothing boilerplate that follows in the Chinese.

### MP053 — Boyfriend POV: kitchen (POV discipline)

ZH: 第一人称男友视角：男友全程不入镜，只偶尔出现手或前臂。女主以参考图为准：长相、发型、碎花围裙全片一致…运镜：第一人称手持，轻微晃动，贴近生活。分镜：0-2秒她低头切菜，刀工利落；3-5秒男友的手递上番茄，她接过嫣然一笑；6-8秒她夹起菜尝一口，眼睛弯成月牙点头称赞。声音：切菜声、油锅滋滋、轻笑…无对白，仅轻笑与环境人声。
EN: "First-person boyfriend POV: the boyfriend never appears on camera, only an occasional hand or forearm… Camera: first-person handheld, slight shake, close to real life… Audio: chopping, sizzling oil, soft laughter. Avoid: boyfriend on camera, face changes, outfit changes, deformed limbs, flicker, watermarks or subtitles."
Fix: if the boyfriend appears, rewrite him as only a hand or forearm and delete all full-body/face description — subtraction as a prompting move.

### MP267 — Beauty: red lipstick swatch (skin realism)

ZH: 9:16竖屏，10秒，美妆实拍质感，口红试色正红一笔。主体：女主角长相、妆容、发型全部以参考图为准，全程保持一致，手持正红色口红对镜微笑，一笔涂满上唇，色泽饱满，抿唇后轻转侧脸展示，结尾手持口红眨眼wink。…光线：窗外自然光为主光，色温约5000K，柔和均匀，面部受光细腻，唇部加一盏环形补光，色泽真实不偏色。运镜：50mm f/1.8，0-3秒中景固定机位，3-6秒缓慢推近至唇部特写，6-8秒侧脸展示，8-10秒拉回中景眨眼。风格：美妆实拍风，肤质细腻真实，色泽饱满准确。…避免：换脸、唇形变形、色号跳变、牙齿变色，画面无字幕无水印。成片注意肤质保留真实毛孔感，磨皮不要过重，妆容边缘不要锐化过度。剪辑点落在动作切换处，产品与妆容色彩优先保真，色温全程锁定，结尾留一秒展示再收尾，展示时不要加任何贴纸。
EN: "9:16 vertical, 10 seconds, realistic beauty-shot quality. The woman's face, makeup and hairstyle strictly follow the reference image and stay consistent throughout… 3–6s slow push-in to a lip close-up as she glides it across her upper lip with rich color payoff; 6–8s she presses her lips together and turns slightly to show the shade; 8–10s pull back to medium shot as she winks holding the lipstick. Soft bright light, natural skin texture… Avoid: face change, lip distortion, shade shifting, teeth discoloration, watermark, subtitles."

### MP305 — Live-commerce detail demo (Chinese only; repo English is untranslated)

ZH: 竖屏9:16，时长12秒。主体：一位细心的主播坐在演示桌前，双手展示一款护手霜的质地与包装。场景：干净明亮的演示桌，白色背景板，产品与试用装一字排开，旁边放着绿植点缀。光线：柔光箱从两侧打亮，顶部补光消除阴影，产品表面无刺眼反光。镜头：85mm中长焦，光圈f/2.0，俯拍与平拍结合，近景为主，运镜缓慢推近到手部特写，横移展示包装细节，再回到中景。分镜：0-3秒中景，主播微笑打招呼并拿起产品，镜头缓慢推近；3-7秒手部特写，她挤出膏体涂抹，展示质地与吸收效果；7-10秒镜头横移扫过包装文字与成分说明；10-12秒回到中景，她举起产品总结卖点并看向镜头。风格：专业细致、干净清爽、值得信任。声音：…台词“质地很轻盈，吸收很快，成分都写在这里”。色调：清新明亮，白色干净，产品色彩还原准确。避免画面出现抖动、过曝、杂乱背景与口播不同步，保持主体清晰、节奏自然。
(My translation: 12s vertical; host at a demo table shows hand-cream texture and packaging; softboxes both sides, top fill kills shadows, no harsh product glare; 85mm f/2.0, push to hand close-up, pan across packaging text, return to medium; beats: greet and pick up → squeeze and spread, show absorption → pan the ingredient text → hold up, summarise, look at camera; one line: "The texture is light, it absorbs fast, the ingredients are all written here.")

## 12. Realism assessment (for merging into a UGC realism recipe)

**What this library is good at:** structure, continuity discipline, and failure avoidance. Timed beats that tile the duration; parameters first; reference lock-lists per category; camera height relative to body/furniture; named focal length per format (24mm selfie, 28mm POV, 35mm talking-head, 85mm beauty, 100mm texture); four-layer sound with relative levels and exact foley; one-number-on-screen text discipline; symmetric-light comparison grammar; one-continuous-take credibility; and a fix repertoire based on reframing/simplifying/locking rather than re-rolling.

**What it is not:** an imperfection library. 真实 (real) appears in 166 prompts and 自然 (natural) in 203, but they usually modify colour, light or pace, not skin or behaviour. 毛孔 (pores) appears in 5 prompts, 瑕疵 (flaws) in 1, 不完美 (imperfection) in 0, 美颜 (beauty filter) in 0, and 磨皮 (skin smoothing) in 18 — usually as "轻微磨皮不过度" (slight smoothing, not excessive) or "无磨皮感" (no smoothing look). The default face is clean, luminous, ruddy, centred, smiling, evenly lit from the front, with catchlights, no shadows on the face, background one stop darker, exposure and white balance locked, movement slow and uniform, ending in a freeze. That is polished commercial realism — the opposite pole from handheld, imperfect, oversharing UGC. Specific conflicts to resolve when merging:

- **Centred subject + locked exposure/WB** (MP001–050 boilerplate) vs off-centre, auto-exposure phone footage. Keep the lock for product colour/shade truth; drop it for face/room realism.
- **Frontal ring/soft light, shadowless face** vs window light with falloff. The beauty block's window-key + small fill is the better default; the selfie block's ring light is boilerplate error.
- **Slight smoothing** vs pore texture. Beauty block already sides with pores; selfie block sides with smoothing. Choose beauty.
- **Freeze-frame endings and smile holds** vs natural trailing off. The library freezes almost everything; a realism recipe should keep the one-second reveal hold for product, not for the person.
- **No voice design.** Accent, age, timbre, distance-to-mic, room echo and speech imperfections are absent. The library's audio realism is foley and levels only; voice realism must come from elsewhere.
- **Dialogue is sales copy, not speech.** Lines are short, clean and claim-shaped. The ≤8-character line rule and segment-and-splice fix are lip-sync engineering, useful, but they optimise for sync, not for natural speech.
- **Handheld is rationed.** Slight shake/breathing feel, stabilising for the reveal, shake listed as a negative in 83 entries. The blind-box arc (wobble → stabilise) is the usable compromise.

Net: treat this repo as the **skeleton and the failure list**, not the skin. Its templates decide where things go and what must not break; realism texture has to be layered in from other sources.

## 13. Inconsistencies and marketing (brief)

- README headline says 366 prompts / 41 categories — true in the JSON. But the same README then says "本库全部 186 条提示词均为原创撰写" (all 186 prompts are original) and heads its category table "分类（41 类，共 186 条）" (41 categories, 186 total) while listing only 20 categories summing to exactly 186. The README is a 186-entry document with a 366-entry headline pasted on; 21 categories (local-discovery, education, drama, beauty, wedding, real-estate, parenting, auto, gaming, music-MV, outfit, career, outdoors, live-commerce, health, finance, crafts, anime, brand-film, horror, wuxia) plus one extra food and one extra documentary entry are undocumented.
- The comparison table says the rival library has 205 entries, 76 full-text and 128 excerpts (76+128=204), under a heading that calls it "the 204-entry library". Arithmetic is loose throughout.
- "每条中英双版" (every entry in Chinese and English) is false for MP303–MP366, whose English is an untranslated template. "一句话指令" one-liners are one line only in English. The documented JSON schema omits 8 of 19 fields, and `fix` changes type in the final block.
- The web generator/Space is claimed but not linked and not in the repo; the placeholder system in the data covers product specs only, with example values pre-filled, and there is no price placeholder despite the README mentioning price.
- Quality is stratified, not uniform: MP001–050 and the beauty/drama blocks are entry-specific; MP051–100 pads prompts with duplicated section expansions (and contradicts itself — multi-location vlogs that also demand "same scene throughout", ring lights in airports, outfit-change entries whose avoid-list bans outfit change); MP303–366 reuses identical negatives/fixes/camera/grading across whole categories and pastes real-world shooting advice into fixes. Prompt length floors (400 Chinese characters minimum), identical sets, and repeated boilerplate sentences (one execution-points sentence ×50, one selfie avoid-list ×12) indicate large-scale templated generation. "366 original prompts" is better read as ~366 template instantiations of uneven specificity.
- Beat timings inside prompt text sometimes leave one-second gaps (0–3s, 4–6s, 7–10s) while the `shots` field tiles continuously (0–3, 3–7, 7–10); the two timing systems disagree in the selfie/multi-shot blocks.
- Difficulty labels do not track complexity in any verifiable way (all ASMR beginner, all transitions intermediate, period/fantasy mostly advanced); treat as genre tags.
- Copyright holder in LICENSE (kkvlove) differs from the account name (aprilwu1988); the inspiration library is CC BY 4.0 while this one is MIT, with an unverifiable no-copying claim.

None of this makes the library useless — the structure, negatives and fixes are genuinely extractable — but counts of "366" should not be mistaken for 366 equally considered prompts, and the final 64 entries should be used in Chinese only.

## 14. Merge-ready compact extract

### 14.1 Templates

**Master structure (README + verified):**
`Aspect + duration → subject (reference-locked, lock-list named) → scene → lighting (key/fill/rim, Kelvin, background stops down) → camera (focal length, aperture, height vs body/furniture, movement) → timed beats tiling the duration (one action + one camera behaviour each) → style/grade (temperature, saturation restraint, highlight/shadow behaviour, skin guard, grain) → sound (ambience < action foley, music underneath, dialogue policy) → avoid top-3. Separate negative field: 8–12 items.`

**Talking-head sales (MP014–016):**
`9:16, 12s. [Person] holding [product] (match reference; [shade/spec]), talking to camera, natural makeup. [Home setting], blurred background, only product + one tool on surface. Frontal soft light [4800K], catchlights clear. 35mm f/2.0 front/selfie angle, slight handheld, eye height. 0–4s raise product, hook line (audience call-out + personal-use claim / verdict first); 4–8s demo on camera (apply / press play / assemble); 8–12s show result, verdict line (one spec number + audience + CTA), hold product, smile. Friend-sharing style, natural pace. Clear voice first, light room tone, action sounds distinct, music underneath. Avoid lip-sync mismatch, face distortion, product deformation.`

**Live-selling beat (MP303–310):**
`9:16, 10–12s. Host centre-frame in stream room, product wall behind. Three-point soft light, rim on hair. 50mm f/2.8 eye level medium, slow push-in then slight pan. 0–3s greet/wave, point at product wall; 3–7s pick up product, demo/detail; 7–10/12s point below screen / at cart, one claim line only. Ambience room tone, action sounds, music low under dialogue. Avoid shake, overexposure, clutter, lip-sync mismatch, text over face, oversaturation, product glare.`

**Selfie vlog camera (MP065):**
`Selfie-vlog perspective: she films herself with a phone, the lens is the phone's view. Identical to reference: same face, hairstyle, [outfit]. 24mm f/2.0 front-camera equivalent, eye height, person centred slightly high, handheld slight shake, true-to-life feel. Beats: greet → activity → sign-off; one or two short spoken lines only, bridge with ambience and music.`

**POV camera (MP053):**
`First-person POV: camera person never in frame except occasional hand/forearm. Subject identical to reference. 28mm f/2.0, eye height, handheld slight shake, close to real life. No dialogue, only laughter and room sound. Fix: delete all full-body/face description of the camera person.`

**Product demo / before-after (MP007, MP011, MP012):**
`Lock same subject/scene; no person/product/background change. Symmetric equal-brightness light both sides, same angle/light for before and after, labels only "Day 0 / Day 14". One continuous take, no cut, for the proof action. Texture close-up beat (droplet, stretch, sheen). Lock white balance/exposure; key action slowed one notch, hold half a second; final frame-by-frame check: product intact, text legible, fingers complete, sound layers clear.`

**Beauty realism suffix (MP267–276):**
`Keep real pore texture, don't over-smooth, don't over-sharpen makeup edges. Close-ups only where the look is finished, don't stay glued to the face. Slow hands half a beat. Cut points on action changes. Product/makeup colour truth first, colour temperature locked throughout. Hold the final reveal one second, no stickers, no filter switch before the end.`

**Variant rule:** change one named axis (pace / temperature / scale / music), restate duration+aspect, re-assert subject/outfit unchanged and avoid continuity breaks/person-swaps.

**Placeholder rule:** product noun + 1–3 verifiable spec slots (size/colour/capacity/on-screen number), pre-filled with plausible values; one number on screen maximum.

### 14.2 Top negatives by frequency (merged synonyms, for merging)

Watermark 278 · flicker 221 · subtitles 220 (+combined/typo variants) · face-swap 113+52 · light-jumping 108 · deformed limbs 103 · low clarity 88 · excess noise 85 · stiff expression 84 · camera shake 83 · blur 76 · deformed hands 71 (+finger items 44/23/26) · cluttered background 70 · outfit change 52 · ghosting 52 · background jumping 44 · audio–video desync 40 · overexposure 40 · background continuity break 38 · colour distortion 37 · face deformation 37 · extra limbs 35 · choppy motion 32 · colour banding 28 · outfit colour change 26 · dragging pace 24 · lip-sync mismatch 24 · product deformation 22 · wrong logo 20.
Cluster entry counts: text/watermark/logo 355, deformation 321, flicker/light-jump 238, background/continuity 237, hands/limbs 235, face/identity 234, exposure/colour 205, blur/noise 191, shake/stutter 132, stiffness 103, audio 92, pacing 47.
Category cores: e-commerce = shake/clutter/hands/product-deformation/logo/dragging-pace + product-specific; talking = lip-sync/muffled/stiff/subtitle-typos; selfie/POV = identity set + phone/boyfriend-in-frame; beauty = stability core + makeup-change/skin-tone-jumping/shade-jumping; live = shake/overexposure/clutter/lip-sync/text-over-face/glare (identical all 8).
Debugging order: add failure to negatives and re-run first (README); then fix by reframing (blank side, profile, medium shot, fingertips out), simplifying (slow half a beat, split the turn/line), locking (Kelvin/WB/exposure, tape marks, one number), proving continuity (one take), or relighting (backlight for steam, dim/diffuse for glare).

### 14.3 Best examples to carry forward

MP014 blush talking-head (hook→demo→verdict/CTA, ≤8-char lines, 4800K lock, lavalier fix) · MP015 speaker (verdict-first, one-number caption) · MP016 organizer (audience call-out, assembly proof, link-bottom-left CTA) · MP011 concealer split-face (symmetric light, no-filter style, halve product/turn off smoothing) · MP001 lipstick unboxing (texture beat, bounce board, no-smoothing skin) · MP006 blind box (wobble→stabilise, card-before-figure suspense, gasp reaction) · MP007 bath-mat demo (one-take absorption proof) · MP065 morning selfie (phone-as-camera definition, 24mm, greet→activity→sign-off) · MP053 boyfriend POV (hand/forearm only, subtraction fix) · MP267 lipstick swatch (pore texture, close-up rationing, colour-temperature lock, one-second reveal) · MP305 live detail demo in Chinese (85mm hand close-up, one claim line, point-and-summarise ending) · MP187 hotpot local-discovery (handheld follow-in, one line to camera, physical negatives) · MP257 drama cold open (staged emotion, eyes lead, line only at peak, restrained acting).
