# Meet Shukla — How to Clone Any UGC Video with Muse Video 2

Source: Meet Shukla (@meetshukla_), X Article, "How to clone any ugc
video with Muse Video 2 (no video to video, prompts included)".
https://x.com/meetshukla_/status/2133676809472651331

Method in one line: remake a successful talking video with a new
person — no video-to-video, no character sheet, no reference clip.
One clone from a written prompt alone, two from a single photo as
first frame. Same prompt also run through a second model for
comparison; both delivered every line in order.

## Step 1 — Exact words plus timestamps

Transcribe every word of the original, with the second each line
begins. Worked example: six lines starting at 0.0s, 4.3s, 10.2s,
13.5s, 17.6s, 21.3s; speech ends at 24s; 83 words total. Clone only
the speaking portion, not the whole original.

## Step 2 — Match movements to lines

Review the original at 2 frames per second and log hands and face
per line: what the hands do during each line, expression throughout,
eyes closing for a beat mid-sentence, and so on. One action per line,
taken from the original — this is why both models' clones performed
the key action at the same second as the original.

## Step 3 — Prompt in eight ordered parts

1. **Camera** — found-footage real TikTok already unfolding, not an
   ad. Phone propped at face level, locked off, tiny wobbles when the
   desk is bumped. Key prop nearest the lens.
2. **Room and prop** — lived-in specifics (night dorm, fairy lights,
   dark green bedspread, corkboard, white desk) and the prop described
   in full (dark chocolate sponge, big buttercream swirl, gold
   sprinkles). Phone-camera quality spec: mild sharpening, flat HDR,
   slight shadow noise, light compression, natural warm colours.
3. **Person** — an entirely new person, not the original creator's
   face. Hair, real skin with visible pores, shine on nose, barely
   any makeup, outfit, one or two small accessories (thin chain, hair
   tie on wrist).
4. **Acting** — one clear register held throughout (completely
   deadpan, half-lidded eyes, slow blinks, never smiles; or
   exhausted-but-caffeinated best-friend rant). Looks into lens while
   hands work.
5. **Audio** — voice only, close to phone mic, slight small-room
   echo; contact sounds named (chopstick clicks, cake tearing,
   chewing, ice rattling, fabric rustle); no music; instruction to
   say each quoted line once, in order, in its allotted interval, at
   a stated pace, small breaths between lines. Start talking
   immediately. Exact lip sync.
6. **Timed lines and actions** — each line at its exact time, paired
   with its Step-2 action. Beats of roughly 3–7 seconds.
7. **Two quiet seconds at the end** — no words, slow continuing
   action (eating, sighing, phone tilting down). This is a cushion:
   if the model runs late, the last line lands in silence instead of
   being cut.
8. **Micro-details and exclusions** — blinking, small breaths, crumbs
   on lip, ignored hair strand, eyes flicking to the prop; no beauty
   filter or airbrushed skin; no captions, subtitles, text, graphics,
   logos, or recording interface. One unbroken real-time shot, no
   cuts, no slow motion.

## The word budget — the hardest-won rule

- **~80 English words per 30 seconds** is the safe budget.
- 83 words in 30s had room to spare; the same 83 words squeezed into
  26s ran ~1.4s late by the end, shrinking the final quiet cushion
  to ~0.3s.
- 130 words (Hinglish) in 30s fell ~2s behind midway and lost the
  final line past the cutoff.
- **Other languages work** — Hindi lines came out nearly word for
  word — but feed fewer words than English. Type non-English scripts
  manually; speech-to-text mangles them.
- The model lags on fast talkers: use fewer words or more quiet
  seconds.
- Meta's prompting guide says the model follows prompts best around
  10s and loosens on 30s takes, yet 26s and 30s clones kept every
  line in order. Long single takes are viable for talking UGC.

## Image-to-video variant

One photo as first frame, same eight parts. Describe the photo's
person in the prompt; otherwise invent face, hair, outfit. Trim the
script to budget before generating (a 40s/118-word original was cut
to 83 words plus 2 quiet seconds). Observed slip: midway through one
remake the room got slightly brighter and wider than the photo.

## Observed slips and drift

- One line opening swapped ("And…" for "I mean…"); everything else in
  order. Expect small word swaps; verify by transcription.
- Speech drifts late cumulatively (~1.4s over 26s) — the quiet ending
  absorbs it.
- Unrequested additions appear (a paper liner on the cupcake).
- Hairstyle can change against the prompt on other models; props can
  over-generate (a cupcake becoming a crumb heap bigger than the
  original).
- Generation time and cost vary hugely by model for the same prompt
  (~2 minutes vs 31 minutes in the comparison).

## Rules distilled

1. Exact words, each line timestamped.
2. One action per line, logged from the original at 2 fps.
3. ~80 English words per 30s; fewer for other languages.
4. Final 2 seconds quiet, always.
5. Write a different person; never clone the creator's face.
6. Eight-part prompt order: camera → room → person → acting → audio →
   timed lines → quiet ending → micro-details/exclusions.
7. Label AI clips as AI if publishing.
