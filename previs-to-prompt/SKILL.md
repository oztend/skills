---
name: previs-to-prompt
description: Use when the person has a previs of a shot or a scene and wants the finished clip made from it, such as a grey 3D blockout, a scene built in a game engine, an animatic, a phone run-through with friends or toys, or a sketch of who moves where. Covers building a previs that video models read, reading its length, cuts and sound for free, checking it before anything is spent, mapping every stand-in to a picture, the cut list in the form each model reads, choosing between Ditto Studio and a model that takes reference videos, the faceless pass for a run-through with a real face in it, splitting a long previs and joining the parts, drafting then finishing the same take, and fixes. Not for a shot with nothing to follow (use video-director), several timed shots written from words alone (use shot-sheet), staging a scene before any previs exists (use scene-staging), a film of several clips (use short-film), mending a take made without a previs (use fix-a-take), or footage the person has no right to use.
metadata:
  version: "2.1.0"
  updated: "2026-12-20"
---

# Previs to prompt

A previs settles where everything is, the path it takes, how fast, and when each cut comes. It
costs nothing to change. A wrong path or a late cut in a made clip costs a whole new take. This
guide takes any previs, a grey 3D blockout, an animatic or a phone run-through, reads it for
free, checks it, and turns it into the finished clip or clips.

The `oztend` guide's rules hold here: the money rule, files, refusals, the two voices. If it
isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step is its own quote and its
own yes. Other guides own their part: `video-director` writes one shot, `shot-sheet` several
timed shots from words, `scene-staging` plans a scene before any previs, `stop-the-morph` keeps
things the same inside a clip, `motion-director` gives bodies weight, `effects-director` writes
effects, `character-lock`, `scene-plates` and `creature-design` make the pictures the stand-ins
become, `photo-to-3d` turns a photo of a real prop into a 3D model for the blockout, and
`short-film` joins clips into a film.

## What the previs decides

Trust it for four things only: where everything is, the path it takes, how fast, and when each
cut comes. Throw the rest away: the block shapes, the grey, the flat light, the empty floor. The
words say both halves.

| The previs decides | The pictures decide | The words decide |
|---|---|---|
| Positions, paths, speeds, cuts, the camera's path and height | Faces, clothes, the place, the vehicle, the creature | What each stand-in becomes; light, weather, sound, effects, acting |

A still close-up or a calm view needs no previs: use `video-director`. A previs earns its keep
when the camera travels, when things cross each other, or when cuts must land on exact beats.

## 1. What the person has

Ask one thing at a time, and only what is missing.

- **A 3D blockout,** from any 3D tool or a game engine scene they built, rendered as a clip. The
  best kind: its frame is the frame the model copies.
- **An animatic:** drawn or rough frames cut to time. It carries cuts and pace but little camera
  movement, so each cut's move goes in words.
- **A phone run-through:** friends standing in, or toys and boxes on a table.
- **A sketch or words only:** a plan, never a look to copy. Use `shot-sheet` or `video-director`.
- **Nothing yet:** offer to help them make one (section 2). A phone and a doorway are enough.

**Their own footage only.** Something the person made or has the right to use. Never a clip from
a film, a show, a game, an advert or someone else's video: offer to help them film the move.

Bring the clip in as the `oztend` guide says (`upload_file`, `add_chat_file`, `import_from_link`).
Gather what each stand-in becomes (their photos, saved things from `get_my_context`, or pictures
made first), and the shape it will be watched in.

## 2. A previs that models read

**Stand-ins**
- One flat strong colour per person (blue, orange, red, green), never two alike, never grey,
  brown or pastel. In 3D, plain pills with stripes that show which way they turn; on a phone, a
  coloured top each. Background people plain mid-grey; the main prop white.
- Stand-ins carry no acting. A detailed walk, a stiff gait or a gesture in the previs is copied
  almost exactly and words barely change it: leave out any gesture that will change.
- Things are plain blocks: a long low box on discs for a car, a few plain pieces grouped for a
  hero prop. Small things soft-edged; hard corners get copied. Mark each front with a landmark (a
  glowing bar at a car's back, tape on a box's front).
- An outline the story needs gets its own simple piece, worn for the whole previs: a flat disc
  for a wide hat, a panel down the back for a long coat. Note what each stands for.
- Someone at the wheel of every moving vehicle. An empty car comes back driverless.
- No stand-ins for dust, smoke, fog or debris: they come back as lumps, trees or blocks. Leave
  them to the words; a jolt of the previs camera can time them.

**The set:** plain greys a little darker than the stand-ins, lit evenly with a little shine so
nothing melts into the walls. An empty floor gets a thin grid or a check, so speed and tilt read.
Space out repeating posts, lamps and rails, and make wheels smooth discs, and fans, rotors and
propellers soft blurred discs: close repeats strobe and turn wheels backwards. A close-up against
plain grey goes wrong: put a landmark behind it.

**The camera:** at the real height, already moving on the first frame, starts and stops eased.
One move a shot, each with a reason (a look, a step, a sound). No shot shorter than about a third
of a second. At a cut, change the size by two steps or the angle clearly, and stay on one side of
the action. Real speeds. Tight rooms, very close detail and straight-down views fail more often.

**The render:** from the camera only, with no grid lines, handles or paths from the 3D tool;
motion blur on; the watching shape, never a small preview size; silent. Any render noise stays
fixed from frame to frame: noise that crawls comes back as flicker. Export the first and last
frame of each shot too, for a model that starts or ends on a picture. On a phone: one steady
piece a shot, no crawling grain, real speed, a quiet room, toys pushed from behind and low or
pulled on a thread. Fixing the previs is free; a made clip is a new take.

## 3. Read it, free

- `check_clip` gives `seconds`, `cuts_at_seconds`, `longest_shot_seconds`, `has_sound`,
  `starts_on_a_blank_frame` and `barely_moves`. Each cut starts a shot in the cut list.
- **Cross-check the cuts.** The check reads a small grey copy: a cut between two grey shots that
  look alike can be missed, and a burst of very short shots merges into one. Read the list back,
  or ask for the cut times their 3D tool or editor shows.
- **Whip pans and flashes read as cuts.** For each doubtful one, `cut_frame` just before and just
  after it. The same place swinging past is a whip pan inside one shot; a new framing is a cut.
- **A contact sheet:** `cut_frame` at the middle of each shot, free (each is kept as a picture).
  If this app can see pictures, look; if not, ask the person what each shot shows.
- **The shot map,** one row a shot: times, framing, what happens, the camera's move, the
  stand-ins in it. Mark the heroes, key props, vehicles, animals and silhouettes, each by its
  stand-in name ("the orange pill").

## 4. Check it before any money

Go through the contact sheet. Anything here goes back to the previs, where it costs nothing.

| In the previs | What it does | Fix |
|---|---|---|
| Two stand-ins of close colours | They swap who they become | One strong colour each |
| Repeating posts, lamps or spokes; fan or rotor blades | Strobing; wheels turning backwards | Space them; smooth wheels; blurred discs |
| A close-up on plain grey | A wrong or empty background | A landmark behind, or pull back |
| Fog, smoke or dust as shapes | Trees, lumps or walls | Take them out; say them in words |
| A detailed body or toy | Its stiff moves are copied | A plainer stand-in |
| A real-looking floor or wall | Copied as it is | Plain grey with a grid |
| A shot that opens still | A dead opening | Moving from the first frame |
| Editor lines or handles in frame | They show in the result | Render from the camera only |
| A real face that reads clearly | The new face drifts back to it | Section 5, way D |

## 5. The plan, and the way it is made

Planning is free; nothing is quoted until the person agrees. One row a shot from the shot map:
times, what the stand-ins become, what the words add. Say which way below, and that each step is
priced first. What is on offer changes: read `get_details` each time. Take the first way that
fits.

**Way A. Ditto Studio, Motion.** The people and things in the pictures do what the clip does.
Best for one continuous piece. Through this app, where `find` lists it (kind `tool`, the words
"move like the clip"), with `mode` `motion`. On the website: Ditto Studio, Motion, with Clip, Who
or what moves, Who becomes who, Where it happens (The clip's, A picture, @Image1's), Model,
Quality, Shape and Takes. `get_details` gives each engine's clip lengths and picture count. **It
makes no sound and keeps the clip's own:** a silent 3D render gives a silent clip; a run-through
with talking keeps the talking.

**Way B. A model with Reference videos,** in Model Lab: Seedance 2.5, HappyWan, HappyWan Prime,
Wan 3.0 - Video or MAGI-2 - Reference to Video. Through this app: `find` with kind `model` and
makes `video`; in `get_details`, a mode with a video file beside pictures. The way for several
cuts, a full set of words, and sound through Add sound. Seedance 2.5 also drafts (section 8).

**Way C. A first frame from the previs.** `cut_frame` at `start`, then an editing tool that
changes a picture as described (`find` with kind `tool`; on the website, the Image Editor's
Change with words), the real people, things and place as its references: each stand-in becomes
its picture, the framing stays. Make the clip from that still as `video-director` says. For an
animatic, or a model that only starts from a picture.

**Way D. The faceless pass,** when the run-through shows a real person and the new character's
face keeps sliding back to theirs. A mannequin has no face to pull towards.
- Cheapest: film it again so no face reads (from behind, further off, a hood up).
- Or one extra paid run turns the clip into a grey previs, on a model that edits a video:
  Kling 3.0 Omni - Transform a Video, Kling 4.0 - Video Edit, Wan 2.7 - Video Edit,
  Gemini Omni Flash 1.2 - Video Edit, or Seedance 2.5 with the clip in Reference videos. Ask
  for each person as a smooth faceless mannequin in their key colour, the set as plain grey
  blocks in the same places, a grey grid floor, flat even light, everything sharp, and every
  cut, move and beat kept, each one named. Background people each walk their own way.
- Then way A or B on the grey clip, without the original clip: it brings the face back.
- Not yet proven on Oztend. Say so, and test it on a short piece first. A depth video of the
  run-through (the website's Depth maps tab) is an idea to test, not a way to promise: what a
  video model does with one is not known.

## 6. A previs longer than one clip

`get_details` gives each model's longest clip and how much reference video it takes in all.
- Split only on a cut, in whole seconds, each part short enough. Times start again at zero.
  The person exports each part from their 3D tool or editor; this app can't cut a clip.
- The pictures, mapping, look, light and sound lines are the same in every part, word for word.
- Parts never mention each other. Where a seam must match, `cut_frame` the end of the part
  before and send it as a picture whose one job is the place's light and colour, not its framing.
- When every part is made, `join_clips` puts them together in order, free; then `check_join`.

## 7. The words

For way B, in full. A previs prompt may run long: the clip carries the motion, the words carry
the rest. For way A, keep it short: the mapping (3), the place, and what the words add. In this
order, pointing at pictures and never describing what they show:

1. **What this is:** a grey previs; keep its cuts, camera path, every move and its timing; make
   everything real.
2. **Pictures, one job each,** in the order sent, named as the field's help says.
3. **The mapping,** one line a stand-in: its shape in the previs, what it becomes, which picture,
   its facing landmark. Whatever glows is a real light. Say what each plain shape stands for. A
   stand-in with no picture gets a few plain words. Then: every grey, untextured surface becomes
   a real material, and real grey things stay what they are (concrete, a grey car).
4. **The layout,** one line: which way the place runs from the camera, and who stays ahead of or
   behind whom.
5. **The cuts,** one line each, in whole seconds, in the form the model reads: Seedance 2.5
   `Shot 1 | 0-4s:`, Wan `Shot 1 [0-4s]:`, any other `[0-4s]`. Each agrees with the clip:
   framing, who, what happens, the move and its cause. A long take is one unbroken shot to its
   end second. A burst of very short shots is one moment. A black hold is black. Where a face
   reads, give those seconds and point at its picture there. A fix for one shot stays in its
   line. The last line says where the film ends, still alive (a breath, a look).
6. **First frame,** written as the real picture it opens on, with each person at their mark and
   mid-action.
7. **Camera feel,** once: steady, handheld or riding along, at about two thirds of the previs's
   shake, since models overdo it.
8. **Light and look,** once: one look that moves nothing and changes no timing; one light
   direction, time of day and weather for each place, in every shot and every part.
9. **Real surfaces:** what each really is and does; light only from sources that are there.
   Lettering in quotes, spelled exactly.
10. **Sound,** where the model makes it: sounds tied to the cuts, any line word for word.
11. **Counts,** to close: how many of each. Who holds what, on which side: `stop-the-morph`.

> This clip, @Video1, is a grey previs. Keep its cuts, its camera path, every move and its
> timing exactly, and make everything in it real. @Image1: the rider's face and clothes.
> @Image2: the motorbike. @Image3: the market's stalls, materials and evening light, not its
> framing. The orange striped pill is the rider from @Image1. The long box on two discs is the
> motorbike from @Image2; its glowing bar is the tail light, at the back. The green pill is a
> stall-keeper in a plain apron. The grey boxes on both sides are stalls under tin roofs. The
> checked floor is a wet earth lane. Every grey, untextured surface becomes a real material; the
> concrete kerb stays concrete. The lane runs away from the camera to a blue door at its end.
> Shot 1 | 0-4s: wide and low at the lane's mouth. The bike swings in from the right and races
> away down the lane, the camera following close behind it.
> Shot 2 | 4-9s: close, side on, the camera riding at his shoulder as he weaves past the
> stall-keeper, who steps back. His face reads from 5 to 8s, as in @Image1.
> Shot 3 | 9-12s: medium, from behind. He brakes at a blue door, the back wheel slides in the
> mud, and he looks up, breathing hard. The film ends at 12s.
> First frame: the lane at dusk, the bike already leaning into the turn. A light handheld feel.
> One dusk sky low on the left in every shot; the stall bulbs are real lights; faces stay
> readable. Wet earth mirrors the bulbs; tin roofs are dented and streaked with rust; tyres are
> matte rubber. Sound: the engine rising at each cut, rain on tin, the skid. One rider, one
> motorbike, one stall-keeper.

For way C, write the shot as `video-director` does from a first frame.

## 8. Draft, then finish

- Test the hardest stretch first, small. On Seedance 2.5, turn on Draft first. When the draft is
  right, finish that same take: the Draft box, listed under `earlier_results`, takes its
  `result_id` from `check_jobs`. HappyWan has no draft: test a short part at a small size first.
  Ditto: one take at its lowest Quality. `spend-smart` says when a trusted previs skips the draft.
- Check it against the previs: path, timing, cuts, every stand-in replaced, nothing grey left.
- Silent and needs sound: way B with Add sound, or a model that makes sound for a video,
  Mirelo SFX 2.0 - Sound for a Video or Seed Audio 1.5 - Video to Audio. That sound is a file of
  its own: the person lays it under the clip in their editor, or `join_clips` lays it under a
  joined film as `music`, with `music_level` `loud`.

## When something is off

Change one thing, say what changed, and quote again. `fix-a-take` has the full method. When the
model redraws one piece of the set the same wrong way twice (a railing it keeps making a wall),
stop arguing in words: change that piece in the previs to what the model draws easily.

| What the person sees | What to change |
|---|---|
| Grey or block shapes in the result | A mapping line for that block; the every-grey-surface line; a plainer stand-in |
| A cut late, early or missing | Times against `check_clip`; whole seconds; the model's cut form |
| A cut inside a long take | The long-take line, with its end second |
| Parts don't match | Shared lines word for word; the same pictures in the same order; the seam picture |
| The wrong angle in one shot | That shot's framing words only |
| The camera doesn't follow the previs | Fix the previs (real height, one eased move), not the words |
| A part reads as something else (a claw as a second head) | Its own mapping line, and its own colour in the previs |
| Fog or smoke turned into trees or lumps | Out of the previs; into the words |
| Black silhouettes | Light from a named source reaching the faces |
| Scrambled lettering | Spell it in quotes, or a plain surface and the words added in an editor |
| A game or render look | The real-surfaces line; no quality words |
| Stiff, copied movement | A plainer stand-in; the movement in words (`motion-director`) |
| The new face slides back to the run-through person | Way D |
| A beat comes before its cause | Spell out the cause, with its second |
| The hero changes in the last seconds | Point at its picture again in the last shot's line |
| Something invented after the end | The last line, saying where the film ends |
| Crying nobody asked for | Take out welling or glassy words; calm, composed (`acting-director`) |
| Talking or room noise comes through (way A) | Film it again in a quiet room |
| A box, tape, the table or a hand shows | A plainer stand-in; a place picture (A picture) |
| It looks slowed down or rushed | Real speed in the previs |
| The job is refused for what it shows | Say so plainly. Don't reword it to get past the refusal |

## Never

- Never quote before the person agrees to the plan, or start without their yes.
- Never let the previs decide how anything looks, or argue with its camera in words.
- Never describe a picture in words when the file can be sent. Point at it.
- Never use a clip the person has no right to use.
- Never name camera gear or lens numbers; describe the look.
- Never promise the result follows the previs exactly. Test first.
- Never put a real person's face in a clip unless they have agreed (`character-lock`).
