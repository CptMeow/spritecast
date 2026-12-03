# Changelog

What changed in each version. The version is the one in `.claude-plugin/plugin.json`; Claude Code offers an update when it goes up.
Changes made because of a report or a request are marked *(feedback)*.

## 0.36.5 — 2026-12-02 — a held sword kept out of the sizing

- Fixed *(the user: "the grander knight's sword is bent")*: making a head bigger or smaller scaled everything above the neck about the
  head's middle - a sword held up beside the head was pushed aside at the neck's height and came out bent. Only the head's columns are
  scaled now (`charlib.rescale_head`), and a head is measured without what is thin - a blade held up was read as head, its tip as the
  crown (her head made 1.2 times as big).
- Fixed *(the user: "it suddenly gets bigger here")*: a move's size against the mannequin was measured with the held sword in it - a long
  sword held up over the head read as the figure drawn tall, and the grander knight's ready stance was cut 6 % small, her cut jumping
  bigger after it. The mannequin's stick and the drawing's thin parts are left out of that height now (0.1 % between them).
- Fixed *(the user: "going into the attack, her head suddenly gets smaller - in the wide-legged stance")*: a move not joined to another
  (`between`, `still`) kept the head size it was drawn with - the grander knight's ready stance under her walk's. Such a move's heads are
  now sized to the walk's (where the face turns the same way, 0.87-1.15).
- **bodyedit.py: Whole size** *(the user: "that one frame may be drawn small - let me make the whole of it bigger")*: a slider that makes the
  frame (or every frame of the move) bigger or smaller about the feet, no box needed (`{"scale": k}` in `<move>-edits.json`).
- **Hand changes laid on a hi-res copy** *(the user: "the quality got worse - cut it again at this size, from the start")*: `cut` also writes
  `out/<move>-hi.png`, every step of the cut replayed at 2-4 times the game's size; bodyedit.py lays the changes on that and makes each frame
  small once - laid on the game-sized strip, a frame made bigger was resampled again and came out soft. (Actions; the walk as before.)
- README: the lizard's GIF taken off the top *(the user)*; both GIFs drawn again with the fixes.

## 0.36.4 — 2026-12-02 — the dash in the level-up GIF

- The README's GIFs without the combo *(the user: "its finish is low")*: Rain Girl's fight GIF is a ready stance, the cut, the lightning
  dash and the shot; the level-up GIF swaps the combo for the lightning dash *(the user)* - Quaternius's `Sword_Dash` composed onto each
  look's mannequin (`motions/dash-fight.json`), drawn for the three looks ($0.18), `dashfx.py` for each, the camera following each look in
  its column while the scene darkens. Captions in the six READMEs changed to match.

## 0.36.3 — 2026-12-02 — room for the glow, the dash in the fight

- Fixed *(the user: "the effect is cut off at the top on the sideways cut")*: the body's glow - its halo at the hit and the afterimage's soft
  edge - reach past the drawn body, and the effect's cell ended 2 px past it: the glow was cut flat at the top. The cell now leaves 0.16 of
  the height round the body.
- Rain Girl's fight GIF: the lightning dash (`dashfx.py`) between the combo and the shot *(the user)*, the shot fired from where it lands;
  the level-up GIF drawn again with the glow's room.

## 0.36.2 — 2026-12-02 — the bullet out to the engines

- **`export.py` carries a shot's bullet** *(before a Reddit post: "the exporter does not carry the bullet yet" - now it does)*: Godot and Phaser
  send it themselves on the frame it fires on, from the muzzle, into the character's parent / the scene - Godot's `fired(bullet)` signal and
  `spritecast_bullet.gd` (it flies, flickers, frees itself; `hit()` plays the burst), Phaser's `onShot(bullet)` and `bullet.hit()`, `c.bullets`;
  Unity's prefab gets a `SpriteCastShooter` (its `Fired` event; `SpriteCastBullet.Hit()` for the burst; a root flipped by a negative scale
  shoots the other way); Aseprite its strips beside the file. Checked in Godot 4.7, Phaser 3.90 and Unity 6: fired on the shot's frame, at
  the muzzle, 1152 px (11.52 units) a second, west mirrored, the burst shown and gone.
- Fixed: a swing's effect went out to the engines in the order its frames were drawn, while the body went in the play order picked in
  bodyedit.py - with frames held (a heavy hit), the effect ran on ahead of the body. It is laid in the play order now, its cells again for a
  frame held.
- A set of attacks alone (no walk drawn) now gets its `character.json` too, so `export.py` packs it.

## 0.36.1 — 2026-12-02 — a smoother, showier lightning

*(the user: "smooth the lightning too, and showier")* - the lightning trail's jags eased into a crackle, three thin strands round its bolt, a
soft crescent of its colour inside the arc widening toward the blade (`"band"`), a wide glow, sparkles along it, a streak of light through the
flash at the cut; its tail faded by its place along the arc (by the chord, a nearly round crescent faded wrong), the newest part at full.
Where the tip's points are not on one circle, their corners are cut round (Chaikin) instead of joined by a curve that could kink. And the bolt
follows the blade's real path *(the user: "the first sideways cut - a horizontal arc?")*: the 3D now records the tip's dense path for each effect
frame (render.json "tip_paths"), so a sideways sweep round the body comes out the flat arc it is (a cut up or down keeps the circle fitted to
its tips, its big round crescent - the user: "why was it taken out?") (with one point a frame it was a short curl); only the
current stroke, only while the tip is fast - the rise and return after a cut flicker out instead of drawing a hook. A sideways cut wraps the
body in a ring of lightning at the blade's height *(the user: "round the character, as the ring round her before")*, its far half behind the
drawn body, spreading and fading over four frames. For weight *(the user: "the motion feels flippant")*: the level-up GIF's
frames held where it matters (the wind-up long, the hit held, the return slow - plays.json, no drawing); and *(the user: "polish the
effects")* the flash moved to the hit with a streak along the cut (a burst of short bolts tried, left off - "the flash alone"), sparks falling from it, and each frame's bolt drawn three
times (`"variants"`, "per_frame" cells) so a held frame crackles.
- **Effects in bodyedit.py** *(the user: "does the editor show the effects? turn them off and on frame by frame")*: each move's effect drawn in
  the thumbnails, the play order and both plays (an **Effects** switch hides it); **⚡ on / off** under each frame turns it off there -
  `out/fx-off.json`, the game's strip made so at once, kept on every new cut (`<move>-trail-full.png` keeps the effect whole). And by kind
  *(the user: "by kind too")*: a lightning effect is cut in layers (`<move>-trail-layers/`: 3d, bolt, flash, ring, sparks) - each kind turned
  off on the frame being set or on every frame (`fx-off.json` {move: {"*": [...], "ring": [...]}}).
- **Lightning round the body** *(the user: "lightning round her too, besides the blade's trace" - then "the character lit up, bright")*:
  an afterimage (the last two poses a glowing outline), the body washed with light and a halo at each hit, and a strike from the blade
  down into the ground at the strongest hits - three new kinds (after, glow, strike), each turned off by frame in bodyedit.py. The
  level-up GIF and Rain Girl's fight GIF (its cuts now lightning, its shot the muzzle flash) drawn again with them and the frames the user
  turned off.
- **A held frame's effect pulses** *(the user: "a frame held after the move - the motion still, the effect's brightness changing")*: each
  frame's three effect variants now also differ in brightness (`"pulse"` [1, 0.6, 0.85]) - a hit held still flickers bright, dim, bright.
- **A bullet for the gun** *(the user: "the gun has no bullet - better to make one?" - "orange, like the muzzle flash")*: a shot's effect
  (`"muzzle"`, its `"bullet"`) now gives a bullet - a pointed copper slug, lit from above, with a faint orange streak behind
  for its speed *(the user, showing real bullets: "a bullet looks like this")* (`out/<move>-bullet.png`, 3 frames) and a burst for where it
  lands (`out/<move>-impact.png`, 5 frames) - not in the body's sheet (a bullet crosses the screen, past any cell): creature.json `"bullet"`
  says the frames it fires on (the flash's), where it leaves (the muzzle as marked in bodyedit.py, else the 3D's), its direction and speed,
  for the game to send it. Rain Girl's fight GIF shows each shot's bullet flying off.
- Fixed: bodyedit.py's big frame view did not follow the effect switches - it now draws the effect by kind; the faint whole effect it showed
  (the muzzle marking's) only in Muzzle mode.
- Fixed: bodyedit.py would not open a set with sheets of four moments (hurt, down) - they have no anchor; they are left out of its moves. The level-up
GIF drawn again with it.

## 0.36.0 — 2026-12-02 — a lightning dash, and the free moves everywhere

- **A lightning dash** *(the user: "an effect like a lightning-flash dashing cut, with what we have")*: `dashfx.py` - a move drawn in place (a
  lunge, Quaternius's `Sword_Dash` baked with its ready stance: `motions/dash-fight.json`) carried across in an instant, a jagged bolt left along
  its path (two strands, branches, a glow round a white core, flickering out), light afterimages, a flash where it left and where it landed,
  sparks (Kenney's flare and arc, tinted). For the game: the effect's sheet laid in the world at the dash's start, and its data - the body's frame
  and x for each effect frame, the frame it strikes. `--preview` darkens the scene while the bolt is out (on a bright meadow it was lost).
- **No Mixamo in the README** *(the user: "take out the Mixamo descriptions")*: the moves are the 86 free ones that come with the skill; "Rain
  Girl's combo as a preset", which needed two downloaded Mixamo moves, is gone from it. A clip of your own (FBX, GLB, BVH) still carries the same way.
- **The level-up GIF on the free moves** *(the user: "the knight and the grander knight's attacks - change them to the current attacks")*: Rain
  Girl's three looks drawn again on Quaternius's sword attack and combo, each returning to the ready stance, the frames played as picked for
  the fight GIF (the combo's last two, its return, left out) - with lightning *(the user: "the water is a pity in this move - lightning?")*.
- **A lightning trail**: `"trail": {"style": "lightning"}` - a jagged bolt drawn by `cut` in the game's px along the blade tip's last frames
  (two strands, branches, a glow round a white core, thin at its tail) and electric sparks from the blade. A bolt picture laid along the 3D
  band, as the slash's is, was squeezed into a golden smear at sprite size. On ONE circle fitted to the tip's points (a swing turns round the shoulder;
  a curve through a few frames' points went zigzag - the user: "rounder?"); a flash at the tip as it cuts fastest, the bolt flickering out *(the user)*.
- **Rounder sword trails** *(the user: "the sword's trail - smoother, rounder?")*: every band trail's path is smoothed along its length before
  it is laid (`"smooth"`, 0.05; 0 none) - the carried wrist's wobble and a combo's sharp folds gone, the sweep as long as it was (smoothed over
  time instead, a fast cut's few samples were pulled in). The fight GIF is drawn again with it.
- Fixed: a trail's style or picture changed in `effects/` did not render again (the renders were kept while the spec was unchanged) - the
  renders now follow the effects too.

## 0.35.0 — 2026-12-01 — moves without a download: free libraries, joined, set right

*(the user: "Mixamo moves can still be fetched, but most things now take the skill alone - the work goes faster")*
- **`addclip.py` reads moves from elsewhere**, their bone names as Mixamo's: Quaternius's Universal Animation Library 1 and 2 (CC0, Unreal's
  names - pelvis, upperarm_l ...), three.js's RobotExpressive (CC0, Blender's ".L"/".R"), and SOMA BVH (BONES-SEED, Kimodo; three's
  BVHLoader added to vendor/).
- **Free moves bundled** *(the user: "put the originals in, and credit them in the README")*: `skills/spritecast/motions/` - Quaternius's
  Universal Animation Library 1 and 2 (Standard; in place and with root motion, 31 MB) and RobotExpressive, all CC0, their licences beside them,
  every clip listed in its README; a shoutout to Quaternius under the README's GIF and in the License. `motions/greet-thumbsup.json`: the
  README's greeting as a plan.
- **`compose.py`: a new move made of others**, baked onto the set's mannequin as one clip - clips one after another, blended, the body carried
  by each clip's own root motion, turned as asked (a walk that turns toward us as it stops), another clip on the arms alone, kept on the ground;
  the actions are cut from it by "t0"/"t1". A preview video of the mannequin.
- **Fixes as a move is carried** (an action's keys): `"upright"` (the spine and the head straighter - Quaternius's rig stoops: the walk's lean
  8.7° -> 4.6°), `"ground"` (kept on the ground, smoothed - a planted foot rose 2-5 % through each step; pinned every frame, she stamped),
  `"stance"` (the feet brought in - one move's own, not for every move). A changed fix carries the move again.
- Fixed in `addclip.py`, for a GLB's or a BVH's clip (a Mixamo FBX comes out as before - checked, to the last number): the body's up taken as
  the world's, not hips-to-head of the first frame (the walk leaned 10° back: the knees came up as on a hill); the hips' height counted from
  the other rig's rest, not its first frame (a roll that starts crouched rolled up in the air); the head turned from the nearest carried bone
  (SOMA's second neck bone: its turn was laid on twice); a clip baked on the same rig copied as it is (carried twice, the thumbs-up's hand
  changed). The note "keep it out of a public repository" only for a Mixamo FBX.
- **A pistol of its own** *(the user: "make the pistol with Tripo and keep it as an asset")*: `props/pistol.glb` (Tripo from words, a generic
  handgun) held by an action's `"hold": {"kind": "pistol", "model": "pistol.glb"}` - the renderer holds a 3D model now (scaled to its real length,
  turned into the hand, its grip found); its muzzle in `props/pistol.json`, set by hand in `propedit.py` (also the Prop points button in
  bodyedit.py). The mannequin route holds it too (only a sword before), with words for the drawing; `"hold_words"` adds an action's own.
- **Both hands on it**: `"support": "left"` (addclip.py `--support`) bends the other arm by two-bone IK to the holding hand.
- **Effects for drawn sprites** *(the user: "pixel effects there are, smooth ones not")*: `"trail": "muzzle"` (a flash at the muzzle along the
  barrel, a glint, smoke and sparks, "at" the seconds it fires) and `"trail": "slash"` (a picture laid along the blade's path, tinted); pictures
  in `effects/smooth/` from Kenney's Particle Pack (CC0; white on black made into opacity) and slash bands made here. A flash shows on the frame
  nearest its moment; effects are blended normally on their layer; the slash band keeps the whole recent arc (`"one_stroke": false`).
- **The muzzle on the drawn frames** *(the user: "the drawn gun is not where the 3D one is - let me mark it on the generated pictures")*:
  bodyedit.py's Muzzle mode - the 3D muzzle shown on each drawn frame, clicked where the drawn one is, the effect moved there in the game's strip
  (`out/fx-points.json`; a new cut lays it on again).
- **A fight that joins** *(the user: "back to a ready pose between the cuts")*: `motions/sword-fight.json` - a ready stance, the slash and the
  combo baked as one by `compose.py`, each attack drawn with its return to the stance.
- Fixed in `compose.py`: a combo's cuts blended 0.25 s (half of a 0.43 s cut) came out with crossed, twisted arms - `"blend"` now (0.05 for
  cuts that start where the one before ends), each bone blended by hand from the last pose (three's crossFadeTo let the rest pose in); a
  step's `"ground": false` for a leap. Fixed in `addclip.py`: a GLB clip's turns counted from its rig's rest, not its first frame (cuts that start
  turned came out turned); every carried clip ended on its first pose (sampled on repeat, its last sample wrapped round) - played once now.
- `bodyedit.py` opens a set with no walk (only its attacks drawn).
- `bodyedit.py` plays the moves in the spec's `"sequence"` order - moves drawn apart, not one from another.
- README: the anime woman's GIF drawn on these CC0 moves - walk, a turn toward us as she stops, a thumbs-up (4 frames each, $0.12) - over the
  meadow with the trees white (white left in her hair does not show).

## 0.34.8 — 2026-11-30 — the body as drawn

- `cut` no longer lengthens a still-legged move joint to joint to the move before it (shoulders to waist, waist to ground) *(the user, after
  the anime woman cut four ways - all the fixes, all but this one, none, set by hand: "this never worked well - take it out of the skill")*.
  The rest of `"body_fix"` stays the default: the heads evened and sized to the move next to them, the height kept, a standing move's feet
  kept in their place. A length that is off is set by hand in `bodyedit.py`.

## 0.34.7 — 2026-11-30 — the long play keeps going

- Fixed in `bodyedit.py` *(the user: "I took a stop frame out and the walk below stopped playing")*: taking a frame out made the long play
  shorter while it stood past its new end, and it stopped for good; it now starts again from the beginning.

## 0.34.6 — 2026-11-30 — the editor in the README

- README: the anime woman's GIF made again over the sunny meadow, with the wave in the frames and order picked in `bodyedit.py`; under it, a few
  lines on the editor *(the user: "an image model can give a frame that is off - take frames out and add them, and watch; most of the time
  nothing is wrong, but you check the quality by eye and save money")* and a screenshot of it on the walk (docs/bodyedit.png), in all six languages.
- `bodyedit.py`: its title in the six languages too.

## 0.34.5 — 2026-11-30 — a plain eraser, zoom, and the play order

- **`bodyedit.py`: a plain eraser** *(the user: "an eraser too, in sizes")* - round, 1-40 px, dragged over what to take out, its circle shown
  under the pointer; beside the magic click and the polygon. Erasing, every way, works on the frame shown only *(the user: "each frame on
  its own")* - white left over sits in a different place in each.
- Fixed: saved erasing stopped the page loading (and a new `cut` laying the changes on again) - reading the saved changes took every one to
  have rows of a box; each kind is now moved by its own points when the room over the head changes.
- **Zoom** 1-8x *(the user: "so I can erase precisely")* - the frame drawn bigger in a scrolling view, its pixels sharp from 4x, kept centred
  when the zoom changes.
- **The play order** *(the user: "the wave is a little awkward - can I pick the frames?", then "change the order too, and copy frames")* - a row
  of the frames played, each with ◀ ▶ to move it, ⧉ to copy it (right after) and ✕ to take it out; "+ N" under a frame adds it at the end.
  The long play and the close-up loop follow it at once; on Save it goes to `out/plays.json` and `creature.py`'s export lays the game's
  strips in that order, repeats and all. Nothing is redrawn or thrown away; "All in order" brings back the frames as drawn.
- Fixed *(the user: "frame 8 of the wave has its hand cut off")*: a person's move was cut just as wide as its widest frame (2 px over),
  so a lean or a widening in `bodyedit.py` pushed a reaching hand off the cell. The cut now leaves room at both sides as it does over the head
  (4% of the figure's height, `side` in out/creature.json); changes saved before are moved across by it, so they land where they were.
- Fixed: a new `cut` laid the changes made by hand on every move but the walk - its erasing was lost until the next save in `bodyedit.py`.
- Saving in `bodyedit.py` now makes the export (`character.json` and the strips) again at once, instead of waiting for the next `cut`.

## 0.34.4 — 2026-11-30 — a backdrop to see white by

- **`bodyedit.py`: the backdrop behind the pictures** *(the user: "so the white shows")* - checker, dark, pink, green, blue, black or any colour,
  behind the frame, its thumbnails, the close-up loop and the long play; white left over stands out on pink or green. Kept for next time.

## 0.34.3 — 2026-11-30 — white left over erased in bodyedit, the editors in six languages

- **Erasing in `bodyedit.py`** *(feedback)* *(the user: "let me take the white out in the same app")*: apart from changing the shape, white left
  over on a mannequin character's frames - paper between the legs, a speck - taken out by a magic click (the patch of colours like it that
  touches the click, within a likeness set by a slider, or every such pixel of the frame, its light rim with it) or by a polygon; one frame or
  all; kept with the other changes and laid on every new `cut`. (A character over its own 3D model has `touchup.py` for this; pixel art,
  `pixeledit.py`'s magic erase.)
- **Every editor's page in six languages** *(the user)*: `bodyedit.py`, `pixeledit.py`, `touchup.py` and `lightedit.py` - English, Korean,
  Japanese, Spanish, Portuguese and Chinese, the browser's or the one picked on the page (kept for next time). bodyedit was in Korean only,
  the others in English. Messages the scripts send back stay in English.

## 0.34.2 — 2026-11-30 — any number of frames everywhere

- **16 frames a step from above and in pixel art too** *(the user: "the same everywhere")*: `"frames"` takes 4 to 32 seen from above and as
  pixel art, as from the side - the frames dealt round the sheets, the later ones drawn with the first as image 3. A pixel-art action takes
  3 to 32. A pixel-art walk laid out before keeps its sheets as they were (one run of frames after another).

## 0.34.1 — 2026-11-30 — four to a sheet from above too

- **`"per_sheet": 4` from above** *(feedback)* *(the user: "fewer frames to a picture would be steadier there too")*: a facing's walk drawn on two
  sheets of four, the second with the first as image 3. The guard walking south-east, drawn both ways: at 8 to a sheet his lower row came out
  more side-on than his upper one (he turns about as he walks); at 4 all eight frames face the same way. Overlap with the mannequin the same
  (0.58-0.70 / 0.59-0.69).
- **8 to a sheet stays the default** *(the user: "easier on other people's wallets")*, from the side and from above; **4 is recommended for
  steadier moves** - a main character with many moves, above all turns and the joins between moves (the README's anime woman is drawn at 4),
  or a facing from above whose frames turn about. A set laid out before keeps what it was laid out with.
- Fixed in the docs: pixel art was said to draw 8 to a sheet - it lays out its own sheets, as many frames as fit, 4 if they can, as before.

## 0.34.0 — 2026-11-30 — moves that join, and proportions set by hand

- **Any number of frames** *(feedback)* *(a Reddit comment: "a lot of the animations seem botched"; the user: "as animation does")*: a painted
  walk or action takes 3-32 frames, dealt round its sheets, the later sheets drawn with the first as image 3; **`"per_sheet": 4`** - four to a
  sheet, each figure twice as tall, closer to the mannequin, the joins between moves truer (0.34.1: 8 stays the default, 4 recommended for
  steadier moves). **`"take"`** keeps only some drawn frames.
- **The poses between two moves, part by part** *(the user: "the in-between takes each part's own vector")*: each bone turns its own way, the
  foot standing in both stays put, the other steps, the head leads (the whole-body blend kept for a held thing). An end may be a time of a
  clip: `"turn@0"`.
- **`"calm"`** - every part but those named moves a quarter of its way (a wave: the arm waves, the rest nearly still); **`"still"`** - parts held
  in another move's pose (the feet and the left arm as the turn left them); **`"feet_out"`** - standing, the toes no more than so far out, the
  knees over them, the soles flat (Mixamo's turn ends in a duck's stance).
- **What the prompt says comes from the 3D** *(feedback)*: which way the mannequin faces, sheet by sheet (every move was said to face right: a
  wave rendered at the viewer came back turned away); a move whose legs stand still keeps its clothes and hair the same in every frame and on
  every sheet (the skirt had swung 25 % wider and back as she waved); the move before it, as drawn, goes with every sheet (~$0.02 more), the
  face carried on (a hello had turned its head from the turn before it). The cost asked now counts the pictures sent.
- **`cut` sets the joins right** (`"body_fix"`): each frame's feet on the mannequin's, a still-legged move's feet kept in place, heads sized to
  the move next to them (the arms left out), the height kept, a still-legged move stretched joint to joint to the move before it; `"feet"` only
  the feet, `false` none. A person's frames keep 8 % of room over the head.
- **`bodyedit.py`** *(feedback)* *(the user: "make me a tool to set the proportions")*: a local page to set a drawn character's proportions by
  eye - a box made shorter, taller, narrower, wider or leaned, a polygon made smaller or bigger, red boxes protecting what must stay; any move's
  frame beside it on the same ground, the two moves looped close up, every move as they join; how far each move carries the character
  (`"move"` in `character.json`). The changes are kept as a list and laid on every new `cut`.
- **`walk` and `action` write the export too**: `character.json` and the strips `export.py` packs were written only by `cut`.
- Learned on the anime woman (walk → stop → turn → hello → wave, drawn both ways): fewer frames for a quick move (a turn in 3 reads better than
  in 12), fewer joins, 4 to a sheet over 8. Her own Tripo model held the face through the turn, but the mannequin's drawing looked better:
  painted characters stay on the mannequin.

## 0.33.2 — 2026-11-29 — a review of 0.33's mannequin code

A review of the mannequin code 0.33 added *(the user: "are there other problems in the skill?")*, each finding checked before it was fixed:
- **A fitted lizard stands on its feet.** Its body is deepened about its OWN middle line, slice by slice, so its head and tail stay where they are
  carried, and `legs` is the belly's height off the ground - each leg made as long as puts its foot on one ground under it, no part of the body
  under the ground. Asked 0.5 / 1.2 / 2 it came out 0.53 / 1.20 / 1.93; before, a stockier lizard lay on its belly with its feet in the air
  and legs asked 2x came out 3.3x. Its eyes keep the plain lizard's size however deep the body is made.
- **A lizard seen from above** is measured against the plain lizard seen from the SIDE, as its design is drawn - measured from 30 degrees up it
  came out on stubs; its pixel art's length is read off its side too.
- **The mannequin chosen from the words:** "a four-legged beast ... her cubs" stands on the dog again, not on the woman a "her" names - a word for
  any four-legged animal gives way only to an animal named (0.33 let it give way to any word).
- **`"sun_disc"` is the sun's RADIUS** in degrees - the docs said its width: 4.5 is a sun 9 degrees across, 0.27 the real sun's radius. The
  shadows are as before; the words are right now.
- **From above:** the light read off the 3D shadow (`shadow-fit.json`) is read again when the mannequin is rendered anew (another pitch kept
  the old light); a facing flipped from its pair (`"mirror"`) gets its own facing's 3D shadow, the same kind as its pair's; each row of a sheet
  is brought to the facing's size by one measure (with one row of four it could rescale a whole facing for nothing), and the first frame is
  `"height"` tall with its row's size in.
- **Pixel art on the mannequin:** the pixel design is used only while it is the current one (not after `design --again` or another `"pixel"`),
  and given to a sheet of other squares redrawn on them; seen from above its prompt says the view as it is; an action's pixel guides are
  checked against the spec. `sit` renders under the spec's `"sun_disc"` too.
- README: the anime woman's wave now begins with the poses between her walk and the wave (`"between"`, one sheet, $0.06) and ends with them
  backwards *(the user: "can it get an in-between into the wave? it switches too suddenly")*.

## 0.33.1 — 2026-11-29 — eyes on every mannequin, again

- **A mannequin rendered anew when SpriteCast's renderer changes** *(feedback)* *(the user: "the woman in the README has no eyes - the animals
  neither")*: `creature.py mannequin` kept its renders while the spec was the same, so an update to how a mannequin is rendered - the eyes in
  0.32, the shadow's sun in 0.33 - never reached a character made before it; the README's stag, wolf and herbalist walked on eyeless renders.
  Renders older than `render_char.html` or `charpipe.py` are now made again (free, a few minutes).
- **An animal's eyes small and round** *(feedback)* *(the user: the wolf's eye "looks wrong")*: sized by the head's LENGTH, which a fit does not
  stretch - by its height the stag's head, stretched up with its neck, got an eye twice as big - and facing straight out to the side, so seen
  from the side it is a dot, not a disc tipped up into a black streak.
- `cut` prints the heads' factors as plain numbers (`1.01`, not `np.float64(1.01)`).
- README: the first picture's side-scroller row and the man and woman mannequins drawn again, every mannequin with its eyes.

## 0.33.0 — 2026-11-29 — a lizard mannequin

- **A lizard** (`"mannequin": "lizard"`) for what stands with its legs out to the sides - a lizard, a newt, a crocodile *(the user: "more
  mannequins, one kind at a time")*. A plain grey lizard made with Tripo (a multiview model and its quadruped rig), coloured as the dog -
  the near legs red and yellow, the far ones blue and green - with a flat eye on each side of its egg of a head. Its walk is made on its own
  bones: a trot with the body bending in an S, the shoulders one way and the hips the other - Tripo's own walk folded its hind half. Two stubs
  under its belly that read as a second hind leg were pressed into the body *(the user: "the lizard has two right hind legs")*.
- **Fitted to the design**: `mannequin` measures the design and the plain lizard the same way and gives the lizard the design's leg length and
  body depth (a monitor lizard: legs x1.2, body x1.16), moving its mesh and bones and binding them again - the image model draws the
  mannequin's build *(the user: "I want to know how far our code goes")*.
- **The step on its feet**: each leg swung by the angle that gives every foot one stride, the parent's turn taken off, and the step measured
  on the near feet in the frames they are down in - the first lizard's hind paw went a third of its fore paw's.
- **As pixel art** (`"pixel"`): a lizard's is its LENGTH in sprite pixels, not its height - long and low, 64 px tall it came out about 200 long,
  one frame a sheet, eight pictures for a walk; 64 long is three.
- **The pixel design first** (`creature.py pixeldesign`, ~$0.07) *(the user: "make the pixel art with GPT first and have it draw in that
  style")*: the character drawn once as pixel art, standing as the mannequin stands, on the walk's grid; then every sheet of the walk is drawn
  as it, not from the illustration again - the rain girl's face the same in all eight frames, no leg bent the wrong way.
- **A painted walk seen from above: each row of the sheet brought to one size** *(the user: "the legs go lower and higher")*: the image model drew
  the guard's second row 7 % larger than his first - his head jumped 10 px up mid-walk while his feet kept to the mannequin's. Each row's
  figures are now measured against the mannequin's and brought to the facing's size; his head within 4 px over the eight frames, as the 3D's.
- **A person's heads evened over a painted walk drawn on the mannequin** *(the user: "the head changes size too - isn't it in our skill?")*: it was
  in `charpipe.py`'s finish for a character with its own 3D model, never in `creature.py`. The same evening (CL.steady: each head measured
  against the others and scaled about the neck) now runs on the mannequin's walks, side view and from above - measured as each row will be
  sized. The guard's head: 32-33 px tall in all eight frames.
- **What the 3D route's `finish` does, done for the mannequin** *(the user: "what else does the 3D get that the mannequin does not?")*:
  `creature.py cut` now writes `character.json` for every set - side or from above, painted or pixel, people and creatures - so `export.py`
  packs them all for the engines (it was a side-view painted person's only); from above each frame gets a **shadow**: the mannequin's own 3D
  shadow rendered from a bigger sun (`"sun_disc"`, 4.5 degrees - sharp at the feet, spreading soft further out, a cloak or hair inside its
  softness) laid under the drawing *(the user: "render the mannequin's shadow with a bigger light and use that")*; none in a side view, as the 3D route casts none; the **held
  thing** is checked against the 3D frame by frame (it names the iso pixel umbrella's three wrong frames and none of the castle game's
  cuts - a sword drawn longer than the stick, or a few px aside, still counts); a person's heads are evened over
  the facings too. The README's characters and the castle game's heroine and townspeople cut again with all of it.
- **Pixel art: the character's own 3D model, from the side or from above** *(the user: "pixel style, all of it, with Tripo for now")*: the
  mannequin is for painted sprites; pixel art is made with `charpipe.py` + `pixelart.py`, as the Rain Girl game was made. Shrunk to sprite
  pixels the mannequin leaves the image model too little to follow - from above a held umbrella hung down in three frames of eight, from the
  side a walk's legs came out wrong. `mannequin` says so for any `"pixel"` spec (`"pixel_ok": true` to go on quietly); the pixel art below
  still runs on the mannequin when asked for. The README's pixel example is now Rain Girl from the game, drawn over her Tripo model, with her
  3D shadows (docs/pixel-iso-tripo.gif), not the guard on the mannequin; docs/mannequin-pixel.gif is gone, and the side-scroller section no
  longer says a lizard has no mannequin.
- **Actions as pixel art** *(the user: "why was it blocked? let it draw them")*: an action (a Mixamo move on the mannequin) laid out in sprite
  pixels as the walk is, drawn sheet by sheet as the pixel design, read back at the WALK's size and in the walk's palette - the rain girl's
  downward cut, 8 frames in 3 sheets, the same girl and colours as her walk, her feet within 3 px of the ground in all eight. An action rendered
  on a bigger canvas (room for a raised umbrella or a trail) has its ground found from the canvas's middle - from its own height it came out
  256 sprite px tall. A move too tall for squares of 6 px gets squares of 5. (The swing's trail is not drawn in pixel art yet.)
- **Pixel art's frames steady**: each sprite laid on its guide made the size it was drawn at (a sprite drawn 1.24x could sit anywhere in the
  24 %: the rain girl's feet came out 5-7 sprite px under the others' in three frames of eight); a person's laid by the head and the ground,
  not the whole shape (an umbrella held out ahead pulled three frames forward and one off the ground - the walk lurched); the size the sheets
  are brought to taken anew when the first sheet is drawn anew.
- `"what"` naming a lizard, a gecko, a newt, a salamander or a crocodile chooses it; a named animal wins over "four-legged" or "paws".
- **Tried and left out: a spider.** Fitted the same way, and walked in a wave so six feet were always down, the image model still drew feet
  that came and went from frame to frame - it keeps no count of eight legs *(the user: "too many legs to generalize - just the lizard")*.
- Docs: the banner and the hero GIFs redrawn on the mannequin over a sunny meadow, the lizard at the end of the hero's side-scroller row; the
  castle-wall clip of Rain Girl levelling up.

## 0.32.0 — 2026-11-28 — drawn on a mannequin

The big one: every move drawn over SpriteCast's own posed 3D mannequin, with no Tripo and no 3D model of the character. The image model follows
the mannequin's pose and its proportions - height, limb length, build - so the mannequin decides the character's shape and its motion.

- **One set of guides, any number of looks** *(the user: "an RPG changes equipment all the time - show how easily a look changes and stays the
  same")*: a second spec with the same mannequin, sword and actions lays out the same guides; only `"what"` and the design change (`"style"`: the
  first look's design). Rain Girl's three looks - a raincoat and umbrella, a knight, a grander knight with a sword a third longer - put on at
  levels 5 and 10 in the example game, every move the same (docs/levelup.gif).
- **Eyes on every mannequin** *(the user: "the mannequin has no front and back - would a dot on it tell?")*: two black dots on a person's face,
  one on each side of an animal's head, carried with the head; FLAT discs lying on the skin *(the user: "too round - seen from the side, an eye
  standing out could be misread")*, at eye level (0.42 of the head up from the chin) *(the user: "marked a little high")*. And the prompt says
  frame by frame, from the 3D, where the figure turns its back or bows its head: on a bald round head the image model could not tell its back
  from its face - the rain girl's recovery from a spinning cut, her back to the viewer, came back drawn face up. With both, a backhand OpenAI's
  safety check had turned down six times passed.
- **A move made elsewhere** (`"glb": "other-rig.glb#clip"`): another rig's clip (its bones named as Mixamo's - a Tripo rig) carried by direction
  as an FBX is: a cut joined to the next, a cut made in the air.
- **The poses between two moves** (`"between": [from, to]`, 3 frames): the wind-up, the way back up, the grab between a jump and a ladder - the
  held thing kept out of the body and measured there too, and said frame by frame *(the user: "it is stabbing her back")*.
- **More for an action**: `"air"` (off the ground), `"in_place"` (a climb not carried up), `"face"` - `"away"` (a ladder), `"viewer"` or degrees,
  the prompt saying a three-quarter or a front view (a wave turned to the viewer), `"hold": "back"` (slung across the back) or `false`, `"loop"`,
  `"frame_words"`; 3 frames.
- **A swing's trail** (`"trail": "water"`): rendered alone from the stick's path, cut with the action and laid over the body at its offset.
- **Into the engines**: `cut` writes `out/character.json` for a person in the side view - walk, standing, each action, east as drawn and west
  its mirror - so `export.py <name>/out` packs it for Godot, Phaser, Unity and Aseprite as it packs a character made over a 3D model.
- **A long sword** *(the user: "long, but not over to the left, not between the legs, not through the body")*: `"grip"` for the walk and
  `"stand_grip"` for the standing picture (the arm swings in one, hangs in the other), `"clear": false`; the standing picture's distance from the
  body printed; in an action, a frame the clip swings the stick into the body is turned about the fist out of it (the backhand's fourth, 6°).
- **A sheet's figures cut by their own outline** where their columns overlap but they do not touch *(the user, of the grand knight's long sword
  reaching over the next figure: "it can't be cut with rectangles")*.
- **A person's look in words** (`"style"`: words instead of a picture) *(the user: "more anime" - "the style prompting has to be different")*: a
  picture sets the line, the shading and how real it is, and words asking for another look lose to it (docs/anime-wave.gif: a woman in a summer
  dress, a modern anime look, walking and waving).
- The walk read off the distance walked in the example game (8 frames a step of 68-70 px): ~27 frames a second at her speed, the feet still
  *(the user chose it over 8 and 12, where they slid)*.

- **A sword in the mannequin's hand** (`creature.py`, `"sword": "small" | "medium" | "large"` - 0.55, 0.9, 1.3 m - or a length of its own) *(the
  user: "a stick, like the mannequin")*: a plain magenta stick in the fist says where; the walk is drawn with the weapon of the DESIGN along it (a
  guard's curved sabre with its brass guard and red tassel, in every frame). Carried point forward and down, and never through the body *(the user)*:
  measured over the walk against the body, turned out of a leg it went into (the medium 5°, the large 10°). Only the holding hand holds it.
- **Actions on the mannequin** (`"actions"`: a Mixamo FBX each; `action SPEC NAME`, ~$0.06) *(the user: "put it in")*: the move carried onto the
  mannequin's rig and rendered with the stick, drawn as the character with its own weapon. Frame by frame the prompt says what a flat guide cannot -
  which way the weapon points, how much of it the body hides, that the other hand holds nothing - and the render turns the stick over the other hand
  where the two meet on the screen *(the user: "draw the sword a little above the hand, when rendering")*: the rain girl's left hand, drawn taking
  the umbrella's grip and then its tip, came out empty. charpipe.py prints a held sword's or umbrella's distance from the body in every frame of an
  action. Side view for now.
- **A boy and a girl mannequin** *(the user: "between the child and the adults - at that age the two shapes differ")*: `boy.glb` (about twelve,
  1.55 m, Tripo); the girl is it with the shoulders narrower and the hips a little wider (`hip_wide`, new, for any character) - her own turnaround
  OpenAI's safety check turned down. Chosen from the words: a boy or a girl, or an age of 10 to 16; a child under 10. The rain girl ("a girl of about
  ten") is drawn on the girl now - nearer her design than on the child's big head. `isoprop.py`'s standing people too.
- Fixed: what charpipe.py measured between a held thing and the camera after the hand's close-ups used the close-ups' camera (no render had brought
  it up to date) - the depth and the direction came out wrong.

## 0.30.2 — 2026-11-28

- **The cut-out: no paper left at a gap's edge** *(the user: "white pixels left on the new guard and the woman")*: a speck under 12 px, or
  the rim the AI cut-out's 3 px of grace kept between legs and by an arm, is peeled off when the AI sees no figure in it - the guard 14 →
  0 near-white pixels, the herbalist 37 → 1 (the white of an eye stays, and white clothes: they are inside the AI's figure).
- **The rest of the example game's walkers drawn again on the four colours** ($0.12: the boy and the boar), every walk cut again with the
  new cut-out; the game's play recording filmed again for both READMEs (docs/castle-wall-play.gif, the game's play.gif) and its first
  scene for docs/side-game.png.

## 0.30.1 — 2026-11-28

- **Every limb of a mannequin its own colour** *(the user: "arm and leg overlap blue on blue - why one colour?")*: a person's right arm red
  and leg yellow, the left arm blue and leg green (warm the near side, cool the far, as before); an animal's fore legs red
  and blue and hind legs yellow and green *(the user: "from the front two overlap - make them all different")*, its near legs told apart
  by colour when its step is measured. A guide of the old colours stops `walk` (`mannequin` again, free); the step is measured on the new ones as on the old (the guard
  from above: 618 px both). The guard drawn again in eight facings on it ($0.48): overlap 0.55-0.83 (two colours: 0.54-0.78), none of
  the colours left in the drawing; docs/mannequin-walk.gif shows it.
- **Fixed: an animal's side-view mannequin was turned 45° toward the viewer** (since 0.29.0 made 45° the side view's default - creature.py
  passed a person's `turn` but none for an animal): it is rendered straight from the side again, as its design is drawn. The stag's step
  came out 203 px of the render turned, 251 straight - as before 0.29.0.
- **The README's people on a mannequin drawn again on the four colours** *(the user: redraw what needs it)*: the guard and the herbalist from
  the side ($0.12: the first picture's side row in six languages, docs/people-mannequin.png), the pixel-art guard ($0.14,
  docs/mannequin-pixel.gif), and the stone wolf and the stag ($0.12: the first picture's side row, docs/creature-walk.gif). The example game
  walks on them too (its wolf, stag, guard and herbalist).
- **Pixel art: each sheet sized against the guide by height** - two sheets whose figures were drawn the same height read squares of 8.09
  and 8.59 px, and sized by how the shape fits the second came out 10 % small (84 px beside 90-94); by height all eight are 89-94.
- **README: "No Tripo", not "No 3D model"** *(the user: it is a 3D mannequin - that misleads)*: the walk is drawn over SpriteCast's own 3D
  mannequin, and no 3D model is made of the character; the section is "No Tripo: a walk on SpriteCast's 3D mannequin", in six languages.
- The two games' leaderboards are out of the README *(the user: they blur the point)* - the games keep theirs.

## 0.30.0 — 2026-11-28

- **A mannequin's walk seen from above** (`creature.py`, `"view": "above"`) *(the user: "you did it in the iso view earlier" - the
  experiment, now a step)*: the man's, woman's, child's or dog's walk rendered by a game camera 30° above in all eight facings (free)
  and each facing drawn on its own guide, one picture a facing (`walk --only <facing>`); `"facings"` 4 or `"cardinal"`, `"mirror": true`.
  Every facing on one cell size with an `anchor` (the ground under the figure), a `[across, down]` step, and a standing frame. A guard
  drawn in eight facings ($0.48): the same man in all of them, the north ones from behind; his step against his height as the side
  view's.
- **As pixel art** (`"pixel": 96`, either view) *(the user)*: the mannequin reduced to sprite pixels, drawn over as pixel art on its grid
  and read back as `pixelart.py` reads a character - four frames a sheet where they fit (squares down to 6 px for that), every sheet at
  the first one's size, the heads with a palette of their own (with one for everything the guard's eyes and brows went).
- **The mannequin is chosen from the words** *(the user: a man on the man, a woman on the woman, a child, a boy or a girl on the child, a
  four-legged animal on the dog)*: `creature.py`'s `"mannequin"` and `isoprop.py`'s `"body"`, when left out, from the first word of
  `"what"` / `"description"` that says which (and an age under 13 makes a child); words that name none stop `creature.py` with a question.
  It was the dog whatever the words said (`isoprop.py`: the man).
- **A person's walk drawn on a mannequin is held to 0.5 overlap** *(the user's figure)*: `cut` measures each frame's outline against
  the mannequin's and names those under `"redo_below"` (0.5), kept in `creature.json`; an animal's is printed with no threshold - look
  at it *(the user)*: antlers, a mane or a tail are not on the plain dog. A character's own render asks 0.75, but clothes, hair
  and a cloak are not on the bare mannequin: drawings in the pose came to 0.54-0.86 (0.6 named five frames of a flared cloak), a walk
  drawn on a stale guide 0.33.
- `creature.py mannequin` does not render again (~5 minutes from above) while the mannequin and its rig are the same.
- **README** *(the user: "people will find this the most interesting - our mannequin, no Tripo charge")*: the guard's 8-facing walk on the
  mannequin heads "What you can make" (docs/mannequin-walk.gif, docs/mannequin-pixel.gif), a section "No 3D model: a walk on a mannequin"
  (about $0.55 for 8 facings) with when to make its own 3D model instead - recommended from the start for a character that will hold a
  weapon and attack, as Rain Girl does; the cost table and the nav have it, in all six languages and docs/guide/characters.md.

## 0.29.0 — 2026-11-26

- **SKILL.md reorganised** *(feedback: "the skill is too long; costs differ from doc to doc; some flows stop")*: the money rule and
  one table of what each paid step costs (the figures the scripts' own gates print) at the top, a table from the user's ask to the
  script, its reference file, the keys and the paid steps; each flow's steps in order. 40 KB → 25 KB; the long passages moved to
  the reference files (drawing again after `draw`, an action's head, `redraw` and prompt → reference/character.md; drawing by hand →
  the new reference/manual.md). The description is back under the 1024-character limit (953).
- **A side view turns the body 45° toward the viewer by default** *(the user's choice)*, as `creature.py`'s people already did - both eyes
  show, and a swing across the body is not hidden behind it. `"turn": 0` for a strict profile.
- **Scenery for a side-scrolling game** (reference/tips.md, a row in SKILL.md's table) *(the user, on the example game's castle wall: "almost
  Picasso"; "not three-dimensional"; "just make it from a prompt")*: seen as the characters are (`"camera": {"pitch": 6, "yaw": 90}`), drawn
  over a lit Tripo model made from words - not over grey blocks (flat) nor from 12° above (wide floors beside side-view characters).
- **A review of the scripts, fixed** *(the user chose every item)*:
  - **A creature's walk `step` was 6-19 % off, so feet slid**: it is measured from the planted foot only now (an animal's paws in the
    frames they are down, fitted against the leg's phase; a person's heel while the sole is flat). Checked against 24-frame renders:
    within 1 %. guard 83.7 → 94.2 game px, herbalist 82.3 → 89.4, kid 44.2 → 47.4, stag 61.1 → 59.5; `cut` measures an old guide again.
  - **A side view's mirrored facing was half a cycle off its east one** (west climb started on east's frame 4: the hands swapped at
    grab → climb; a looped action's effect was off its body). West is now east's exact mirror, frame for frame, and is not rendered at
    all (a side-view action renders in about half the time).
  - **`creature.py` reused stale files before a paid drawing** (the man's rig kept after switching to "woman"; `walk` drawn on a guide
    fitted to the design before `design --again`): it copies again or refuses, before any cost is shown.
  - `creature.py`: stops when onnxruntime is missing instead of cutting by white alone; keeps a creature's loose pieces (drops, leaves);
    a sheet takes its own scale (one with no `height` was drawn 1.6-2× too big); a person's head is found under a hat or a spear's tip;
    an empty frame or a refused drawing gives a message, not a traceback.
  - An air action's water splashed on an invisible floor at her boots: it falls to the real ground now. The depth pass rendered on
    another canvas than `render` (a trail action's head mask 1.33× too big) and ignored `head_up`. Rendering "jump" deleted
    "jump-cut"'s trail renders. A frame touching the top edge wrapped round when lifted to the floor.
  - `export.py`: an effect sheet over 4096 px is split into sheets that fit (24 cells of a long water swing were one 4608×3912 sheet).
  - `isoprop.py`'s standing-person prompt said "arms hanging" and "its nose block" for every pose: it follows the pose and the body now.
  - Faster: the white key 19× (identical masks), the AI cut-out per cell only where paper is shut in, cached (`cut` 82-123 s → 35-79 s,
    a repeat 5-13 s), `flip_onto` 4×, a trail action's `finish` a quarter of the memory, a posed figure built once.
- **Fixed: `isoprop.py draw` ignored `SPRITECAST_DRAW=manual`** - it called the API directly (asking for a key) though the docs said
  every step could be drawn by hand. It now goes through the same hand-drawing page as the rest.
- **Fixed: `charpipe.py sit --draw` with `"facings": 4` or `"cardinal"`** always stopped asking for `render/sit-south.png`, and
  quoted two sheets where one is drawn. It checks the first facing's render and draws one sheet for four facings (~$0.11).
- **Costs agree everywhere** - the README, the guides and SKILL.md quote what each script's gate prints (a prop $0.08, a further facing
  $0.09; a walk's drawing ~$2.1; a side view's walk and standing ~$0.33); a side-scroller's monster ($0.18) and hero rows added.
- **README**: a second game made with it - *The Castle Wall*, a side-scroller made in about a day as an example of what you can build; the banner's second
  scene is that game (filmed from it, the title washed by its rain and wetted by her cut); the first picture gained a row of the
  side-scroller's creatures and people beside the mannequins they were drawn on; scenery seen from the side drawn over its own lit 3D
  model (drawn over grey blocks, the castle wall came out flat).

- **GPT Image 2.6 is the default** *(the user's decision: "switch everything to 2.6 - the earlier judgment that 2.5 was better
  looks like an error")*. `gpt-image-2.6-sunburst` draws everything (characters, props, pixel art);
  `SPRITECAST_MODEL=gpt-image-2.5-sunburst` is the one before. The same price per token, and the same cost a sheet where it was
  measured ($0.23 for three sheets, $0.36 for four, with either). On the rain girl in a side view it kept closer to the guide: a
  walk's overlap 0.94-0.96 against 0.90-0.94, a two-move umbrella combo 0.66-0.89 against 0.53-0.81, the held thing off its place
  in 1 frame against 5. One character, one run each; what 0.14.1 found against it (a walk's second sheet repeating the first
  half's arm) has not been drawn again ([reference/tips.md](skills/spritecast/reference/tips.md)).
- **A side view: `"view": "side"`** *(the user: "let's extend our way to 2D games")*. For a side-scrolling game: the camera level,
  straight from the side (`"pitch"` 0), the head level (`"head_up"` 0), ONE facing drawn - east, walking to the right - and west
  flipped from it, also with a thing in the hand (`"mirror": false` draws west too). A walk is 2 sheets and the standing view 1,
  where eight facings take 18. The feet of every frame come out on one line (1 px of 256 apart). No shadow: a level camera sees the
  ground edge-on. `"turn": 45` turns the body that many degrees toward the viewer while it walks sideways (0 a flat profile; at 30
  one eye shows, at 45 both, at 60 the stride closes up) - and a cut made across the body, hidden behind it in a flat profile,
  shows. Drawn for the rain girl at 0, 30 and 45: a walk's overlap 0.85-0.96. Not done yet: a jump cut into its rise and fall,
  the engines' files checked with it, sitting. `pixelart.py` draws east only in this view (it drew both facings: twice the cost for
  a facing the game flips); `charpipe.py sit --draw` stops with a message there instead of failing on a missing render.
- **A spin in a turned side view**: its frames with the back of the head in the render came back with a face. The prompt now
  says so; of four such frames 2.6 then drew two right, one half right. The guide is the cause that is left - a wide swing's
  figures are a quarter of their cell's height. `frame` draws one of them alone.
- **Fixed: a facing flipped from its pair (`"mirror"`) sat 60 px to the left of its render** since 0.9.0 - the reach of the search
  that lays it on its render had been written over the render itself, so every frame took the first shift tried. Overlap
  0.04-0.12 before, 0.78-0.90 after (a side view's west). `finish` again lays them right; nothing is drawn again.
- **Creatures for a side-scrolling game, drawn in 2D: `creature.py`** *(the user: "monsters straight in 2D"; then "could a plain
  mannequin - no fur, no detail, four legs - be baked for GPT to follow?"; then "the leg length changing is the biggest thing")*.
  One design in the look of a picture of the game; a four-legged creature's 8-frame walk drawn on the poses of a plain dog mannequin
  that comes with SpriteCast (`mannequins/dog.glb`: grey, near legs red, far legs blue, no tail), first stretched to the design's
  own leg length, body depth and neck (`mannequin`, free); any other animation as a sheet of four moments in words. ~$0.06 a
  picture, no 3D model per creature. A stone wolf's frames came out within 3 px of the mannequin's places. Drawn on the dog as it
  was, a boar and a stag both got a dog's legs; fitted (legs x0.44 and x2.32) each kept its build. A salamander did not work - what
  stands with its legs out to the sides needs its own mannequin and gait. In a character spec: `"mannequin": true`, `"fit"`
  ([reference/creature.md](skills/spritecast/reference/creature.md)).
- **People on mannequins too, and the block figure gone** *(the user: "man and woman mannequins too, bald, to see whether the motion is
  followed"; "put the mannequins in the skill and replace making a person from blocks"; "a child one too")*. Three bald, plain figures
  come with SpriteCast - `mannequins/man.glb`, `woman.glb`, `child.glb` (a GPT turnaround, Tripo's model and rig). `creature.py` draws
  a person's 8-frame walk on them (`"mannequin": "man"`...): a cloaked guard and a herbalist in a skirt followed every pose and kept
  their details; each frame is moved across so its head is over the mannequin's (the drawing sat 17-49 px off). And a standing person
  (`isoprop.py`, a `character` spec) is now one of these figures in the pose - `"body": "man" | "woman" | "child"` - where it was a
  figure of boxes and round limbs (`"body": "blocks"` keeps that). The poses are the same numbers, set on the rig's bones; a palm can be
  turned (`"palm"`; a wave's hand faces forward) and **an arm no longer passes through the body or the other arm**: what overlaps
  after the pose is set is pushed apart *(the user: "arms crossed, the hands go through each other - can that be stopped?")*. Drawn
  once this way: a waving boy on the child, front and back, finished with no warning. Tried
  once in an isometric view: the guard drawn on the man's walk seen from above came out in view and pose in three facings.
- `creature.py` cuts its figures out with the AI cut-out's help *(the user: "the white between her legs is still there - isn't the AI
  cut-out used here?")*: the paper shut in between limbs is told from white clothes by it, and loose pieces (drops, mist, leaves) are
  kept by the white key. A person also gets `out/stand.png`, and a sheet can be of a character (`"noun"`): the game's heroine struck,
  and worn out, were drawn from her standing picture.
- **A side view's actions**: an action's own `"fps"`, `"head_up"` and `"canvas"`; `"face": "away"` (a ladder climbed with the back to
  us); `"in_place"` (the hips' height pinned); `"air"` (a jump's frames, each on the ground line - the game moves her); a thing
  carried `"on": "back"`; `"floor"` (on in a side view: a pose whose feet the clip sinks under the ground is lifted onto it, in the
  render and again in `finish`); `motion.py layer` (one clip's upper body on another's legs). `render` warns when a figure or what
  it holds is cut by the picture's edge - a jump's raised umbrella was, and was drawn cut.
- **Fixed in a side view**: west is the exact mirror of east, frames and effect alike (laid onto its own render it jittered up to
  100 px a frame and left the water of a cut on the wrong side); an in-between action was packed as a loop (its mirrored frames in
  the wrong order); an effect's sheet came out one column and 15,000 px tall - `export.py` now lays it out near square.
- A side view's standing sheet says how many figures it has (one), and SpriteCast's idle clip is made once for each `"head_up"`
  (a spec whose `"head_up"` changed kept the clip made for the old one: the head bowed).

## 0.28.1 — 2026-11-26

- **Drawing by hand: the references first, then the guide** *(feedback: "give it one picture first, say we draw in that style, then
  the next")*. A sheet drawn in the ChatGPT app (`--manual`) is now two messages in one chat, both shown on the page with their own
  copy buttons: the reference pictures (the turnaround; for later sheets the first sheet too) with "do not draw yet, answer ready",
  then the guide alone with the prompt, which points back at "the picture in my EARLIER message". 0.28.0 sent the guide alone,
  because two pictures in one message were both put on the canvas - and the app then drew plainer than the API. Tried on Rain
  Girl's first walk sheet (the free plan): the three figures stayed where the guide has them, the turnaround did not come into the
  picture, and the coat got its buttons (about 47 tones against 41 with the guide alone, 50 through the API). The figures cover the
  guide a little less well (0.85, 0.84, 0.80 against 0.85, 0.87, 0.84) and the head turned a little more to the side. Not tried
  yet: a later sheet, whose first message carries two pictures. `SPRITECAST_MANUAL_GUIDE_ONLY=1` is 0.28.0's one message.

## 0.28.0 — 2026-11-26

- **No API key: draw in the ChatGPT app by hand** *(feedback: "people who subscribe to ChatGPT and want to save money")*.
  `pixelart.py CHAR.json --manual` (any other step: `SPRITECAST_DRAW=manual`) calls no API and spends nothing. Each sheet becomes a job
  on a local page (127.0.0.1:8790): the picture to attach and the prompt with a copy button. The user draws it in a new ChatGPT chat
  (the free plan works, within its limits) and saves the answer; it is taken from ~/Downloads by itself (or dropped on the page),
  fitted to the sheet's size, and the run goes on. Given two pictures the app put both on one canvas (the guide's figures shrunk to
  the left, the turnaround redrawn beside them), so a redraw on a guide goes with the guide alone, the sentences about the other
  pictures cut and the layout spelt out (`SPRITECAST_MANUAL_ALL_IMAGES=1` keeps them all). Tried on Rain Girl's walk (south-east,
  8 frames, three sheets, the free plan): the same character all through, read on the grid like the API's - but plainer (fewer
  shades, no buttons; the app draws coarser squares) and a frame came out a little small. `scripts/manualdraw.py`.

## 0.27.0 — 2026-11-23

- **Four facings, your four: `"facings": "cardinal"`** *(feedback: "some users will want only north, south, east and west")*. Beside
  `4` (the diagonals), a character can be drawn in south, east, north and west only - about half the drawing, like the diagonals. The
  exported character still takes all eight directions and shows the nearest drawn (south-east: south or east, the one shown last
  kept, so moving diagonally does not flicker). `touchup.py` now finds a four-facing set's standing views on their one sheet (it looked
  for them as if there were eight).

## 0.26.0 — 2026-11-21

- **Smooth versions of the new tools** *(feedback: "make smooth versions of everything")*, for a game drawn as illustration, not
  pixel art. `ground.py`: `"style": "smooth"` - the meadow rendered at 3x and averaged, light and greens continuous, the palette's
  colour without its steps, soft-edged front strips; terrain and puddles as gradients; grass2d unquantized. `translucent.py`:
  `--smooth` / `"style": "smooth"` - alpha from thickness without steps (a little blurred), the edge alpha a soft gradient.
  `propanim.py`: a smooth prop (finished with isoprop.py) or `--smooth` - the sheet is the poses' renders on magenta, the prop's own
  sprite the style to copy; each cell cut out softly, put back where its render was, each sheet's scale matched to its renders (a sheet drawn 5 % bigger made the loop pop).

## 0.25.0 — 2026-11-21

- **The ground: `ground.py meadow | terrain | puddles | grass2d`** *(feedback: "the grid should be iso and not show", "natural, like a
  meadow", "in the style of our trees")*. Free, nothing drawn by an image model. `meadow`: a meadow of 3D grass, ferns, wildflowers
  and clover - Tripo-made, coming with the skill in `ground/realistic` (MIT) - planted by a Gaussian density, a path of earth, wheel ruts
  and 3D gravel, lit by the props' sun with the plants' shadows, pixel art in the user's own palette; one picture of the whole map (no
  tile: no repeat, no grid). Its plants come cut into strips by their roots (`ground-front.*`), so the grass hides a character's feet
  and a tree's foot *(feedback)* - not a fire's or a ghost's. `terrain`: the ground's rise and fall from a 3D height map. `puddles`: a
  shallow hollow of water, five sizes of one shape. `grass2d`: one grass tile's tufts scattered the same way, no 3D. reference/ground.md.
- **See-through by 3D thickness: `"translucent": "fire" | "ghost" | "water"`** (`translucent.py`, presets/translucent.json) *(feedback:
  "fire could take an alpha", "lowest 0.05, highest 0.8")*: each pixel's alpha from its own 3D model's thickness, in fixed steps; a
  `"pulse"` lets the thin parts fade now and then; `--edge` for a drawing with no model (a flame, a fireball).
- **A creature that moves, from its own model: `proprig.py` + `propanim.py`** *(feedback: "a rig?", "side to side, a little, like a
  snail", "the arms to and fro, together")*: bones found in the mesh (a chain along the tail, the arms), a loop of poses rendered, drawn
  four frames to a sheet (they match), alpha pose by pose; exported to Phaser and Godot like the wind. What did not work, and is not
  offered: bending the drawn sprite itself by the model (it looked melted).

## 0.24.0 — 2026-11-21

- **Rain Girl's combo as a preset: `motion.py preset SPEC.json rain-girl-combo`** *(feedback: "keep only how much it changed, so others
  get mine by taking that preset")*. `presets/rain-girl-combo.json` keeps what was done to Mixamo's two moves - the axe chop made a
  sword cut (bend 0.55, lag 0.9, the stroke 0.75-1.25 s), the feet on the ground, the backhand started from the cut's pose at 1.40 s
  (its 0.3-2.0 s, blended over 0.4 s) - and the two actions; never the moves themselves (Mixamo's may be used, not handed on). The
  user downloads the two FBX files; the preset carries them on and makes the same changes. Built from scratch it matched the game's
  rig within 3 mm. Missing a file, it says which to download from Mixamo and how.
- The README says which Mixamo moves to download and with which settings, and that SpriteCast comes with no moves.

## 0.23.0 — 2026-11-21

- **A swing's effects as a set: `fxpack.py export --set water-swing | fire-swing`** *(feedback: "the right one looks better - keep this
  pairing, fire and water")*. What a swing round the character plays together, at 2x, with fx.json's `"sets"` saying when each starts
  and on which layer: water - the shockwave ring and the water's ripple on the ground (the ripple 100 ms after, from its third cell),
  the spin slash round her; fire - the pack's own flame ring (its flames stand up: the far half behind her, the near half in front) and
  the spin slash as fire. `preview --set NAME` shows them as the set plays them.
- **`fxpack.py --fire`**: an effect's lights and darks to a fire's colours. `--hue` turned the blue ring a washed-out pink.

## 0.22.2 — 2026-11-21

- **Fixed: `pixelart.py --again NAME` without `--yes` deleted the drawn sheet** and drew nothing - asking what a redraw would cost lost
  the sheet. The old sheet now stays until the new one is drawn (with `--yes`).

## 0.22.1 — 2026-11-20

- **A speck that came apart from the figure goes** *(feedback: "the umbrella's tip pokes out at the upper left for a moment" in the README's
  combo)*: a thin end made small (an umbrella's tip, a sword's point, a strand of hair) could be left as 1-3 pixels on their own beside the
  figure - and a pixel put in by hand in `pixeledit.py` stays where it was put when the frame is drawn again with the thing moved (grey
  painted on the umbrella's tip over a white speck, the swing then made again: the one the user saw). `pixelart.py` now takes off, after
  the hand's edits, whatever does not touch the figure, not even at a corner, and is 3 pixels or fewer, and says how many and how many of
  them were put in by hand. Kept with `--keep-specks` or `"keep_specks": true` in the spec (dust, sparks meant that small). A swing's water
  and the shadows keep their drops.

## 0.22.0 — 2026-11-20

- **Attacks that join** *(feedback: a second swing for Rain Girl's combo - "the moves between the attacks look odd", "the legs change too
  abruptly", "made for an axe")*: `motion.py`, free, on the rig. `ground` puts a carried Mixamo clip's feet on the ground (it stood 8-15
  cm in the air), `plant` holds the feet where they stand and gives the hips' turn to the spine, `link` starts one move from the pose the
  last one is in - its difference fading out inside the wind-up, the stroke untouched (how games join a combo) - `blade` makes an axe's
  chop a sword's cut (less bend; the blade running on from the arm on an arc round the shoulder), `join` makes a combo one clip to
  render at 24 frames a second and look at. reference/character.md, "Moves that join".
- **253 pixel effects come with SpriteCast** - [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry) by Pixel VFX Studio, CC0 1.0, its
  strict tier (`effects/pvfx/`): hits, splashes, fire, explosions, ice, lightning, smoke, sword trails, projectiles, pickups. `fxpack.py`
  finds one, shows it, and writes it out for a game at the sprites' pixel size, in their colours if asked (`--palette`, `--hue`). Rain Girl
  plays nine of them; a ring round the girl is cut at its middle, the far half behind her. reference/pixel.md, "Effects from the pack".
- **A long thing swung far is drawn, not left out**: a frame too wide for two to a sheet gets a sheet of its own; a frame too tall (an
  umbrella straight up over the head) a sheet of its own standing up (1024x1536). Before, the whole facing was left out - and a frame
  that fitted no sheet ran on into the drawing and stopped it half paid; now it is named and left out.
- **A swing's water fades out with the distance from the figure** instead of being cut in a straight line where it ran off the render's
  frame; an action with `"trail"` renders in a 1024 px frame (768 before) and `render` says when its trail still runs off.
  `"trail_reach"` in the action sets how far it shows (Rain Girl's combo: 2, the user's "twice as far"; the frame grows with it).
- **Fixed: the first frame of a swing with a trail showed an arm raised straight up.** three's mixer writes a bone only when its value
  changed; the shoulders lifted after each pose were never undone on a bone the clip holds still, and tracing the trail poses the
  swing 200 times first. The pose is now put back before every new one (and after the hand's check shots). Renders without a trail
  come out the same to the pixel.
- The rain girl's downward cut and backhand, four facings, 64 frames with their water - one person throughout - made with all of it.
  The README's banner shows the combo now: the cut's water bursts on a mushroom, the backhand's ring sweeps round her and wets the title.

## 0.21.0 — 2026-11-19

- **How deep a shadow is can be set** *(feedback: on Rain Girl's dark, rainy ground the baked shadows were lost and the sprites looked
  as if they did not stand on it)*: `"shadow_strength"` in a prop's or a character's spec, `--shadow-strength` on `proppixel.py`,
  `--strength` on `propshade.py`, and a slider in the light editor (`lightedit.py`), kept in the spec on Save. The number is how many
  times the shadow is laid over itself: 1 as the light gives it, more for dark ground, under 1 paler. Free: nothing is drawn again. A
  character's `shadow_alpha` in character.json goes with it, so the exports show it right.
- **Pixel art's shadows are 1.5 times as deep by default** (56 % at their deepest -> 71 %, 10 % at their far edge -> 15 %): pixel art says
  things a little louder than they are. **It changes how a pixel prop's and a pixel character's shadow looks the next time it is
  baked** - `"shadow_strength": 1` gives the old one. Painted character sets and smooth shadows stay at 1. The README shows why, the same
  tree and character at 1, 1.5 and 2 on dark ground and on a pale floor.

## 0.20.0 — 2026-11-18

- **Rain Girl is playable**: the game made with SpriteCast runs in the browser, with a leaderboard - linked from the README
  ([play](https://sunghwan0112.github.io/rain-girl/), [code](https://github.com/Sunghwan0112/rain-girl)).
- **A character's shadow is light as it falls now**, like a prop's baked one: the posed 3D body is pressed onto the ground along 16
  directions across the sun's disc and 48 across the sky, and what each hides is added up - so it is deep where the feet stand and
  under the body, and pale out at its edge, not one hard shape at one strength. Frame by frame, free as before. character.json says how
  dark to show the strips (`"shadow_alpha": 0.56`); the Godot, Phaser, Unity and Aseprite exports read it. Pixel sets get it in five
  steps. **It changes how every new character's shadow looks, and the render takes longer** (64 passes a frame: ~9 minutes for a
  character with three actions, where it took about one). `"shadow": "flat"` in the spec keeps the old one. Sets made before stay as
  they are until rendered again; seated shadows are still the hard shape.
- **A prop's 3D model now gives the game its rules too** (free, baked with the shadow). `solid-<side>.png`: where a walker cannot stand -
  the prop's footprint, cut from the model below 0.4 m (a trunk's foot, a table by its four legs). `"collide": {"cover": [0.55]}`:
  `cover-<h>-<side>.png`, what stops a thing flying at that height - a trunk does, the crown over it does not. Each with its place and
  an outline for a collision polygon in pixel.json; `preview-collide.png` to look at. Made for Rain Girl, where fireballs break on
  trunks and rocks.
- **A character in a prop's shade**: every baked shadow now says how to read it for a point above the ground (`per_m_up`, `height_m`),
  so her feet, middle and head each darken by what stands between them and the sun.
- **Pixel props into an engine**: `export.py PROP/out-pixel` writes a Phaser 3 module and a Godot 4 scene with the shadow, a lamp's
  light, the wind, the footprint as a collision polygon, and `shade` / `cover` to ask. Opened and checked in Phaser 3.90 and Godot 4.7.
  Unity and Aseprite: characters only, as before.
- **The wind in a small thing** (`"sway": "caps"`; chosen by itself under 700 moving pixels): mushrooms nod at the cap. Their parts are
  read off the sprite - the model cannot part them at 20 px - and lifted as they move, so no second edge shows.
  [`examples/forest_mushrooms`](examples/forest_mushrooms).
- **The wind in a pixel prop, from its 3D model** (`"sway": "leaves"`, `propshade.py --sway leaves`; free): the crown's leaves are cut
  into clumps from the model - each leaf pixel takes the model's point it shows, the points grouped by where they are in 3D, the near
  boughs apart from those behind - and every clump moves whole, a pixel at a time, far ones laid first, the trunk still; a gust leans
  the top clumps. No warp of the picture, no drawn frames. A moved clump takes its edge with it - the dark line round
  the crown goes with the clump beside it, and the leaves a clump leaves behind are taken off at the crown's edge (kept inside it) -
  so no second outline shows. `sway-<side>.png` (12 frames x still / breeze / gust), `clumps-<side>.png`
  and each clump's place for a game that moves them itself, `preview-sway.gif`. Made for Rain Girl's forest, where a sheared and then
  a rippled crown both looked wrong. `examples/forest_tree` shows it, with leaves that let light through its shadow. *(feedback)*
- **A pixel prop's shadow, baked from its 3D model** (`propshade.py`; `proppixel.py` runs it itself, free, a few seconds a prop): the
  light on the ground is the sun's part and the sky's, each as much as the thing leaves open - so the shadow is deep close by (under a
  cart, round a trunk's foot) and paler where it falls from high up (a tree's crown, light coming through between its leaves), in
  five steps of pixel art; the sun the size of the real one, so a bare branch's shadow comes out sharp. The sun is
  the guide's own light, so the shade drawn on the prop and its shadow agree. `--shadow overcast` for a grey day (no sun: only the
  soft dark round it), `none`. `shadow-<view>.png`, where it sits in `pixel.json`, `preview-shadow.png`. Made for a rainy forest game,
  where a flat shadow of one strength looked pasted on. No new package: the model is read by the skill itself. *(feedback)*
- **Indoors, a lamp where you put it** (`--lamp x,y,z --lamp-size r`, or `"lamp"` in the spec): the shadow falls away from it,
  longer the lower it hangs, sharp from a bare bulb, soft from a big shade, fading with its light across the floor. Without it, the
  sun. *(feedback)*
- **See-through parts** (`"see_through": [{"colour", "open"}]`): a wicker weave or a crown of leaves is only painted on a model;
  the parts of that colour now let that share of the light through. A rattan peacock chair (`examples/rattan_peacock_chair`, a Tripo
  model, pixel art) shows it under six lights. *(feedback)*
- **`lightedit.py`: move the light yourself** - a page on your computer with the prop on a floor: drag the lamp, lift it, size it,
  and the shadow is redrawn as you go; Save bakes every side and keeps the light in the spec. propshade.py works it out once
  (`prepare`) and then each shadow in ~0.15 s; `pixel.json` now says where each side's footprint middle is (`"foot"`), where a
  lamp's place is measured from. *(feedback)*
- **A lamp's light on the floor, baked too**: `light-<side>.png` - brightest right under the lamp, falling off as it really does
  ((h/d)^3), the prop's shadow cut out of it, its steps dithered so no rings show; lay it on the floor with ADD. The light editor
  shows the floor lit by it. *(feedback)*
- **The lamp itself, for a game**: `lamp.png` (the light as pixel art: a core its size, a warm rim, a dithered glow) and where it
  is in every side's pixels (`pixel.json`: `lamp`, each view's `lamp.at` / `lamp.spot`), so a game can draw the floor, its light,
  the shadow, the prop and the lamp as the editor showed them. *(feedback)*
- **Your own lamp in the light editor**: load a picture of it, click where its light comes from, and drag it round the prop - it
  stands on the floor in front or behind as it should, its light from that point; saved in the spec and given to the game
  (`lamp.png` is then yours, with its foot and light point). Mark its light or its foot with a click on it (a ring shows the light's
  size, a red cross where it stands); scale it 0.25-3x - up by whole pixels, down by SpriteCast's pixel reducer - its height in
  metres shown. Lamps loaded are named and kept (`~/.spritecast/lamps`, for every prop), each a button; "Save this
  lamp's settings" keeps how it was set; "Bake & save the scene" and the page opens as it was saved. "Delete this lamp"
  (two clicks). Any picture loads (PNG, JPG, WebP): a plain background is cut away, pixel art shown enlarged goes back to its
  own pixels, one far too big or small starts at ~1.5 m. A pixel floor lamp to try (drawn by GPT from an iso block guide, `examples/lamps/floor_lamp.json`) is in `examples/lamps/floor_lamp/out-pixel/sprite.png`. *(feedback)*
- **Pixel or smooth light**: `"light_style": "pixel"` (steps, dithered - the default) or `"smooth"` (gradients) for the glow and the
  floor's light - and the shadow itself: five steps, or a gradient for a game not in pixel art (`--style smooth`); a switch in
  the editor. *(feedback)*
- **A weave is read with its model** (props with `see_through`): the palette had folded GPT's white paper into the rattan chair's
  cream, so the white-speck rule found none - and the AI cut-out had cut into the cushion where it met the arm. Now each pale pixel
  and each cut-out hole inside the thing asks the model what is there: the front surface, and what lies behind it. Pale where the
  model is not white is paper: the floor shows (see-through) if nothing is behind, else the cushion or the far side of the weave, in
  the sprite's own colour; a pale piece the model has white (the cushion) stays whole; a hole where the front is solid is filled. On
  props without `see_through` nothing changes (the forest props came out pixel for pixel the same). *(feedback)*

## 0.19.1 — 2026-11-17

- **A pixel prop's white specks are cleared by its render**, as a character's are: the AI cut-out took the gaps between a tree's leaves
  for leaves and left them white. White where the render has nothing is made see-through, white where it has the object in a dark
  colour is painted the colour beside it, a light part of the render stays. A forest tree in four views came out as clean as by hand. *(feedback)*

## 0.19.0 — 2026-11-17

- **SpriteCast's own standing idle, by default.** `idleclip.py` makes a relaxed stand - the feet side by side, the shoulders let down,
  the arms close by the body - and a seamless 4 s loop of a breath and a little sway, for any rig with Mixamo's bone names; `render`
  adds it to a copy of the rig by itself (`<rig>-idle.glb`, free) and the standing views use it. The arms and shoulders were set
  beside a Mixamo "Standing Idle" (the same to 1-3 % of the height); its stand on one foot was not kept - seen from the side of the
  held thing's hand the figure came out a fifth thinner, the legs one behind the other. The motion is all made here, nothing of
  anyone's animation in it (Mixamo's files may be used, not handed on). Still thinner from that side by the arm that holds the thing
  in front of the body (the rain girl, south-west against south-east) - one hand holding something is not symmetric. `"idle_from": "tripo"` keeps the rig's own. An action can stand with something in hand on it:
  `{"name": "stand", "clip": "idle_spritecast", "frames": 3, "loop": true, "hold": ...}`. *(feedback)*
- **addclip.py carries a Mixamo FBX over by direction**: each bone turned to point where the FBX's points, in the two bodies' frames.
  A download WITH its character (a skeleton per mesh, the bones out of their bind pose) held the arms out from the body before; it
  now stands as in Mixamo. The throw it was made for came out as before. *(feedback)*
- **A hand the body hides is not drawn raised**: the pixel sheets say a hand goes on a held thing only where the cell shows one; an
  action on the SpriteCast idle gets, in the facings that turn the holding hand away, a sentence of its own. *(feedback)*
- **pixelart.py names a swing effect missing in some facings**, with the free command that renders it. *(feedback)*

## 0.18.0 — 2026-11-17

- **A held thing in the same colours in every pixel frame.** `pixelart.py` gives each part of what is held - an umbrella's handle,
  shaft, canopy, tip, read off its render - the same tones in every frame, shaded as drawn. The rain girl's umbrella had come back
  in four yellows across her facings and its shaft silver in some. Only the thing is touched: not the hand round it, the hair, the
  coat beside it or the outline. Free, by default; `--held-as-drawn` leaves it as drawn. *(feedback)*
- **Its colours from the frame you like:** `"colours_from": "carry-south-east-1"` in the `hold` takes each part's colour as drawn
  (and edited by hand) in that frame; `"handle"`, `"shaft"`, `"tip"` still name one outright. `"as_drawn": [frames]` leaves frames
  as drawn, for painting by hand. *(feedback)*
- **pixeledit: the drawing as it was, beside it and under a brush.** "as drawn beside" (5) shows the frame before the held thing's
  colours, with the 3D render and the edited frame side by side as wanted; the *as drawn brush* (O) paints it back where it is
  rubbed. Every build keeps it in `pixel/drawn-<px>/`. *(feedback)*
- An action's `"frame_words"` now reach the pixel sheets too (`pixelart.py --again <sheet>` to draw one anew with them): the rain
  girl's south-west swing lost a hand across her chin with "BOTH hands hold the umbrella". *(feedback)*

## 0.17.0 — 2026-11-17

- **Four facings: about half the drawing.** `"facings": 4` in a character's spec renders, draws, finishes and packs only the four
  diagonals (south-east, south-west, north-east, north-west): a walk about $1 instead of $2, in pixel art about $0.7 instead of
  $1.35 (the rain girl's umbrella walk and swing: 21 pixel sheets, ~$1.57, instead of 48, ~$3.60). South-east is drawn first and the
  rest follow it. `pixelart.py` draws the spec's facings. *(feedback)*
- **Every engine still takes eight directions.** `export.py`'s play() - Godot's `<name>.gd`, Phaser's module, and for Unity the new
  `SpriteCast/SpriteCastFacing.cs` (`SpriteCastFacing.Play(animator, "walk", "east")`) - shows the nearest facing a set has. Between
  two as near (east: south-east or north-east) the one shown last stays, so walking straight across does not flicker; with none shown
  yet, the one turned more toward the viewer. Checked in Phaser 3.90 and Godot 4.7 with a four-facing set; the Unity script compiled
  against Unity 6000.3's own libraries. A set with all eight plays as before.

## 0.16.1 — 2026-11-17

- **A swing's effect stays with the drawn umbrella.** The effect's extra cells (water has three to each body frame) now sit around
  the body frame's moment - a third of a frame before it, on it, a third after - instead of all after it. The drawing holds one pose
  for all three, and with every cell after it a fast swing's water was already down at her feet while the drawn umbrella was still
  up. Now the water is at most a third of a frame away, and as often behind the tip as ahead. Free, nothing to change in a spec;
  render again to get it. *(feedback)*
- The rain girl example's water, 2D in all eight facings and the pixel one, rendered again this way. (Its drawings come from renders
  made before 0.14.0's hand closing on the handle, which sits the umbrella about 20 px further into the fist; its water was rendered
  with the umbrella where the drawings have it.) Its south-east swing, 2D and pixel, is now the redrawn one the README's loop already
  showed - the shaft as thick as the render, the left hand on it in frame 5 - and the README's effect pictures (`effects.gif`,
  `effects-pixel.gif`) and joined loop (`loop-2d.gif`) are made again from it with the new timing.
- The README's first picture: the "GPT alone" side smaller and stamped, each of its failures with what SpriteCast does instead; on
  the SpriteCast side a winter night behind the floor, a row of actions from the same 3D (run, jump, the swing with its water) and
  the pixel swing with its water.
- The README in four more languages: 简体中文 (`README.zh-CN.md`), 日本語 (`README.ja.md`), Español (`README.es.md`) and Português
  (`README.pt-BR.md`). Each links to all the others, and the pictures with words in them are in each language too, as the Korean
  ones were.
- **Animations that play one after another, fixed as one**: `pixeledit.py CHAR.json --join walk,ready,slash,recover --facing south-east`
  opens their frames end to end, to play the whole loop and fix a part where it jumps - across a join as well as inside one. Each
  edit goes to its own animation's frame. *(feedback)*
- The README's pixel hand-work said as it was: only the held umbrella was fixed (its tip and edge), the character not, beyond a few
  left-over white specks; a few minutes' work. The "about 60 minutes" in 0.16.0 counted edits lost when the editor was stopped
  under them and drawn again.
- The README's joined loop (`loop-2d.gif`) without the blotches on her face: one palette for every frame, the water's blues among
  it, had left the skin a few tones. Each frame now has its own - and so does `charpipe.py loop`'s GIF, where such blotches could be
  taken for the image model's and a frame drawn again for nothing.
- The README's banner: the swing at 0.85 of its speed, the letters hop where the snowball and the water hit, the wet ones drip, and a
  winter night stands behind it all.

## 0.16.0 — 2026-11-16

- **The frames between two animations**: `{"name": "ready", "between": ["walk", "slash"], "frames": 3}` - the 3D rig's poses
  part-way from the walk into the attack's first pose, and `["slash:end", "walk"]` back out of its last. Rendered free, drawn like
  any action. A walk into a swing no longer jumps. *(feedback)*
- **The pixel editor shows where the 3D has things** (key `4`): the held thing in red, the body's outline in blue, over the frame
  being drawn. *(feedback)*
- **Animations joined into one GIF**: `charpipe.py loop SPEC --only walk,ready,slash,recover --facing <f>` (free) - a walk into an
  attack and back out, with shadows and the swing's effect, to look at the joins.
- **One frame drawn again alone**: `charpipe.py frame SPEC --only <action> --facing <f> --frame <n>`, and `"frame_words"` in an action
  for what that frame's render cannot show. A hand hidden behind the head, which the image model pulled up into sight five times, came
  right once its frame said it was hidden. *(feedback)*
- The umbrella's shaft and tip can be given colours (`"shaft"`, `"tip"`).
- The README's banner: on the left the pixel rain girl now walks with her umbrella, swings it and throws water that wets the title.
- A new README example, all drawn: the rain girl walks with her umbrella, goes into the stance, swings with water, comes back up. And
  the same loop in pixel art, with what it took by hand said plainly (1,196 pixels of 51,442, 2.3 %, about 60 minutes by someone who
  does not draw).
- A drawn sheet of fewer than four frames is cut where its figures really are: the image model may spread three figures over the
  whole width, and the fixed quarters cut through two of them.
- The umbrella's sentence asks for the silver shaft as thick as the render has it, also where the coat hides part of it (it was
  drawn as a thin wire). Effect pieces (mist, sparks, snow) no longer have a grey rim on a light floor.
- Not checked: in-between frames for an action whose clip `pack` takes its frame rate from (it takes the walk's).

## 0.15.0 — 2026-11-16

- **Files your engine opens as they are.** `export.py <name>/out` (free) writes a Godot 4 scene, a Unity folder whose editor script
  builds the prefab and a clip per animation, an ES module for Phaser 3, and one `.aseprite` an action (a tag per facing, layers,
  the feet marked). Each animation's shadows become one strip with one offset. Opened to check in Godot 4.7, Unity 6000.3,
  Phaser 3.90 and Aseprite. Pixel sets are not exported yet.
- **Effects on a swing**: `"trail": "water"` in an action that holds something - `plain`, `wind`, `water`, `fire`, `drops`, `flames`,
  `leaves`, `greenleaves`, `petals`, `snow`, `sparkle`. Free, nothing drawn, and it follows the real motion: worked out from the
  path the held thing takes on the rig in that action and facing (not one stock arc), a sprite of its own over the body, so an
  action already drawn gets one. Pieces fly on from frame to frame; water and fire move as one
  body (a sheet that tears into strings and drops, with mist; a flame coloured by its heat, with ash); only the swing itself, not
  the wind-up; water and fire at twice the body's frames. In pixel art too (hard edges, mist see-through). The exports carry it as a
  third sprite. *(feedback)*
- The rain girl example has the water effect on her slash, and her pixel slash had white specks taken off by hand.
- Not checked: effects on a held thing other than the umbrella; your own piece pictures (`"image"`); a whole `pixelart.py` run
  writing the effect; Unity versions before 6.

## 0.14.1 — 2026-11-13

- `SPRITECAST_MODEL=gpt-image-2.6-sunburst` draws with OpenAI's newer image model. **2.5 stays the default**: tried on seven
  sheets, 2.6 drew a held thing's colours and a walk's two halves better, a second half's arm worse (twice running), and pixel art
  no better ([reference/tips.md](skills/spritecast/reference/tips.md)).
- The left-hand example's west walk: its two halves had come out 6 % apart in size and the head stepped between them (26 px of
  1024). Its first half is drawn again; the step is 14 px, not gone.

## 0.14.0 — 2026-11-12

- **A character that is not the same on both sides.** `"mirror": "never"` in the spec: nothing is ever flipped from its pair - not by
  `redraw` either, which until now settled a facing that stayed low with its pair's frames flipped. Such a facing now gets its low
  frames drawn alone. *(feedback)*
- **Something carried all the time**: `"hold": {"kind": "pistol", "hand": "left"}` in the spec itself puts it in the hand through the
  walk, the standing views and every action; the drawing is told which hand and where each render has it, and `finish` checks it is
  there. `hand` works for an action's own `hold` too. A thing already in your rigged model: `{"in_model": true, "words": "..."}`.
  A `pistol` and a `watergun` are built in beside the umbrella. *(feedback)*
- **The hand closes on what it holds**, whatever it is: the handle goes into the fist, the four fingers bend round one side of it
  (joints together, in a finger's proportions, until they touch - not through it) and the thumb round the other. `render` prints
  each finger's bends and how far its tip is off the handle, and saves `render/hand-<name>.png`: the hand from all round, to look at
  before anything is drawn. The guns' grips are thin enough to get a hand round. *(feedback)*

## 0.13.0 — 2026-11-12

- **Palettes by name**: 15 come with the skill (`--palette pico8`, `gameboy`, `nes`, `c64`, `db32`, `endesga32`...), and
  `--palette list` shows them. Your own palette can be any file Aseprite reads: `.png` `.gif` `.bmp` `.pcx`, `.hex`, `.gpl`, `.pal`,
  `.act`, `.col`, `.aseprite`. *(feedback)*
- The pixel editor: **any colour added to the palette**, and **frames copied, deleted and moved** - a copy of a frame to draw an
  in-between on, a frame taken out, the order changed. The shadow strip and `pixel.json` follow, and every later build lays the
  same frames out again. *(feedback)*

## 0.12.0 — 2026-11-12

- **How many colours a pixel set has is yours to say**: `--colours N` (8 at least) on `pixelart.py` and `proppixel.py`, and
  `--palette FILE` for a palette you already have (a `.png` of it, or one hex colour a line). Free: nothing is drawn again.
  *(feedback)*

## 0.11.0 — 2026-11-12

- The pixel editor shows **the 3D render beside the sprite, or faint under it**, and opens a prop's views like a character's frames.
  *(feedback)*
- **Props as pixel art** (`proppixel.py`): a prop's 3D guide pixelized, redrawn and read back like a character's frame, at the pixel
  character's scale - from every side when the guide is a 3D model. New example: `examples/ramen_cart`, a street cart from four sides.
  The grid reading is now a module of its own (`pixelgrid.py`), shared by characters and props. *(feedback)*
- The rain girl's umbrella slash drawn again (seven facings' second halves) with the umbrella said part by part. *(feedback)*
- **A prop's 3D model keeps its own proportions**: it is made as tall as the blocks say with one scale, and the footprint it covers is
  reported. It was pressed into the blocks' box axis by axis, which squeezed a model whose shape the blocks only guessed (a cart's
  wheels came out oval). `"shape": "box"` is the old way. *(feedback)*
- **A held thing is described part by part**, most carefully at the hand: the umbrella's built-in sentence names its handle, its silver
  shaft and its canopy, with what each must not become. Told only "as the render shows it", the shaft changed colour between sheets and
  two fists were drawn together. `"hold": {"words": ...}` gives the sentence for anything else. *(feedback)*
- The README's first picture: GPT alone in one direction against the same character walking in eight on the game's floor, each with
  its shadow, and as pixel art. *(feedback)*
- **A held thing the figure hides** (a ball in the far hand, or in a hand raised behind a big head): the image model is told so, cell by
  cell, instead of "the ball is in the hand" - it had drawn the ball at the chest; the review counts only what the camera sees of it,
  and marks one drawn where it is hidden. *(feedback)*
- The banner: the title is under snow until the small character's snowball knocks it off. *(feedback)*
- **Small sizes.** 64 px works for a character designed small (about three heads tall, its own 3D model). **The image model is never
  asked for less than 64**: `pixelart.py --px 32` draws at 64 and `pixelsmall.py` makes the smaller set from it (strips, shadows,
  release data), free. 32 px asked for directly was tried four ways and is not offered. *(feedback)*
- A new example, `examples/rain_chibi`: the rain girl designed three heads tall, walking and throwing in eight facings at 64 px, and the
  32-px set made from it. *(feedback)*
- `addclip.py --clear-head DEG`: for a big-headed character, a hand raised past the ear swings its arm outward instead of going into
  the head. *(feedback)*
- The rig step keeps the rig it has paid for: if the animations then fail (no credits left), the next run does not buy the rig again.
- The README's banner throws a snowball at the title. *(feedback)*

## 0.10.0 — 2026-11-11

- The skill now says in its description that it makes **pixel art, actions and thrown things**, so a request for pixel sprites
  reaches it.
- A pixel build from kept drawings is **about 1.8 times as fast** (64 frames: 88 s → 50 s; the sprites are the same to the byte), and
  `pixelart.py` lost the face options that were tried and not kept (`--face-patch`, `--heads`, `--hand-faces`, `--follow`).
- The README is put **character-first**: what you can make (a walk, actions, pixel art, animals, sitting) at the top, props below;
  the pixel sprites are in `examples/rain_girl/pixel`. *(feedback)*
- **Pixel-art sprites** (`pixelart.py`, [reference/pixel.md](skills/spritecast/reference/pixel.md)): a character as real pixel art
  about 96 px tall, from its 3D renders - the renders pixelized into a guide, redrawn as pixel art by the image model, read back
  onto the grid it was drawn on, sized and placed by the render, cleaned by rule (stray white sorted out by what the guide has
  there, the outline closed), with each frame's 3D shadow. One command; it prints the plan and the cost before it spends. *(feedback)*
- **Pixel sprites fixed by hand** (`pixeledit.py`): a page in the browser, frame by frame - erase a patch of left-over white with a
  click, draw, change a colour, move a selection, copy a good face from one frame into another or into all of them; the edits are
  kept and laid on again by every later run. It and the run say how it was made: the AI's time, and the frames and pixels by hand. The run
  also reviews every frame (pose against the render, the held thing) and `--redraw` draws the marked sheets again, keeping the
  better. *(feedback)*
- **Something thrown**: a held thing can be let go (`"hold": {"until": "auto"}`) - a snowball, drawn in a colour that shows on white
  paper (`"color"`) and turned to its real one after (`"final"`); the thing's own sprites, and when, where and which way it leaves
  the hand in `pixel.json`. *(feedback)*
- **An animation from an FBX** (`addclip.py`): a Mixamo clip put into a copy of the rig as one more action, no credits. *(feedback)*

## 0.9.0 — 2026-11-10

- **Sharper at any size**: characters are rendered and fitted at 1024 px (`"render_px"`; it was 512, which kept about half of what
  was drawn), so `pack --px` gives sharp sets bigger than 256 too. Nothing is redrawn: a project rendered at 512 before keeps that
  until `render_px` is set and `render` + `finish` run again. *(feedback)*
- `finish` about twice as fast, with exactly the same frames: the head-size search compares every shift at once in whole numbers
  (it resized the head 2 million times), and the shadows' gap closing uses a separable filter.

## 0.8.0 — 2026-11-10

- **More actions**: `"actions"` in a character's spec - run, jump and a slash (Tripo's presets, or any clip in your own rig), each
  rendered, drawn and finished in 8 facings like the walk, in its own strips. `"hold"` puts something built from shapes in the right
  hand (a closed umbrella) for the slash, rendered on a wider canvas so it never runs off the frame; such frames are fitted by
  outline overlap without steadying the head (that warped the umbrella crossing it). `"head": "as_render"` (the slash's default)
  draws the head bowed as the render instead of the walk's eyes-ahead, and `redraw` covers the actions: a weapon drawn in the wrong
  place (on the other side, or raised where the render has it low) is redrawn by itself; a frame only a little off is left for you to
  look at (`redraw --low` redraws it too). *(feedback)*
- The action's prompt names it and leaves the pose to the renders: a slash spelled out ("raise it overhead, swing it down") had
  the umbrella drawn overhead where the render holds it at the side. Each cell is told where the held thing is in its render, and
  when the body hides it (seen from behind) not to draw it; the frame rules no longer say "nothing held" for an action that holds
  something. The weapon checks count only the part that shows and pass a thin thing drawn a few degrees off. *(feedback)*
- The rain girl example runs, jumps and slashes (`docs/actions.gif`).
- **Any frame size**, asked for by many: `pack --px 64` makes another set at that height from the same drawings (strips, shadows,
  `character.json` in `out-64px/`, `out/` untouched; `docs/actions-small.gif` shows 64 and 32 px). `pack` on its own now keeps the
  report in `character.json` (it had written an empty one). *(feedback)*

## 0.7.0 — 2026-11-09

- **Touch-up page** (`touchup.py`): fix finished props and character frames by hand in the browser - red clears (paper left between
  the limbs, a halo, a speck), green brings pixels back from the drawing itself (a white shirt or shoe the cut-out took for the paper),
  blue paints a prop's **front piece** (`sprite-front.png`, `"front"` in `sprite.json`) so a character can stand inside an arch, a
  gazebo or a chair's armrests. Saved as you paint; `--apply` lays them on, and `finish` lays them on again by itself. *(feedback)*
- **Sitting** (`charpipe.py sit`): the rig bent into sitting in 8 facings (free), then drawn like the standing views (`--draw`, ~$0.22)
  → `out/sit-<facing>.png` with each facing's seat point, seat height and 3D shadow. The rain girl example has them.
- **Seats** (`seat.py`): a seated character put on a finished prop - the seat's height and facing found, sat back until the knees
  reach the seat's edge - and the prop's front piece for them worked out from the two heights, no painting. Examples: the rain girl on
  the four turns of the armchair, the Tripo armchair, and seats from the author's game (a dining chair from both sides, a church pew,
  a curved park bench from both sides - `examples/seated/`).
- The seated examples' front pieces were then touched up by hand (`"front_by": "painted by hand"` in their seat.json), and the girl moved on the pew and the dining chair's back.
- On the touch-up page a seated character is **dragged to where they should sit**; letting go re-makes the seat there. *(feedback)*
- A **polygon** on the touch-up page (P): click the corners, close it, and it is filled in the colour you are painting (or erased). *(feedback)*
- Curved blocks (`"arc"`) for round things like a curved bench.
- **API keys in the plugin's settings** (`userConfig`): Claude Code asks for them when SpriteCast is enabled and keeps them in the
  system's credential store; a session-start hook hands them to the scripts. A key in the environment still works when the settings
  have none.
- The skill reads lighter: sitting, seats and the touch-up page have their own reference files, SKILL.md says to run the touch-up
  page in the background, and the skill's description names walking, sitting, seats and fixing cut-outs so it is picked for them.
- `charpipe.py pack`: the strips made again from frames/ without finishing again.
- **The cut-out no longer falls back quietly**: without onnxruntime, `finish` stops and says so, instead of cutting by the paper's
  white - a run from another Python had cut a white bikini and a grey knit dress that way, leaving paper between the arms. *(feedback)*
- Props keep their drawing laid like the sprite (`sprite-src.png`) for the touch-up's green.

## 0.6.0 — 2026-11-05

- **Renamed from iso-sprite to SpriteCast** (`spritecast`). Install with `claude plugin install spritecast@spritecast`.
- The cache folder is now `~/.cache/spritecast`, and the settings are `SPRITECAST_MODEL`, `SPRITECAST_QUALITY`, `SPRITECAST_KEY` and `SPRITECAST_KEY_MODEL`.
- The README opens with what it is (an isometric sprite generator for Claude Code). It has a roadmap and a way to send feedback.
- The examples' 3D models are credited to the Tripo API.
- The repository history is smaller (37 MB, was 125 MB): old versions of pictures were removed; every commit and every version of the code is kept.

## 0.5.0 — 2026-11-03 to 11-04

- **Four-legged animals** (`"kind": "animal"`): no bought rig; the skeleton is found from the 3D model itself. The tabby cat example.
- **Every facing drawn** by default (`"mirror": false`); a facing is flipped from its pair only when redrawing leaves it low.
- **Redraw rules**: a sheet with a frame that fits its render under `redo_below` (0.75) is drawn again, up to twice, and the better
  drawing is kept; a facing still low is settled frame by frame against its mirror pair (`"mix"`).
- **Heads sized to the 3D model** in every facing, and each sheet's whole figure sized first, so heads no longer grow and shrink between
  sheets. The crown is found below ears and antennae.
- Thin things on the head (headbands, ears, antennae) drawn as the turnaround shows them, not as the rough 3D model does.
- An anchor on the soles; flipped frames moved onto their own render; drawings refused by the image model's safety check are retried,
  then skipped with a note.
- `facecheck` (MediaPipe face landmarks): match one outfit's head size to another's.
- A 3D-only option: the renders themselves as the frames, no drawing.
- The preview makes `walk-all.mp4` (every facing walking).

## 0.4.0 — 2026-11-03

- Ready for the plugin directory: the examples' raw drawings stored as WebP (57 → 24 MiB; the finished results within a pixel).
- A README section on what is sent where and what is downloaded.
- Chromium is fetched only with `doctor.py --fix --browser`; an installed Chrome or Edge is used otherwise.
- The Tripo example's model included, so the free trial runs it too.
- The "GPT alone vs the 3D guide" comparison GIF, and the Korean README's pictures with Korean labels.

## 0.3.0 — 2026-11-03

- First version: game props and walking characters at their real size and the exact camera angle, drawn in your art style —
  a 3D guide rendered with your game's camera, redrawn by an image model, cut out and laid back on the guide, with a baked shadow and an
  anchor for your engine.
