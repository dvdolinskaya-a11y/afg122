# Compact version for vidIQ (≤ 3,900 characters, hard limit 4,000)

vidIQ `vidiq_generate_video` accepts a prompt of at most 4,000 characters. The full master
(~14k filled) is for Google Flow / Gemini. For vidIQ, fill THIS skeleton with the SAME decisions
(dossier, set, moves, colour, card) compressed to short phrases. The skeleton alone is about
2,700 characters, which leaves about 1,200 for the fills. Budget per fill: product + components
+ branding ≤ 450, model ≤ 150, set + light ≤ 250, each shot slot ≤ 60, card ≤ 150.

Rules for compression: keep every timecode, every shutter, the BRANDING LOCK words verbatim,
the ONLY-text list, the hero eye-lock and the static card. Cut adjectives, not facts. Moves:
use the first 3–6 words of the chosen mode's move ("fast push-in, focus racks sharp").
Count the characters before delivery (`len`) and trim fills until the total is ≤ 3,900.

```text
Product reference attached{REFS}. Execute exactly; do not redesign. 10.0s lookbook film with sound: 15 hard-cut shots + static end card, cuts on a 120 BPM eighth-note grid, no dissolves. {FORMAT_SHORT}.
A stills photographer (never seen) shoots a campaign; every cut is a photo: a crisp DSLR shutter fires on the first frame of each shot at 0.00 0.50 1.00 1.25 1.50 2.00 2.50 3.00 3.75 4.25 4.50 5.00 5.50 6.00 6.75 8.00, the last loudest; none after 8.00. Motor-drive burst at 1.00-1.50.
PRODUCT: {PRODUCT_SHORT}. Lettering verbatim: {BRANDING_SHORT}. 1:1 with the reference in every shot, unchanged by camera moves.
MODEL: {MODEL_SHORT}. Real skin with pores, vellus hair, T-zone sheen, flyaways; live micro-expressions; asymmetric editorial poses, on thirds; eyes never to lens before the hero. Natural hands, five fingers, never over lettering.
SET: {SET_SHORT}. Exposure constant, no flash.
CAMERA: 50mm wide deep focus, 35mm medium, 50mm close, 85mm macro; natural perspective; smooth dolly/slider/gimbal moves, no zoom; fine sensor grain, soft shadow noise. COLOUR: {COLOUR_SHORT}.
MUSIC: {MUSIC_SHORT}, 120 BPM half-time, instrumental, low under shutters; soft chord at 8.00 decays to silence at 10.00.
SHOTS:
0.00 macro 85mm, unidentifiable fragment of {D4}; {M1}
0.50 close-up, face on {S2_THIRD} third, eyes down {S2_LOOK_TARGET}; {M2}
1.00 medium-close low angle, perched on {SEAT}, knee raised{S1_PRODUCT_NOTE}; {M3}
1.25 wide, full reveal, weight on one leg, {S4_HAND_ACTION}; {M4}
1.50 medium, seated, {S5_POSE}; {M5}
2.00 wide low angle, three-quarters away, {S6_ADJUST_ACTION}; {M6}
2.50 medium high angle, legs crossed, {S7_POSE}; {M7}
3.00 macro, {D2}, lettering sharp and legible; {M8}
3.75 macro low angle, {D1}; {M9}
4.25 wide flash-frame, head bowed; {M10}
4.50 backlit profile, {S11_D4_ACTION}; {M11}
5.00 close-up three-quarter, head turns away; {M12}
5.50 medium, {S13_D3_ACTION}; {M13}
6.00 macro, {S14_D4_REVEAL}, raking light; {M14}
6.75-8.00 HERO 85mm face, background soft: eyes down, {GESTURE_SHORT}, at 7.70 eyes lock the lens, ghost of amusement, not a smile; {M15}
8.00-10.00 END CARD, locked off: flat {CARD_BG}, centred {CARD_LOCKUP_SHORT}{CARD_LOGO_REF_NOTE}. ONLY text: {ONLY_TEXT_LIST}, exactly as written. Fade to black 9.60-10.00 with the sound.
AVOID: changed product or lettering; added fasteners or tabs; extra words; different face between shots; hands behind body or on logos; malformed fingers; smiles; flash; zoom; whip pans; moving card; plastic skin; {COLOUR_NEGATIVES_SHORT}; {SEPARATION_NEGATIVE}; vocals; whooshes.
```

`{REFS}`: ` + brand logo` / ` + model` when attached. `{FORMAT_SHORT}`: `Vertical 9:16` or
`Widescreen 16:9`. `{COLOUR_SHORT}` (NEUTRAL REALISM): `true-to-life, neutral white balance,
cool daylight, no colour styling`; `{COLOUR_NEGATIVES_SHORT}`: `yellow or amber cast`.
`{GESTURE_SHORT}`: the closing gesture in ≤ 15 words. For watches add after PRODUCT:
` Scale lock: case spans the wrist width, never changes size.`
