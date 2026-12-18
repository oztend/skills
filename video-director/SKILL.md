---
name: video-director
description: Use when the person wants a clip, or a run of clips, directed with care. Covers whose shot it is and what the viewer should feel, the shot list, writing each shot for the model being run, start and end frames and reference files, speech and sound, one test clip before a batch, and fixing a clip that came out wrong. Not for a video recipe that already carries its own direction, for making the character or the place first (use character-lock and scene-plates), for a rough run-through or sketch to follow (use previs-to-prompt), or for changing a finished clip (use an editing tool from the oztend guide).
metadata:
  version: "1.1.0"
  updated: "2026-12-18"
---

# Video director

A clip works when one thing happens in it and the camera knows why it is there. This
guide plans the shots, writes each one for a video model, tests one before making many,
and fixes what comes out wrong.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step
below is its own quote and its own yes, as that guide says.

## Before you start

- `find` with the person's own words first. A video recipe carries its own direction.
  If one fits, use it. Direct with a model when none fits, or when the person wants
  control.
- You must know three things. Ask one at a time, and only for what is missing.
  - **What happens**, in the person's own words.
  - **Who is in it, and where.** Are there files for them: a character's reference
    picture, a plate of the place, a first frame? Check `get_my_context` and ask. If
    not, offer to make them first (the `character-lock` and `scene-plates` guides). A
    clip made from words alone holds a face least well.
  - **What it is for**: the screen it will play on, and whether it needs sound or
    speech.
- These have sensible defaults. Say them, don't ask: one shot, eye level, a slow steady
  camera, natural light, the model's own default length.
- If the person has a rough run-through, a sketch or a plan of who moves where, read the
  `previs-to-prompt` guide: it turns that into the shot list.

## The method

Five stages. The first two cost nothing. Nothing is quoted until the person has agreed
to the shot list.

### Stage 1. Whose shot, and what feeling

Two questions, one at a time, unless the person has answered them already: "Whose
moment is this?" and "What should someone feel watching it?" The answers choose the
camera.

| The viewer should feel | The camera |
|---|---|
| Calm, at ease | Level and still, or a slow push in, on a wide frame |
| Tension | A slow push in, a tighter frame, less light |
| Power | A low angle, looking up at them |
| Small or alone | A high angle or a very wide frame, the subject small in it |
| Close to them | A close-up at eye level, the background soft |
| Energy | Handheld, following close, quicker moves |
| Wonder | Pull back or rise to show the place |

### Stage 2. The shot list

- One action per shot: one subject doing one thing, in one place, with one camera move.
  "She comes in, sits down and opens the letter" is three shots, or one shot of the
  letter.
- For a run of clips, write a numbered list with one plain line each: who, what they
  do, the camera.
- Keep the person's own words. Their nouns, their verbs and every line of speech go in
  unchanged. Add camera and light around them. If you change a word, say which and why.
- Read the list back. The person agrees to it before anything is quoted.

### Stage 3. What the model takes

Read `get_details` for the model. It is the whole truth. Add nothing from memory.

- `modes`: from words alone, from a first frame, from a first and a last frame, from
  reference files, or carrying on from a clip. A model has some of these, not all.
- `files`: which inputs there are and how many each takes.
- `fields`: the lengths, shapes and sizes on offer, and whether there is a field for
  sound, for several shots in one clip, or for what to avoid.

Choose the mode by what the shot needs:

| The shot needs | Use |
|---|---|
| An exact opening picture: this face, in this place | A first frame. Make the still first. |
| To end on an exact picture: a reveal, a change | A first and a last frame |
| The same character, with no opening still | Reference files: the character's pictures, and the plate |
| None of these | Words alone. Tell the person the face and the place may not hold. |

- A model takes file ids in `values`, under the field that `files` lists. A recipe
  takes them in `files`, under the blank's name. `how_to_quote` says which.
- If a field's help says how a prompt names a file, use that name exactly, and only for
  a file you attached.
- If an action doesn't fit the lengths on offer, split it into two shots. Don't squeeze
  it.

### Stage 4. Write the shot

Six parts, in this order, in plain sentences:

1. **Subject.** Who or what. With a file: "the woman from the reference picture". Never
   describe what a file already shows.
2. **Action.** One thing with a start and an end, in the present tense, in verbs that
   can be seen: "lifts the cup, drinks, sets it down".
3. **Place.** Where it is, or "the place in the first frame".
4. **Light.** Where it comes from, how hard, how warm. Or "as in the first frame".
5. **Camera.** The frame, the height, one move and its speed.
6. **Sound.** Only when `get_details` shows the model makes sound: the background, one
   or two sounds, and any speech in quotes, with who says it and how.

> [Subject] [action]. [Place.] [Light.] [Camera: frame, height, one move, speed.]
> [Sound.]

For example:

> The woman from the reference picture lifts the lid of the old trunk and looks inside.
> The attic in the first frame. Dusty light from the small window behind her, hard-edged
> and warm. A medium shot at eye level. The camera pushes in slowly towards her face.
> Sound: the creak of the lid, wind outside, no music.

With a first frame, write what changes, not what is there: the movement, the camera,
the sound.

Camera words that models follow:

- **Frame**: wide shot, medium shot, close-up, extreme close-up, over the shoulder.
- **Height**: eye level, low angle, high angle, overhead.
- **Move**: locked-off (still), push in, pull back, pan left or right, tilt up or down,
  tracking alongside, following behind, orbit around, crane up, handheld.
- **Focus**: the background soft, everything sharp, focus shifting from one thing to
  another.
- **Speed**: slow, steady, quick. Say "at real speed" when it must not look slowed
  down.

What not to write:

- No list of things to avoid, unless `get_details` shows a field for it. Then it goes
  in that field, not in the prompt.
- No lens numbers, frame rates or sizes. The fields set those.
- No mood words standing alone, such as "epic" or "cinematic". Say what the camera and
  the light do.
- No second move in one shot, and no character names.
- Speech: only what can be said in the clip's length, word for word, in quotes, one
  speaker a shot.

**Write for the model you run.** Models read a prompt in different ways. `get_details`
says what this one is given and what it makes; write to that, and to nothing else.

- **Point only at what it gets.** Name a file only when it is attached, and by the name
  its field's help gives. A model given words alone has no "reference picture"; one
  given a first frame alone has no "Image 2". With a first frame and no references,
  point at people by where they stand in it: "the man on the left".
- **A first frame: write the change.** The movement, the camera and the sound. Saying
  again what the frame shows invites the model to draw it again, differently.
- **References: one job for each file.** One short line each, in the order sent: what
  to take from it and what to leave. "Image 1: her face and clothes, not the room or its
  light."
- **Sound only where it makes sound.** A field for sound, or what `get_details` says
  about the model, tells you. Write each spoken line once, word for word, in quotes, in
  the language the person asked for, and name that language beside it, with who says it
  and how.
- **Its own layout wins.** Plain sentences, one paragraph a shot, by default. If a
  field's help shows a layout, a way to name files or a way to mark speech, follow it
  exactly. Several shots in one clip only where `fields` has a place for them: then one
  line a shot, in order.
- **Order before the clock.** Write the beats in the order they happen, joined by "then"
  and "as". Times can help a longer clip with several beats; if the test ignores them,
  keep the order and drop the times.
- **Short beats long.** A few sentences that agree with each other do better than a page
  of rules. Say each thing that must hold once, as what should be seen: "exactly two
  people", "the floor stays wet". Keep a "no" line for a failure you have already seen.
  If a field's help gives a limit for the words, stay well under it.
- **Write the cause.** "He leaves through the right edge and the shot holds on the empty
  road", not "the camera loses him".
- **A new model is a new prompt.** Moving a shot to another model, read its
  `get_details` again and rewrite it: other files, other names, perhaps no sound. Never
  send a prompt written for one model to another as it is.

### Stage 5. One test clip, then the rest

- Quote one shot first: the one that tests the hardest thing, be it the face, the
  movement or the speech.
- If the quote's answer carries `adjustments`, tell the person what Oztend set or left
  out before you ask for their yes.
- Show the result and ask one thing: "Is this the look, or shall I change something
  before I make the rest?"
- Then the rest. Each shot is its own quote: read the list back with each price, and
  get a clear yes. A video recipe takes `count` for several results in one quote.
- `start` answers `job_ids`: every job that quote started. Follow them all with
  `check_jobs`.
- Keep the same model, shape, size, reference files, light words and style sentence
  across the batch. One changed setting shows as a jump between shots.
- Shots come back as separate clips. Hand them over in order, numbered as in the list.
  Joining them is the person's to do, in their own editor.
- To carry one shot into the next, give the next shot a first frame: the last frame of
  the shot before it, which `cut_frame` keeps as a picture for nothing, or a still made
  for it (the `scene-plates` guide). To carry on a clip itself, look in `modes` for one
  that continues a clip, and give it what `get_details` asks for, most often that
  clip's `file_id`.

## When something is off

Change the one thing the person pointed at, not the whole prompt. Say what you changed,
and quote again. A changed job is a new quote and a new yes.

| What the person sees | What to change |
|---|---|
| The face drifts during the clip | Start from a still of the character as the first frame. Ask for less head turning. Pick a shorter length from the list. |
| Too much happens, or the action is cut off | One action a shot. Split it, or pick a longer length from the list. |
| Almost nothing moves | Give the action a verb that can be seen and an end point. Add one camera move. |
| The camera ignores the move | One move only, in its own sentence, in a plainer word. Take out anything that argues with it. |
| The camera wanders | Say "locked-off camera, as if on a tripod". |
| The place changes part-way | Start from the plate as the first frame. Say "the place stays as in the first frame". |
| Extra people or limbs | Count them: "exactly two people". Make the action simpler. |
| Captions or lettering appear | Use a what-to-avoid field if `get_details` lists one. If not, ask for a clean picture with no lettering. |
| The speech is wrong or garbled | A shorter line, in quotes, one speaker. If `get_details` says nothing about sound, don't promise speech from that model. |
| Music nobody asked for | Say the sound wanted: "only the room and her footsteps, no music". |
| Shots don't match each other | The same model, settings, files and light words for every shot. Put the style sentence back, word for word. |
| A first and last frame melt into each other oddly | The two pictures are too far apart. Bring them closer, or make it two shots. |
| It looks slowed down | Say "at real speed" and give the action some pace. |
| The clip ignores exact wording | If `fields` has one that rewrites the wording, tell the person, turn it off and quote again. |
| A prompt that worked on one model goes wrong on another | Rewrite it for this one: read its `get_details`, point only at the files it gets, make it shorter. |
| A line is spoken twice, or in the wrong language | Write the line once, in quotes, with its language named beside it. |
| The job is refused for what it shows | Say so plainly. Don't reword it. |
| The clip is right but the person in it is the wrong one | Don't make it again. Swap the person in the finished clip: the `oztend` guide's swap (`tool:character_recast_swap`). |

## Never

- Never make the batch before the person has seen the test clip and agreed.
- Never swap the person's words or lines for your own.
- Never put more than one action or one camera move in a shot.
- Never describe a first frame or a reference in words when the file is sent.
- Never point the words at a file the model was not given.
- Never say from memory what a model takes. `get_details` says, each time.
- Never promise a joined film. The clips come one by one.
- Never direct a real person's face or voice unless they have agreed (the
  `character-lock` guide).
