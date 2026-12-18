---
name: previs-to-prompt
description: Use when the person has a rough run-through of a shot and wants the real clip made from it, such as a phone clip of friends or of toys and boxes on a table, a sketch, or a plain account of who moves where. Covers filming a run-through that works with plain stand-ins, reading the camera and the timing from it, the shot plan and camera lines, using the run-through itself as the movement where Oztend can, the words for the model, one small test before the keeper, and fixes. Not for a shot with nothing to follow (use video-director), a film of several clips (use short-film), a clip that came out wrong (use fix-a-take), the acting (use acting-director), or one quick clip (use oztend).
metadata:
  version: "1.0.0"
  updated: "2026-12-18"
---

# Previs to prompt

A rough run-through settles where everything goes, how the camera moves and when things
happen, and it costs nothing. A wrong camera move in a made clip costs a whole new take.
This guide reads the person's run-through, turns it into a shot plan and camera lines,
then into the words for the model, and uses the run-through itself as the movement where
Oztend can.

The `oztend` guide's rules hold here: the money rule, files, refusals, the two voices. If
it isn't loaded, read it with `get_guide`, topic `oztend`. `video-director` writes one
shot in full; `character-lock` and `scene-plates` make the pictures the stand-ins become.
Each paid step below is its own quote and its own yes.

## What a run-through decides

It carries where things are, how the camera moves, and when. Never how anything looks.

| The run-through decides | The pictures decide | The words decide |
|---|---|---|
| Where people and things stand and move | Who they are and what they wear | The light and the mood |
| The camera's path, height and speed | The real place | What each stand-in becomes |
| When each thing happens | The product, the car, the creature | Sound, weather and anything wild |

Not every shot needs one. A still close-up, a product turning slowly or a calm view is
easy to write: go straight to `video-director`. A run-through earns its keep when the
camera travels, or when people and things cross each other.

## 1. What the person has

Ask one thing at a time, and only what is missing.

- **A clip of the run-through.** Bring it in the way the `oztend` guide says
  (`upload_file`, `add_chat_file` or `import_from_link`), then read it (section 3).
- **A sketch.** It is a plan, not a picture to copy. Read from it who stands where, where
  the camera is and which way things move. Never send it to a model as a look to follow.
- **Words only.** Ask where each person or thing starts, where they go, where the camera
  is, how it moves and how long the shot runs. That is a run-through on paper.
- **Nothing yet.** Offer to help them film one (section 2). It takes a few minutes.

You also need what each stand-in becomes: the person's own photo, a saved character,
product or place from `get_my_context`, or a picture made first (`character-lock`,
`scene-plates`). And where the clip will be watched, for its shape.

## 2. Film a run-through that works

**Stand-ins: the simplest one that carries what's needed.**

- A person for a person, in plain clothes. Their body shows which way they face.
- A plain thing for a thing: a box for a car, a cup for a building, a ball for anything
  fast. One colour each, so the words can say "the red box becomes the car", and a strip
  of tape on a box's front to show which way it faces.
- Keep them plain. A detailed toy brings its own way of moving: a toy car corners like a
  toy. A plain marker says where; the words say how.
- Leave the wild parts out: crashes, skids, smoke, splashes, a crowd scattering. Say them
  in words, so they move for real.
- Hands: push from behind and low, or pull with a thread. A hand in frame may stay.

**The phone is the camera.**

- Hold it at the real height: eye level, waist height, or on the table for a low view.
- One move a shot, slow and steady. Walk forward to push in, step sideways to travel
  along, lift your arms to rise.
- Travel with the subject and keep it in frame. Quick swings read as a lost camera.
- Real speed: the box takes as long to cross the room as the car would.
- One piece, no cuts: upright for a tall video, sideways for a wide one.
- A quiet room, no talking and no music: a clip that drives the movement may bring its
  sound along.

Watch it back once. Does the camera end where it should? Is everything in frame when it
matters? Is it as long as the real shot? If not, film it again. Fixing the run-through is
free; fixing a made clip is a new take.

## 3. Read it

- Call `check_clip` on the clip, for free: its length, whether it cuts, whether it moves,
  whether it has sound. A cut means two shots, or film it again in one piece. Sound
  means a noisy room: film it again if the clip will drive the movement.
- Ask the person to walk you through it beat by beat, with the seconds from their phone's
  player. If this app can watch the clip, watch it and check what they said.
- Write the **mapping**, one line per stand-in: "the red box is the car (the car photo)",
  "the friend in grey is the woman (her saved character)".
- Write the **camera lines**, one line per move: when, how big the frame is, the height,
  the move, and where it ends.

> 0-4 s: wide, at waist height. The camera travels left with the car, keeping it in the
> left third of the frame.
> 4-7 s: the camera slows and pushes in as the car stops beside the woman.
> 7-10 s: a medium shot at eye level. The camera holds still on her face.

- List what the words must add: the wild action, the weather, the light, the sound.
- Say how the shot looks, never the camera or lens it was filmed with.

## 4. The shot plan

Planning costs nothing. Nothing is quoted until the person agrees to the plan.

Write one row for each shot, one shot for each piece of run-through:

| Shot | From the run-through | The stand-ins become | Camera lines | Added in words |
|---|---|---|---|---|

Read it back in plain words. Say which way it will be made (section 5) and that each step
is priced before it starts. For several shots joined into one film, read `short-film` too.

## 5. Choose how it is made

What is on offer changes, so read it each time. Take the first way that fits.

1. **The run-through as the movement.** `find` with kind `tool` and words such as "make
   the pictures move like the clip". Where it is on offer, one tool has the people and
   things in the person's pictures take the places of those in a clip and move as it
   moves. Its `get_details` gives the mode that does this, the `place` choices, the
   engines and the clip lengths each takes. When it isn't listed, go on.
2. **A model that takes a clip as a reference.** `find` with kind `model` and makes
   `video`, then `get_details`: look in `modes` for one whose fields include a `files`
   entry of kind `video`, beside pictures. The field's help says how the words name
   each file.
3. **A first frame made from the run-through.** For any video model that starts from a
   picture, or the one the person wants. The camera lines go in the words.

### Way 1: the tool that follows the clip

- `clip`: the run-through. Its length is the result's length: check it against the
  engine's lengths in `how_to_quote`. Too long: film only the part you need.
- `pictures`: one for each stand-in, in the mapping's order. Name them in the words as
  `how_to_quote` says, in the order sent.
- `place`: a place picture (`place_picture`) when it was filmed on a table or in the
  wrong kind of place, so the table never shows; the clip's own place only when it was
  filmed somewhere right. A place picture is sent last, so it takes the next name.
- `words`: always write them. Left empty, the tool can't know the red box is a car.
- `takes`: one for the test. Each take is priced.

### Way 2: a model with a clip reference

The run-through goes in the clip field and the pictures in the picture field, under the
mode that takes both. Use the same words as way 1, each file named as its field's help
says, and only files you attached.

### Way 3: a first frame from the run-through

1. `cut_frame` on the run-through, at `start`. Free: it keeps the opening frame as a
   picture of theirs.
2. `find` with kind `tool` and words "edit a picture": the tool that changes a picture
   the way the person describes. The frame is the picture to change; the pictures of the
   real people, things and place go in as its references. Ask for the real scene in the
   same view: each stand-in becomes its picture, the camera's height, angle and framing
   stay, and nothing of the stand-ins, the table or the tape remains.
3. Quote, ask, start, and show the person the still. Change it until they like it.
4. Make the clip from that still as `video-director` says for a first frame, with the
   camera lines in the camera part of the words.

The same edit, asking only for the real place with every stand-in gone, makes the place
picture for way 1.

## 6. The words

For ways 1 and 2, in this order: what each stand-in becomes, the place, what to follow
from the clip, what the words add, and one closing line.

> The red box becomes the car in @Image1; its box shape never shows. The friend in grey
> becomes the woman in @Image2. Set it in the street in @Image3, in its own light. Follow
> the clip only for where everything goes, the camera's path and the timing. As the car
> stops it skids, throwing up dust. Nothing of the boxes, the table, the tape or a hand
> shows in any frame.

- Spell the pictures' names exactly as the tool or the field gives them.
- Add no camera moves to the words. The clip carries the camera, and words that argue
  with it lose.
- Never describe what a picture shows. Point at it.
- Speech and sound: as `video-director` says, and only where the model makes sound.

For way 3, write the shot as `video-director` does from a first frame: what changes, then
the camera lines, in order. Times help on a long shot; if the test ignores them, keep the
order and drop the times.

## 7. One small test, then the keeper

- Test the hardest part first, short and small: for way 1 a run-through of just that
  part, one take, the smallest size on the list. Quote it, say the price with any
  `notes` or `adjustments`, and start only after the person's yes.
- Watch it against the run-through. Did it follow the path, hit the timing and end where
  the camera should? Is every stand-in replaced, and nothing of the table left?
- Camera wrong: film the run-through again. Don't reword the prompt for it.
- When it holds, make the keeper: the whole run-through, at the size wanted. That is a
  new take, a new quote and a new yes. Watch it again, since a new take can differ.

## When something is off

Change one thing, say what you changed, and quote again.

| What the person sees | What to change |
|---|---|
| The camera doesn't move as in the run-through | Film it again: the real height, one steady move. Way 3: one move a shot, in plainer words. |
| A box, tape, the table or a hand shows | A plainer stand-in. Say once more what it becomes and that its shape never shows. Use a place picture. |
| A thing moves like a toy | Swap it for a plainer marker, and say in words how it moves. |
| The crash or the smoke looks like cotton wool | Take it out of the run-through and say it in words. |
| Two stand-ins swap who they become | One colour each, and the mapping in the same order as the pictures. |
| The tabletop is the place | A place picture, made from the opening frame with way 3's edit. |
| It looks slowed down or rushed | Film it again at real speed. |
| A face drifts | A clearer front picture of the person (`character-lock`). |
| The room's noise comes through | Film it again in a quiet room, without talking. |

## Never

- Never quote before the person agrees to the plan, or start without their yes.
- Never let the run-through decide how anything looks.
- Never send a sketch or a run-through as a look for a model to copy.
- Never describe a picture in words when the file can be sent.
- Never promise the result follows the run-through exactly. Test first.
- Never put a real person's face in a clip unless they have agreed (`character-lock`).
