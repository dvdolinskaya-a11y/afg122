# Lookbook Film — Master Template (Google Omni, 10.0s) — версія Дарини

The frozen master. Fill only the `{SLOTS}`, apply the category adaptation, choose the set
variant, the camera mode (`{M1}`–`{M15}`) and the colour block, and deliver as ONE block. Never
re-time the cut grid: it sums to exactly 10.00s and every timecode sits on the eighth-note grid
of 120 BPM (multiples of 0.25s). 16 camera setups, 16 shutter fires, one per cut, the last and
loudest revealing the end card.

Editing logic (Kuleshov pairs, built into the shot order):
- Shot 1 → shot 2: an unidentifiable macro fragment, then the model's face looking down at
  it → curiosity. The viewer wants to see the object, and the full reveal comes at 1.25.
- Shot 14 → hero: the material in raking light, then the eyes lifting to the lens →
  ownership / desire. The look is read as being about the product.
- The end card follows the loudest shutter, which pays off the whole rhythm.

## THE MASTER PROMPT (fill the {SLOTS}, paste as one block)

```text
Study the attached product reference image{LOGO_REF_NOTE}{MODEL_REF_NOTE}. Every fact about the
product, the model, the set and the brand is specified below. Treat it as established ground
truth and execute it exactly. Do not re-analyse, reinterpret or redesign anything.

Generate a single 10.0-second lookbook film with sound, edited as a rapid montage of 15 hard-cut
shots that opens on a mystery macro, accelerates through a motor-drive burst, decelerates into a
held hero shot and then resolves into a static brand end card. That makes 16 camera setups in
total, joined only by hard cuts. This is a cut sequence, not a continuous take. No dissolves,
no morphs. All cuts land on the eighth-note grid of a 120 BPM track.

FORMAT: {FORMAT_CLAUSE}

PREMISE: A stills photographer is shooting the brand's new campaign, and a film crew is capturing
the session. The photographer is never seen. Every cut is the instant a photograph is taken,
and a camera shutter is heard firing on every single cut. The photographer works with
{LIGHT_PREMISE} only. No flash ever fires and the exposure never changes. The film ends on the
campaign's title card.

PRODUCT DOSSIER (established fact, never to be re-derived):
- HERO PRODUCT: {HERO_PRODUCT}
- {SCALE_LOCK_IF_WATCH}
- COMPONENTS (reproduce each exactly): {COMPONENT_INVENTORY}
- BRANDING LOCK (every logo, label and word on the product, verbatim): {BRANDING_LOCK}
- HARDWARE: {HARDWARE}
- SILHOUETTE: {SILHOUETTE}
- THE MODEL: {MODEL_SPEC}
- {STATE_CONTINUITY_IF_ANY}
- D1, base detail: {D1_FULL}
- D2, signature detail (the thing this product is sold on): {D2_FULL}
- D3, operable closure or hardware: {D3_FULL}
- D4, texture or material detail: {D4_FULL}
- CLOSING GESTURE (used only in the hero shot): {CLOSING_GESTURE}

REFERENCE LOCK (applies to every single shot): The product in the reference image is the hero.
Reproduce every component, colour, material, texture, finish, seam, proportion and piece of
hardware listed in the dossier with 1:1 fidelity to the reference image in every shot. Every
logo, label and word appears exactly as in the reference: same wording, same typeface, same
position, same size. If the dossier and the image ever seem to differ, the reference image wins.
The product keeps its exact design in every shot, however the camera moves. Treat the reference
as a physical sample, not as inspiration.

SUBJECT: The model defined in the dossier, identical in every shot. Real, un-retouched skin:
visible pores, fine vellus hair catching the backlight, a natural sheen on the T-zone, faint
under-eye texture, subtle natural asymmetry of the face. Individual flyaway hairs. Real
eyes: moist, with natural catchlights from the window and visible iris texture. {RING_LINE}
Calm, composed, quietly self-assured, with small live micro-expressions that change from shot
to shot (a distracted thoughtful look, a faint narrowing of the eyes, a breath before moving).
Posture is editorial and never stock: asymmetric, weight on one leg, body angled 30 to 45
degrees to camera, the hands always doing something. Hair and fabric are always in slight
natural motion, so every frame feels caught between movements. In shots 1 through 14 the eyes
are downcast or off-camera and the lens is never acknowledged. In the hero shot, and only
there, the model looks directly into the lens.

HAND RULE (applies to every shot): Any hand that appears belongs to the model, is attached to a
visible arm, and is in a natural, anatomically possible position with five cleanly separated
fingers. Hands only touch areas within comfortable forward reach: chest, waist, front pockets,
opposite wrist, collar, hair, head{HAND_REACH_EXTRA}. Hands stay away from every logo, wordmark,
label and piece of lettering, which remain fully visible at all times. When the detail being
photographed sits on the back or rear of the product, the frame holds only the product.

SET ({SET_MODE}, one location, identical in every shot): {SET_DESCRIPTION}

LIGHTING: {LIGHTING_BLOCK}

CAMERA AND OPTICS: A full-frame cinema camera on a gimbal and a slider. Each shot carries its own
lens, perspective and move, written into the shot. WIDE shots use a 50mm lens with deep
enough focus that the whole figure and the product are sharp, the face rendered at full detail
despite the distance. MEDIUM shots use 35mm, CLOSE-UPs 50mm, EXTREME CLOSE-UPs 85mm macro.
Natural lens perspective and realistic proportions, with no wide-angle distortion on the body.
Every camera move is a smooth physical dolly, slider or gimbal move (never an optical zoom).
Each move is motivated, starts on the cut and is still travelling or just settling when the
next cut lands. {CAMERA_MODE_LINE} Focus pulls are clean and land exactly on the subject.
Natural motion blur on movement. Real sensor texture: fine natural grain and soft luminance
noise in the shadows, consistent in every shot.

COLOUR: {COLOUR_BLOCK}

AUDIO — SHUTTER TRACK (highest priority, never drop): A crisp mechanical DSLR shutter fires
exactly 16 times, once on the first frame of every camera setup, at these timecodes and nowhere
else:

0.00 · 0.50 · 1.00 · 1.25 · 1.50 · 2.00 · 2.50 · 3.00 · 3.75 · 4.25 · 4.50 · 5.00 · 5.50 · 6.00 · 6.75 · 8.00

Each one has a sharp mirror-slap attack: dry, close-mic'd, the weight of a heavy pro body,
minimal reverb tail. Each is slightly different in pitch and level so it never sounds looped. The
three shutters at 1.00, 1.25 and 1.50 form one fast motor-drive burst. The shutter track runs at
full, constant level from 0.00 to 8.00, as loud and present at 6.75 as at 0.50. It never fades,
thins, drops out or stops early. The 16th shutter at 8.00 is the loudest and closest of all.
After 8.00 no shutter ever fires.

AUDIO — MUSIC BED: {MUSIC_STYLE} 120 BPM with a half-time feel. Instrumental only: no vocals, no
lyrics, no melodic lead, no build, no drop. It sits low beneath the shutters and never overtakes
them. From 7.60 it thins. On the final shutter at 8.00 it resolves into a single soft
sustained chord that decays slowly across the end card and reaches complete silence exactly at
10.00, in step with the picture.

AUDIO — ROOM: {ROOM_TONE} under the montage, gone by 9.00. No voiceover, no dialogue, no
whooshes or risers, no orchestral swell, no stock trailer music.

SHOT SEQUENCE: 15 hard-cut shots, then the end card. A shutter fires on the first frame of
every one.

0.00–0.50 — HOOK. EXTREME CLOSE-UP, 85mm macro, {S0_HOOK_ANGLE}. A mystery fragment of {D4} so
tightly cropped the product cannot yet be identified: pure texture, edge and light. {M1}
The frame holds only the material.
0.50–1.00 — CLOSE-UP, 50mm, eye level. The model's face sits on the {S2_THIRD} third, eyes
lowered {S2_LOOK_TARGET}, a distracted thoughtful look, a strand of hair moving. {M2}
1.00–1.25 — MEDIUM-CLOSE, 35mm, slightly low angle, the first frame of the motor-drive burst. The model perches
on the edge of {SEAT}, one foot planted, one knee raised with the forearm resting on it{S1_PRODUCT_NOTE}. {M3}
1.25–1.50 — WIDE, 50mm, chest-height camera: the full reveal and the middle frame of the burst. Full
body head-to-toe on the {S4_THIRD} third, weight on one leg, body angled 30 degrees, {S4_HAND_ACTION}.
The whole product is clearly visible for the first time. {M4}
1.50–2.00 — MEDIUM, 35mm, eye level, the last frame of the burst. Seated on {SEAT}, {S5_POSE}. The back straightens and
settles. {M5}
2.00–2.50 — WIDE, 50mm, low angle from knee height. Standing full body, angled three-quarters
away, head down; {S6_ADJUST_ACTION}. {M6}
2.50–3.00 — MEDIUM, 35mm, slightly high angle. Seated, legs crossed at the knee, {S7_POSE},
torso turned slightly camera-left. {M7}
3.00–3.75 — EXTREME CLOSE-UP, 85mm macro, square-on. {D2} fills the frame: texture,
stitching or joinery, edges, and every label, logo or piece of lettering fully visible, sharp,
geometrically stable and clearly legible from first frame to last. {M8} The frame holds only
the product detail.
3.75–4.25 — EXTREME CLOSE-UP, 85mm macro, low angle, on {D1} only, tightly cropped. One slow
movement: the material shifts and settles. {M9} The frame holds only the product.
4.25–4.50 — WIDE, 50mm, eye level. Standing full body, head bowed, weight on one hip, a single
flash-frame. {M10}
4.50–5.00 — EXTREME CLOSE-UP, 85mm, backlit. A sharp profile of head and shoulders; {S11_D4_ACTION}.
Background fully soft, the rim light tracing the vellus hair on the cheek. {M11}
5.00–5.50 — CLOSE-UP, 50mm, three-quarter angle. Head and shoulders, chin lifted slightly, a faint
narrowing of the eyes. The head turns a few degrees away from camera and stops. {M12}
5.50–6.00 — MEDIUM, 35mm, slightly high angle. Waist up. {S13_D3_ACTION}. Head down, watching
the hands. {M13}
6.00–6.75 — EXTREME CLOSE-UP, 85mm macro. {S14_D4_REVEAL}. Light rakes across the material,
revealing every fibre, grain and edge. {M14}
6.75–8.00 — HERO SHOT (1.25 seconds). EXTREME CLOSE-UP, 85mm, eye level. Very tight framing: the
face fills the frame, cropped just below the chin, head slightly camera-right of centre,
background fully defocused. {M15}
· 6.75–7.10 — Head angled slightly down, eyes lowered. Stillness, a single breath.
· 7.10–7.45 — {GESTURE_BEAT_ONE}. {HERO_HANDS_NOTE}{HERO_GLINT}. Unhurried.
· 7.45–7.70 — {GESTURE_BEAT_TWO}. One eye clearly and sharply visible, unobstructed, in
  focus: the sharpest point in the frame.
· 7.70–8.00 — The eyes lift and the visible eye locks directly onto the lens. Relaxed eyelid,
  soft brow, the faintest tightening at the corner of the cheek: the ghost of amusement, never
  a smile. Absolute stillness{HERO_HOLD_NOTE}.
8.00–10.00 — END CARD (2.0 seconds). On the 16th and loudest shutter, a hard cut to the
campaign's title card: a perfectly flat, static, locked-off, full-frame background in {CARD_BG}.
Centred on it, {CARD_LOCKUP_DESCRIPTION}, reproduced letter-perfect{CARD_LOGO_REF_NOTE}.{CARD_TAGLINE_LINE}
The same fine grain and soft texture lie over the card so it belongs to the film. The card does
not move, zoom, shimmer or animate, and it carries nothing beyond the lockup. The ONLY text
anywhere on the card, and anywhere in the film outside the product's own labels, is:
{ONLY_TEXT_LIST}. Spelling, casing, spacing and punctuation are exactly as written, with no extra
words, numbers or symbols. From 9.60 the whole frame fades smoothly and evenly to pure black,
completing exactly at 10.00 as the final chord reaches silence: picture and sound reach
zero together on the final frame.

AVOID: a hand or arm reaching around, behind or across the model's own body; a hand on the
model's back or shoulder blade; a disembodied hand or forearm; a hand covering or crossing any
logo, wordmark, label or lettering; extra, missing, fused or malformed fingers; rubbery hands;
two hands in the hero shot; eye contact with the lens before the hero shot; broad smiling,
grinning, laughing, winking or any comedic gesture; stiff mannequin posing, symmetrical stock
poses, arms hanging straight; a different face, body, product or location between shots;
altered, misspelled, restyled or reinvented logos, labels or lettering; added buttons, snaps, tabs, straps or fasteners that are not in the reference; the product changing
shape, size or design during a camera move; misspelled, duplicated, distorted or extra words
on the end card; any text overlay, caption or watermark other than the end card's approved text
and the product's own labels; camera flash, flash pops, exposure changes, brightness pulses,
white frames, strobing; dissolves or morphs between shots; optical zoom, crash zooms, whip pans,
shaky or jittery camera; any camera movement on the end card; warped or morphing seams; colour
shift between shots; {COLOUR_NEGATIVES}; plastic or waxy AI skin, airbrushed skin, poreless
skin, glossy doll eyes; wide-angle distortion of the body; {LOCATION_NEGATIVES}; background
people; duplicate people; floating limbs; face distortion; flicker; the shutter sound fading,
thinning or stopping before 8.00; any shutter after 8.00; silence in the second half of the
montage; audio ending before 10.00 or continuing past the fade; an abrupt hard cut to black at
the end; the end card appearing before 8.00; voiceover; vocals or lyrics; melodic lead lines;
EDM, trap, orchestral or trailer music; whoosh transitions; {SEPARATION_NEGATIVE}; {CATEGORY_NEGATIVES}
```

## Camera modes (`{CAMERA_MODE_LINE}` + `{M1}`–`{M15}`)

Ask the user once (default **DYNAMIC**). Paste the move sentences exactly into the shots. Moves
are written so they read in 0.25–0.75s and never cross lettering fast.

`{CAMERA_MODE_LINE}`:
- DYNAMIC: `The energy comes from decisive, fast-but-smooth moves that give every short shot momentum.`
- CALM LUXURY: `Every move is slow and graceful, barely perceptible in the shortest shots, giving a restrained, expensive feel.`
- STATIC: `The camera is on a locked tripod with an almost imperceptible handheld float; the energy comes from the cuts alone.` (In STATIC replace "on a gimbal and a slider" with "on a tripod" in CAMERA AND OPTICS.)

| Slot | DYNAMIC (default) | CALM LUXURY | STATIC |
|---|---|---|---|
| `{M1}` hook | `The camera pushes in fast while focus racks from soft to razor-sharp on the texture.` | `The camera creeps in slowly while focus racks from soft to sharp on the texture.` | `Locked off; focus racks from soft to sharp on the texture.` |
| `{M2}` | `The camera slides laterally left to right past the face.` | `The camera drifts slowly sideways.` | `Locked off with a faint float.` |
| `{M3}` | `A quick short push-in.` | `Almost frozen, the faintest push-in.` | `Locked off, almost frozen.` |
| `{M4}` reveal | `The camera pulls back quickly, revealing the full figure.` | `A slow short pull-back.` | `Locked off; still except breath.` |
| `{M5}` | `A smooth 15-degree orbit arc camera-left.` | `A slow 10-degree arc camera-left.` | `Locked off with a faint float.` |
| `{M6}` | `The camera tilts up fast from the product to the bowed head.` | `A slow tilt up from the product toward the head.` | `Locked off, framed head-to-toe.` |
| `{M7}` | `A steady push-in toward the product.` | `A slow push-in.` | `Locked off with a faint float.` |
| `{M8}` lettering macro | `A slow controlled creep-in; the lettering stays perfectly steady and legible.` | `A very slow creep-in; the lettering stays perfectly steady.` | `Locked off; the lettering perfectly steady.` |
| `{M9}` | `A slow tilt up along the detail.` | `A barely perceptible tilt up.` | `Locked off.` |
| `{M10}` flash-frame | `A fast lateral slide.` | `A slow lateral drift.` | `Locked off, motionless.` |
| `{M11}` | `A smooth arc around the profile, the backlight flaring softly at the edge of the hair.` | `A slow arc around the profile.` | `Locked off.` |
| `{M12}` | `The camera pulls back slightly as the head turns.` | `A slow drift back.` | `Locked off with a faint float.` |
| `{M13}` | `The camera tilts down to follow the hands.` | `A slow drift down toward the hands.` | `Locked off on the hands.` |
| `{M14}` | `A slow macro push-in following the raking light.` | `A very slow macro push-in.` | `Locked off; only the light moves.` |
| `{M15}` hero | `A slow continuous push-in that decelerates and comes to a complete rest at 7.70, exactly as the eyes meet the lens.` | `A barely perceptible push-in that settles to complete rest at 7.70.` | `The handheld float stops entirely: the only locked-off shot of the montage.` |

The end card is always locked off, in every mode.

## Colour (`{COLOUR_BLOCK}` + `{COLOUR_NEGATIVES}`)

Ask once (default **NEUTRAL REALISM**).

- **NEUTRAL REALISM (default):** `True-to-life colour as if straight from the sensor: neutral white balance, cool natural daylight, accurate skin tones with real variation (slight redness on the knuckles, nose and cheeks), no colour styling or film emulation. The palette is carried by {GRADE_PALETTE}. Natural highlight rolloff on the window, shadows open and neutral grey, never crushed. The product stays cleanly separated from the background at all times.`
  `{COLOUR_NEGATIVES}`: `a yellow, amber or sepia cast over the scene (the product's own colours stay exact); warm golden tint on the skin or the walls; teal-and-orange grading; heavy contrast or crushed blacks; oversaturated colour`
- **SOFT FILMIC:** `Muted filmic colour keyed to {GRADE_PALETTE}, neutral white balance. Gently lifted blacks reading as soft charcoal, never crushed. Desaturated outside skin tones{GRADE_PRODUCT_NOTE}. Soft highlight rolloff on the light source. The product stays cleanly separated from the background at all times.`
  `{COLOUR_NEGATIVES}`: `yellow, amber or sepia colour cast; warm golden tint on the skin; teal-and-orange grading; oversaturated colour`
- **WARM (only as the user's deliberate concept):** `Warm late-afternoon daylight as a deliberate concept, keyed to {GRADE_PALETTE}, while shadows stay neutral and skin stays true, never orange. The product's real colour stays exact. The product stays cleanly separated from the background at all times.`
  `{COLOUR_NEGATIVES}`: `orange skin; yellow-tinted shadows; the product's colour shifting warm; sepia tint`

## Slot rules

House rules first: **image/video models never decide factual text.** Every word is dictated
verbatim from a real source. **Zero invented numbers or claims**: a true, sourced claim is
allowed, but never compute or estimate one. Found → verbatim with source. Not found → ask the
user or offer the 10-option tagline flow. Source URLs ship with the delivery. Never write
the stop-words: photorealistic, flawless, perfect skin, 8K, ultra sharp, cinematic, beauty filter.

| Slot | How to fill |
|---|---|
| `{LOGO_REF_NOTE}` / `{MODEL_REF_NOTE}` | Add ` and the attached brand logo reference` / ` and the attached model reference` only when those images exist. |
| `{FORMAT_CLAUSE}` | See Formats. Default 9:16 unless the user picked 16:9. |
| `{LIGHT_PREMISE}` | Interior: `soft natural daylight`. Exterior: `flat overcast light`. |
| `{HERO_PRODUCT}` | Official name + category + how it is worn ("worn as a pair on the model's feet"). |
| `{SCALE_LOCK_IF_WATCH}` | Watches/bracelets only (see Category adaptations). Omit the line otherwise. |
| `{COMPONENT_INVENTORY}` | Every VISIBLE part with exact colour, material, texture, finish and proportion, using official names from research. When unsure, write "as shown in the reference image". |
| `{BRANDING_LOCK}` | Every logo/label/word: exact text, typeface description, precise position. End with "No other lettering exists anywhere on the product." |
| `{HARDWARE}` | Zips, buckles, eyelets, toggles: material, colour, finish, and exactly WHERE each starts and ends ("the zip continues up the front edge of the hood and stops partway, below the top of the hood"). Then name what is absent in positive form: "the hood is sewn on as one piece with the body; its edge is clean, with plain fabric only". None → "none visible". |
| `{SILHOUETTE}` | ONE word: boxy, relaxed, slim, cropped, oversized, structured, fluid. |
| `{MODEL_SPEC}` | Person provided → "the exact person in the attached model reference: same face, same age, same hair, same build in every single shot; identity never drifts" + wardrobe. No person → cast in context: age, skin tone with natural texture (freckles, moles, fine lines as fits the age), hair, presence, and an outfit in the separation palette (the product is the only saturated colour or metal on the body). |
| `{STATE_CONTINUITY_IF_ANY}` | Any operable state that changes (hood, zip, clasp) gets an explicit per-shot arc: "STATE CONTINUITY: the hood is down in shots 1–10; in shot 11 the hands raise it; from shot 11 to the end it stays up." Omit if nothing changes state. |
| `{D1..D4_FULL}` | D1 = base/lowest element; D2 = the signature detail the product is sold on; D3 = closure/hardware operable by hand; D4 = texture/layering/material. Full concrete phrases with official names. |
| `{D1}`, `{D2}`, `{D4}` (in shots) | A short 3–7 word noun phrase for the same detail, starting with a capital letter where it opens a sentence. If the product has NO lettering, replace the label/logo clause of the 3.00 shot with "the crisp edges and texture, sharp and geometrically stable from first frame to last" so the model does not invent a label. |
| `{S0_HOOK_ANGLE}` | The angle that makes the D4 fragment most abstract and tactile: `raking side light grazing the surface`, `low angle along the edge`, `straight down onto the weave`. |
| `{S2_THIRD}` / `{S4_THIRD}` | `left` or `right`, with air in the direction of the gaze. Alternate them (e.g. S2 left, S4 right). |
| `{S2_LOOK_TARGET}` | Where the lowered gaze lands: "toward the shoes", "toward the watch", "toward the cuff". |
| `{S4_HAND_ACTION}` | A non-stock hand action that keeps lettering clear: "one thumb hooked in a front pocket, the other hand tucking hair behind the ear". |
| `{CLOSING_GESTURE}` | Pick from the Gesture table (first match wins, then apply the category override) and paste the full gesture text. In the hero shot, SPLIT it across the two beats: beat one = the hand rises/approaches; beat two = it settles into its final position. |
| `{RING_LINE}` | Default: `A single understated band ring on the right hand.` DROP it when it competes with the product (ring, watch or jewelry near the same hand) or the separation rule forbids extra metal. |
| `{HAND_REACH_EXTRA}` | Footwear → `, or the shoes and laces when seated or holding them`; watch/jewelry → `, the watch and the opposite wrist`; outerwear → `, cuffs and hood`. Omit when not needed. The list must cover every scripted interaction. |
| `{SET_MODE}` / `{SET_DESCRIPTION}` | `interior only` + Variant A, or `exterior` + Variant B. See Set recipes. |
| `{SEAT}` | The single seat defined in the set ("the bentwood chair", "the granite slab"). |
| `{LIGHTING_BLOCK}` | Variant A or Variant B block from Set recipes. Never mix them. |
| `{GRADE_PALETTE}` | The product's real palette + the set's, in cool/neutral words: "the Tiger Yellow and black of the shoes against the pale grey plaster and pale oak of the set". Never "warm neutrals" unless WARM was chosen. |
| `{GRADE_PRODUCT_NOTE}` | SOFT FILMIC only: ` and the product's [colour]` when the product colour should stay muted; otherwise omit. |
| `{COLOUR_BLOCK}` / `{COLOUR_NEGATIVES}` | From the Colour section for the chosen option. |
| `{CAMERA_MODE_LINE}`, `{M1}`–`{M15}` | From the Camera modes section for the chosen mode. |
| `{MUSIC_STYLE}` | See Music presets. Adapt instrumentation and mood ONLY; tempo and structure are frozen. |
| `{ROOM_TONE}` | Interior: `Faint natural interior ambience`. Exterior: `Faint high-altitude wind and fine drizzle` (match the set). |
| Shot slots `{S*}` | Fill per Category adaptations. Verbs change, timecodes never. `{S1_PRODUCT_NOTE}` = how the product catches the eye ("with the yellow shoe on the raised foot near camera, catching the light"). Every S-slot must keep the product visible or motivate its absence. Every pose is asymmetric and editorial. |
| `{S5_POSE}` / `{S7_POSE}` | Seated poses that show the product: "one ankle resting on the opposite knee, the shoe toward camera", "forearm along the armrest, wrist forward". |
| `{S6_ADJUST_ACTION}` | A standing adjust that touches ONLY parts listed in the dossier: "a heel lift and toe pivot", "a palm smoothing the printed sleeve", "a fingertip adjusting the brim". Never a cuff, tab, button or strap that is not visible in the reference: the model will invent it. |
| `{S11_D4_ACTION}` | The backlit profile action with D4: "the hood rises over the head, rim light tracing the fabric edge", "both hands hold the shoe up beside the face". |
| `{S13_D3_ACTION}` | Operating D3 exactly as the product works: "the hands draw the main zip up to the collar", "the fingers tie the laces". |
| `{S14_D4_REVEAL}` | A tactile D4 macro: "the shoe cradled in hand, tilted so the suede nap catches the light", "a palm gliding across the shell, drizzle beading on the membrane". |
| `{GESTURE_BEAT_ONE}` / `{GESTURE_BEAT_TWO}` | Beat one = the rise/approach half of the gesture; beat two = the settle into the final position. For the no-hand gesture: beat one = the head begins its slow turn toward the lens; beat two = the turn completes, both eyes visible and sharp. |
| `{HERO_HANDS_NOTE}` | Hand gestures: `Exactly five fingers, anatomically correct, cleanly separated. ` No-hand gesture: omit. |
| `{HERO_GLINT}` | `The ring catches the light`, or `The watch catches the light` / the product equivalent. No-hand gesture: `Stillness`. |
| `{HERO_HOLD_NOTE}` | Hand gestures: `, hand held in place` (or `, hand and product held in place`). No-hand gesture: `, head square to camera, hands out of frame`. |
| `{CARD_BG}` | Official brand colour (name + hex if sourced), or the product's dominant colour, or a clean neutral. |
| `{CARD_LOCKUP_DESCRIPTION}` | The real lockup: mark + wordmark, colours, typeface character. |
| `{CARD_LOGO_REF_NOTE}` | With a logo reference attached: `, exactly as it appears in the attached brand logo reference`. |
| `{CARD_TAGLINE_LINE}` | With a tagline: ` Beneath it, in smaller capital letters with wide, airy letter-spacing: "{TAGLINE}".` With a verified FOMO line as well, add it as a second small line beneath. Without: omit. |
| `{ONLY_TEXT_LIST}` | Exactly the card's words: `"WORDMARK"` (+ ` and "TAGLINE"`, + ` and "FOMO LINE"`). Nothing else, ever. |
| `{LOCATION_NEGATIVES}` | Interior: `any exterior or outdoor location; more than one location; sterile white studio backdrop`. Exterior: `any interior location; direct sunlight, sunbeams or visible sky; the fog thinning or clearing between shots; the [anchors] changing shape or position; any second location; rain streaks smearing the lens`. |
| `{SEPARATION_NEGATIVE}` | Always: `the [colour] product blending into the background`. |
| `{CATEGORY_NEGATIVES}` | From the Category negatives menu. |

## Formats (`{FORMAT_CLAUSE}`)

- **9:16 (default)**: `Vertical 9:16, full-screen mobile portrait. Compositions are built for the vertical
  frame: full-body WIDE shots fill the frame height head-to-toe with minimal headroom, MEDIUM
  and CLOSE shots place the subject on a vertical third with air in the direction of the gaze, and
  macro detail shots fill the frame edge-to-edge.`
- **16:9**: `Widescreen 16:9. Compositions use the horizontal frame: full-body WIDE shots place the
  subject on a third with the set breathing around them; macro detail shots fill the
  frame edge-to-edge.`
- Also select the SAME format in vidIQ / Gemini / Flow. The clause reinforces the setting, it does not replace it.

## Closing-gesture table (first match wins, then check category overrides)

| Product | Gesture (paste in full) |
|---|---|
| Headwear | The right hand rises into frame from the lower left, palm angled toward camera, fingers extended vertically; the index fingertip comes to rest against the underside of the brim, the finger running vertically up the frame, the hand crossing the lower half of the face. |
| Eyewear | The right hand rises into frame from the lower left; index and thumb settle on the temple arm and push the frames fractionally up the nose, the hand framing one side of the face. |
| Raised collar / lapel / high neckline | The right hand rises into frame; the fingers close on the collar edge and draw it up toward the jaw, hand and collar together framing the lower face. |
| Jewelry / watch / ring | The hand wearing the product rises into frame with the product catching the light and comes to rest against the cheekbone, product uppermost and sharp, fingers relaxed against the skin. |
| Earrings / necklace (untested) | The right hand rises and tucks the hair behind the ear, revealing the piece, fingertips resting lightly at the jaw, the piece uppermost and sharp. |
| None of the above | The hands stay low and out of frame. The head, still angled down, turns slowly toward the lens, the turn completing and stopping square to camera with both eyes visible and sharp. |

**Overrides:** FOOTWEAR uses a hold: "the right hand rises into frame holding one shoe upright
with its tongue label toward camera, and settles level with the cheekbone, held still and
sharp, the face just behind it and slightly soft". WATCH worn on the left wrist: the LEFT hand
rises (the gesture hand must carry the product).

## Set recipes

**Golden rule: the set stages THE PROBLEM THE PRODUCT SOLVES**, not just the brand's tier.
Fashion/lifestyle → the stage is desire (a showroom world). Performance/outdoor → the stage is
the threat the product neutralizes (weather, terrain).

**Tonal separation rule:** the set palette is chosen by CONTRAST with the product, so the product
is the only mass of its tone in frame (black product → pale luminous set; vivid product → muted
set). Declare it inside the SET text ("so the black jacket is the only dark mass in the frame")
and pair it with `{SEPARATION_NEGATIVE}`.

**Colour rule for sets (no yellow):** describe materials in cool or neutral terms: pale grey
plaster, white-washed brick, cool travertine, pale ash or bleached oak, concrete, linen white,
slate. Avoid honey wood, terracotta, brass and warm beige unless WARM was chosen or the brand's
world truly demands it, and then let the daylight stay neutral.

**Decision:** fashion / lifestyle / luxury / beauty → Variant A. Performance / outdoor /
technical → Variant B. The user may override. **Tie-break for dual-identity products**: the
brand's CURRENT marketing positioning wins over the design's DNA. State the choice to the user
in one line.

### Variant A — INTERIOR (90–130 words)
1. Light source: a large diffused window or skylight, the daylight outside blown out to a pale, cool, luminous haze.
2. One anchor wall with real texture (brick, travertine, plaster, timber slats), in a cool/neutral tone.
3. 3–4 furniture pieces/props coherent with the brand's world, including ONE single seat
   (this becomes `{SEAT}`). No lettering on any prop.
4. Floor with visible material and finish (chosen for separation with the product).
5. One mood sentence: "airy, expensive, quietly lived-in, restrained luxury rather than a sterile
   white studio", adapted to the brand.

LIGHTING block (Variant A): `One large soft daylight source from behind and camera-left, neutral
and slightly cool in colour: the window wraps the subject with a luminous halo and gentle rim
separation on the shoulders and hair. Soft bounce fill from the floor. Soft-edged directional
shadows with real falloff across the face. Exposure and brightness absolutely constant across
every shot and every frame.`

### Variant B — ANCHORED EXTERIOR (performance/outdoor)
1. **Closed weather as nature's softbox**: thick overcast or fog. Flat, constant light justifies
   "exposure never changes" outdoors. NEVER sun or visible sky.
2. **Two fixed named anchors** present in every shot (e.g. a flat granite slab that doubles as
   the seat = `{SEAT}`, plus a weathered trail marker). "No horizon, no trees, no sky detail":
   short fog visibility deletes the variable background.
3. **Weather as functional demo**: if research confirmed a claim (waterproof…), stage it in the
   macros (drizzle beading on the fabric). Never invent function.
4. **Paired patches (mandatory)**:
   - PREMISE: `soft natural daylight` → `flat overcast light`.
   - LIGHTING block (Variant B): `Thick overcast fog as nature's softbox. Flat, soft, cool grey
     daylight, perfectly even from every direction, with gentle rim separation where the pale
     fog meets the subject. No sun, no visible sky, no hard shadows. Exposure and brightness
     absolutely constant across every shot and every frame.`
   - ROOM tone: wind/drizzle, gone by 9.00.
   - `{LOCATION_NEGATIVES}`: swap to the exterior set.
   - In the SUBJECT block, replace "natural catchlights from the window" with "soft catchlights from the bright fog".

## Category adaptations (verbs change; timecodes NEVER)

- **FOOTWEAR**: the hook macro = outsole tread, suede nap or knit weave; the standing adjust
  becomes a heel lift or toe pivot; "operate D3" becomes the closure action the product ACTUALLY has,
  seated and leaning forward (tie the laces, cinch the toggle lace, press the strap); the D4
  macros have the shoe cradled IN HAND, tilted toward the light; the backlit profile shot holds
  the shoe up in both hands. Gesture override: the hold. Poses keep the shoes near camera
  (raised knee, low camera on seated shots). Fill `{HAND_REACH_EXTRA}` with the footwear extension.
- **OUTERWEAR / SHELL**: the hook macro = membrane texture with drizzle beads (only if sourced) or
  a seam tape edge; interactions = velcro cuff, main zip drawn to the collar, hood raised backlit,
  hand gliding across the fabric revealing texture and seams. Gesture: collar (or hood framing the face).
  Any hood/zip state change needs the STATE CONTINUITY arc.
- **APPAREL (tees, knits, trousers)**: the hook macro = knit loops, weave or print edge; adjust a
  cuff or hem, smooth the fabric front, operate buttons if any; D2 is usually the print, label or cut.
- **HEADWEAR**: the product stays ON the head in every shot; the hook macro = crown stitching or
  brim edge; interactions = brim adjust with fingertips, never removing it; D2 = front logo/patch;
  gesture: headwear.
- **EYEWEAR**: worn on the face throughout (the face anchors the scale); the hook macro = acetate
  layers or hinge; interactions = one-finger bridge push, temple-arm adjust at the ear; D2 =
  temple/lens detail; gesture: eyewear. Category negatives are critical.
- **WATCH / JEWELRY (worn)**: the product on the LEFT wrist; sleeves pushed to mid-forearm in every
  shot; poses re-blocked wrist-forward (forearm across the raised knee, arm along the armrest,
  hands loosely clasped facing camera); the hook macro = dial texture or bezel edge under raking
  light; D-map: D1 = bracelet/links, D2 = the signature element (bezel, dial), D3 = crown or clasp,
  D4 = dial/texture under light; add the SCALE LOCK line: "SCALE LOCK (applies to every shot): the case is [size]. It
  spans the width of the wrist, never larger, never smaller, sitting snug against the wrist
  bone; it never slides along the forearm and never changes size between shots, however the
  camera moves." Gesture: the LEFT hand rises. In DYNAMIC mode use the CALM move for `{M8}` and
  `{M14}` (dial text is the most fragile element).

**Out of scope (decline)**: products held loose in the hand. Suggest `product-shot`,
`dynamic-ad-edit` or `cinematic-ad`.

## Category negatives menu (`{CATEGORY_NEGATIVES}`)

- **Apparel**: warped or doubled seams; stretched or melting fabric print
- **Outerwear/shell**: melting or wavy zip lines; warped or doubled laminated seams; hood
  merging into the shoulders
- **Footwear**: separated or melting sole; warped, tangled or extra laces; mismatched left and
  right shoe
- **Eyewear**: warped reflections in the lenses; doubled or bent frames; lens tint changing
  between shots
- **Watch/jewelry (worn)**: dial text warping, blurring or misspelling; watch hands melting,
  duplicating or jumping; the date window moving position; bezel details smearing; bracelet
  links melting or merging; the watch sliding along the forearm, changing wrist or changing
  size between shots; an oversized watch
- **Headwear**: the hat changing shape, height or fit between shots; warped stitching on the
  crown or brim
- **Earrings/necklace**: the piece changing size, shape or side between shots; chains melting or knotting

## Music presets (`{MUSIC_STYLE}`: instrumentation only; structure frozen)

- **Fashion/lifestyle (default)**: `A mellow downtempo instrumental beneath the whole film: dusty
  Rhodes electric piano with slow tape-warble, soft muted upright bass, brushed drums with
  light rimshot and soft kick, faint vinyl crackle and tape hiss. Relaxed neo-soul / lo-fi:
  unhurried, intimate, confident.`
- **Performance/outdoor**: `A cool minimal downtempo instrumental beneath the whole film: soft
  felt piano, airy ambient pads, a deep muted bass pulse, brushed percussion with a soft kick,
  faint tape hiss. Spare, atmospheric, confident.`
- **Street/sportstyle**: `A minimal dark downtempo instrumental beneath the whole film: deep
  sub-bass pulse, crisp muted hi-hats, a soft clipped kick, sparse metallic textures, faint
  vinyl noise. Restrained, cool, self-assured.`

## Timeline integrity (never edit)

Cuts at 0.00, 0.50, 1.00, 1.25, 1.50, 2.00, 2.50, 3.00, 3.75, 4.25, 4.50, 5.00, 5.50, 6.00,
6.75, 8.00, all multiples of 0.25s (eighth notes at 120 BPM). 15 shots (0–8.00s, hero = 1.25s)
+ end card (8.00–10.00) = 10.00s exactly. 16 shutters, one per cut, the 16th loudest, revealing
the card. Adapting a product NEVER changes a timecode, only the verbs and moves inside shots.

## Чекліст після генерації (видавати українською з кожною видачею)

- [ ] 10,0 с; 15 кадрів + картка; без розчинень і морфів; правильний формат
- [ ] Перші 0,5 с: інтригуюче макро, товар ще не впізнаваний; повне розкриття на 1,25
- [ ] Затвор чути на кожній склейці до 8.00, після нього тиша; серія motor-drive на 1.00/1.25/1.50
- [ ] Рух камери в кожному кадрі відповідає режиму; товар не деформується під час руху; картка нерухома
- [ ] Товар ідентичний референсу в кожному кадрі (лого, кольори, пропорції)
- [ ] Картка: написання бездоганне, нічого зайвого, правильний фон
- [ ] Колір: без жовтизни, шкіра жива (пори, пушок, природна нерівність тону), не пластик
- [ ] Модель на третинах, пози асиметричні, руки щось роблять
- [ ] Тональне розділення: товар єдина маса свого тону в кожному кадрі
- [ ] Стани (капюшон, блискавка) йдуть за аркою, не блимають
- [ ] Руки: п'ять пальців, видно руку до плеча, не закривають написи; погляд у камеру ТІЛЬКИ в hero
- [ ] Екстер'єр: туман постійний, якорі однакові, ні сонця, ні неба
- [ ] Затемнення закінчується рівно на 10.00, звук зникає разом із картинкою
- Криві літери на картці → спершу перегенеруй; 3 рази поспіль → спрости опис локапу і спирайся на лого-референс
- Товар «мнеться» в русі → для цього кадру постав рух зі спокійного режиму

## Worked micro-examples (from production tests of the original format)

- **Heritage sneaker (interior)**: hook = suede nap under raking light; D2 = the brand's side
  stripes; gesture = shoe held to the cheekbone, tongue label to camera; set = a sunlit atelier
  in pale plaster and bleached oak; card = product-colour background + exact lockup + current
  collection theme as the tagline.
- **Technical shell (anchored exterior)**: hook = drizzle beads on the membrane (sourced claim);
  hood arc declared shot by shot; fog ridge with a granite-slab seat + trail marker as fixed
  anchors; card = black + wordmark + the brand's active motto.
- **Steel watch (interior)**: hook = sunburst dial texture under raking light; left wrist +
  pushed sleeves + wrist-forward poses; D2 = the bezel; D3 = the crown; SCALE LOCK; dial
  lettering verbatim in the BRANDING LOCK and echoed in the macro shot; CALM moves on the dial macros.
