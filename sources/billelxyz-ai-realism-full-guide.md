# Billel — AI Realism using Muse 2 (Full Guide)

Source: Billel (@billelxyz), X Article, 11-minute read,
"AI Realism using Muse 2 (FULL GUIDE)".
https://x.com/billelxyz/status/2134231591895322866

His case study: a 15-second gift-opening video where the woman,
room, sweater, and tree are AI and only the product is real. He
claims 281,000 views in two days (his numbers, unverified here).
Version 1 with the same model flopped and looked like an ad;
between versions he changed neither model nor settings — only the
prompt. His breakthrough came from a gokayfem prompt that described
a moment of real life captured by someone who was there, rather
than describing an image.

## Why V1 looked like AI

The generic approach — UGC phone video, slight camera shake, pretty
25-year-old presenting the product, realistic skin — gives perfect
lighting, blurry fairy lights, a script recited into the lens.
Technically clean, and that is the problem: nobody films their life
that way. It reads as an ad pretending to be a phone video, and
viewers catch it in one second.

## The 6 rules of realism

1. **Nobody performs for the camera.** The big one. Once someone
   presents to the lens, it fails. She sells nothing; her boyfriend
   films her opening her gift and stays off camera. Capture a
   reaction, not a demo.
2. **The camera has an operator.** Generic slight shakiness means
   nothing to the model. Specify real operator flaws: framing
   follows a beat late, one misjudged zoom, autofocus hunts once
   when she pushes the product toward the lens.
3. **Details are specific and worn.** Generic cozy-room and
   realistic-skin wording produces the AI look. Pilling sweater,
   chipped nail polish, strands escaping the claw clip, yesterday's
   mascara, slight redness around the nose. New and clean looks
   fake; worn looks real.
4. **The background is alive.** Torn wrapping paper on the floor,
   two mugs on the coffee table, radiator under the window, small
   blinking tree in the corner. His borrowed line, used everywhere:
   leave the background alive.
5. **The sound is the room's sound.** No music, no clean ad voice.
   List 3–4 specific sounds — paper rustling under her knee,
   radiator ticking, neighbour's TV through the wall, the small
   click of the dome opening — and two voices with hesitations,
   breaths, and one line starting on the tail of a laugh.
6. **The character is locked with a sheet.** Text-only description
   makes the model invent an average, too-pretty face; a reference
   sheet gives it a real face to follow, flaws included.

## Step 1 — Character sheet

- One image, grey backdrop, four views: tight portrait, then
  full-length front, profile, and back at the same scale.
- The outfit on the sheet is the outfit in the video — the model
  keeps face and clothes.
- Ordinary physical description: moles, slightly uneven eyebrows,
  redness, exact nose and jaw shape. Never "beautiful", never
  "model". Write her like someone you'd sit next to on the subway,
  not an influencer.
- Prompt enhancer OFF, otherwise it beautifies everything written.
- Generate two sheets and keep the one with the right age.
- Photography specified like a real shoot: lens and aperture per
  view, soft even light, real skin with pores and fine facial hair,
  fabric creases and pilling, restrained saturation, no text or
  logos.

## Step 2 — Product photos

- One photo per element that must stay faithful, and **one dedicated
  close-up for every small detail** to be preserved. His V1 mistake:
  no close-up of the necklace, so a double-heart pendant became a
  single heart halfway through.
- Name each image in the prompt and state what to keep exactly as
  in that image. For the character sheet, state identity only —
  same face, eyes, skin, hair, outfit; ignore the grey backdrop and
  multiple views — or the model may return the backdrop or
  duplicate the person.

## Step 3 — The 10-block prompt structure

1. **Documentary opener** — an unguarded fifteen seconds of real
   life; candid vertical phone footage of the kind a boyfriend
   films for his own camera roll. Sets the tone for everything.
2. **Precise place and moment** — a city, a day of the week, a
   month. Not a generic cozy apartment.
3. **The character** — a name, an age, identified as the person in
   the sheet image, outfit, worn details.
4. **Who is filming** — named person, where they sit, stays off
   camera; honest handheld, one slightly misjudged zoom.
5. **The product** — every image referenced, keep-exactly
   instructions per image.
6. **A living set** — ordinary light (ceiling lamp, not studio),
   messy objects, leave the background alive.
7. **Camera flaws and no acting** — framing a fraction late,
   autofocus hunts once; no poses, no presenting, no theatrical
   acting.
8. **Sound** — 3–4 room sounds listed, then voices: two distinct
   voices, the phone holder louder, accurate lip sync, no music;
   each line once, in order, as if just thought of; hesitations and
   breaths kept.
9. **Timing** — three blocks (0–4s, 4–9s, 9–15s), each a physical
   action plus a short quoted line; unfinished lines; end on a
   spontaneous gesture.
10. **The ending** — they carry on as recording stops; natural
    motion, ordinary exposure, no slow motion, titles, subtitles,
    logos, or camera interface. The video stops mid-life, not on a
    final pose.

## Adapting it

Keep the structure; change place, character, product, and the three
lines. **Do not touch the camera and sound sentences — they are
what make it real.** Dialogue in the audience's language; the model
speaks whatever is inside the quotes. Image-reference syntax varies
by platform; swap the tags if needed.

Settings he used: 9:16, 720p, 15 seconds, audio on, four reference
images. Costs he reports: sheet under a cent; 15s video $0.60 on
fal ($0.04/s), $1.50 on Revana ($0.10/s).

## Limits

- Small objects stay small: a faithful necklace whose engraving is
  not readable. If a detail must be readable, give it its own close
  shot.
- It does not work every time; plan two or three tries for
  something specific.
- Realism is not a substitute for a good idea: the scene is what
  makes people watch to the end.
- A video this realistic can fool people; he states clearly that a
  product video is AI.

One-sentence version: don't ask the model for a beautiful image;
ask for a moment of real life filmed by someone who was there.
