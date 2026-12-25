# Ori Silver — Hyper Realistic AI UGC Ads with Muse Video 2

Source: Ori Silver (@OriSilver), X Article, "How to make hyper
realistic AI UGC ads with Muse Video 2 on Maxfusion AI (beginner
guide)". https://x.com/OriSilver/status/2133657009555644710

Method in one line: take a real UGC ad that is already working, keep
its script word for word and its timing, and remake it with a new
person, room, and product from a single text prompt — no character
sheet, no reference photo, no start frame. Two worked examples: a
power-bank garage ad (30s, real ad running 78 days) and a cookware
kitchen ad (28s).

## The key lesson

Write the prompt as directions for a real person filming themselves
on their phone, not as an ad brief. The model was trained on huge
amounts of Facebook/Instagram-style video; the closer the prompt
sounds to an ordinary TikTok, the closer the output. Include the
phrase "not an ad" deliberately.

## The 7-part prompt order

1. **Camera** — where the phone sits and how it moves. Propped on a
   workbench just below the chin tilted up, or on a kitchen island at
   chest height low enough that ceiling lights show. One continuous
   take, phone never moves — except a tiny jolt when something is set
   down on the surface it rests on.
2. **Setting** — lived-in room with ordinary clutter named item by
   item (pegboard, boxes on metal shelves, hanging extension cord;
   bowl of lemons, stack of mail), plus phone-camera traits: slight
   over-sharpening, flat HDR, a bit of noise/grain in shadows,
   compression, muted natural colour. Smooth cinematic footage is
   what gives AI away. Face a little darker or flatter/greyer than
   the background, the way phone auto-exposure actually renders it.
3. **Creator** — never just "good-looking." Real skin: visible pores,
   shiny forehead, stubble, under-eye shadows, no makeup, flyaway
   hairs. At least 2–3 small flaws named; flaws make them believable.
   For a close-up no-makeup creator, add an explicit line forbidding
   beauty filter / airbrushed / plastic skin — bare faces are the
   most likely to come out too smooth.
4. **Product** — describe it as to a friend who has never seen it:
   colour, size (compare to a familiar object, e.g. deck of cards),
   material, pointable parts, words printed on it. A plain bottle
   needs little; anything with cables, ports, stands, or print needs
   every part named.
5. **Script** — real transcript word for word, split into timestamps
   every 3–7 seconds, each beat pairing the person's action with the
   exact line in quotes. This steers the whole video.
6. **Human details** — quick breaths, small stumbles, eyebrows up on
   key words, fingers partly covering the product, hands slightly out
   of focus near the lens, focus hunting when the product nears the
   lens, lip press before speaking, eyes flicking down to the product
   and back. Instruction that lip movement matches speech exactly.
7. **Audio** — only their voice, phone mic, room echo, plus specific
   room sounds (cable click, magnetic snap, box knock, fridge hum,
   faint fan, distant car, bird outside). "No music" — nobody filming
   in a garage adds a soundtrack.

## Timing derived from word count, not guessed

Take the real ad's length, count transcript words, give each line the
same share of time as the real creator. Preserve the speaker's pace:
a fast talker at ~4.5 words/sec and a slower one at ~3.7 words/sec
both held their moments — actions land at about the same seconds as
the original (product at lens on the arrival line at 0:00, feature
shown on its line around 0:10, point-down-to-link close around 0:27).
Formula: line seconds = total seconds × (line words ÷ total words).
Example: a 30s, 130-word ad gives a 26-word line about 6 seconds.

Any winning ad becomes a template: same transcript shape and timing,
new person, room, and product over it.

## Settings

Text-to-video, nothing attached. 9:16, 720p. Length = the real ad's
length rounded up (29.4s → 30s, 27.5s → 28s). 30 seconds is why this
works for UGC: most talking-to-camera ads run under 30s, so the whole
ad fits one take with no stitching.

## Making your own version — change 3 things

- **Setting** matching the real buyer: garage, kitchen counter, car,
  bathroom mirror. Keep the everyday mess and the phone-camera line.
- **Creator:** age, skin, hair, clothes, at least 2–3 small flaws.
- **Lines:** same kind and order as the real ad. Two proven shapes:
  arrival → one feature per sentence → deal + link; or tried-many →
  where she got it → what it does → casual closing endorsement.
  Ending move worth stealing: reach out to the lens to stop the
  recording, hand filling the frame as it cuts.

## Adding references (untested by the author, a starting point)

Up to 20 reference images, 5 videos, 5 audio clips; attachments are
@image1, @image2 in order. Suggested: @image1 = character sheet
(front/side face + full body), @image2 = clean product photo. Only
two prompt parts change: the creator part drops face description and
instead instructs keeping face/skin tone/hair exactly as @image1
while retaining the realism details; the product part points to
@image2 and instructs keeping shape/colour/parts/printed text
exactly. Camera, room, timestamps, human details, audio unchanged.
Quoted dialogue with speaker is how dialogue should be written for
this model. Optional: attach a short real-voice clip as audio
reference if the voice sounds off.

## Failure modes observed

- **Small product details change** (an extra port asked on the end
  appeared as three ports along the top). Attach a product photo if
  exactness matters.
- **Inconsistent sound level** between generations — one ad came out
  ~15 dB quieter than the other, almost silent on a laptop speaker.
  Level the audio before posting.
- **Unrequested additions** — a tattoo or ring that wasn't in the
  prompt. A character sheet fixes this for a recurring creator.
- **Voice is the weakest link** — some viewers only realise it is AI
  once the person talks; picture is ahead of sound.
- **Literal model** — vague prompt, vague video.
- **Ceilings:** 30s and 720p. Fine for UGC, too short and soft for
  longer formats.
- Label AI ads as AI, up front.

## Always-kept lines

"Not an ad" · one continuous take · phone-camera traits line ·
real-skin details · exact lip-sync · "no music".
