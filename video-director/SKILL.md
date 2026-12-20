---
name: video-director
description: Use when the person wants one clip directed with care, or a run of single-shot clips. Covers routing the job to a recipe, a model or another guide, what the viewer should discover, writing the shot in blocks for the model being run, camera language that models follow (one move with a cause and a time, sizes, heights, angles, the sides of the line), light written as a place and what it does, words that get drawn by mistake, the check before any quote, one test clip before the rest, and fresh ideas that really differ. Not for one generation holding several timed shots (use shot-sheet), how people act and speak (use acting-director), bodies in action, fights or crowds (use motion-director), keeping things the same inside a clip (use stop-the-morph), effects and transformations (use effects-director), clips joined into a film (use short-film), a drama episode (use drama-director), a run-through or previs to follow (use previs-to-prompt), or a clip that came out wrong (use fix-a-take).
metadata:
  version: "2.1.0"
  updated: "2026-12-20"
---

# Video director

A clip works when one event happens in it, with its consequence, and the camera stands
where it does for a reason. This guide routes the job, writes one shot for the model being
run, checks it before any price, and tests one clip before making more.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step is its
own quote and its own yes.

This guide owns one shot. Use the others by name for their parts: `shot-sheet` (several
timed shots in one generation), `acting-director` (faces, eyes, speech), `motion-director`
(bodies, fights, crowds), `stop-the-morph` (what must stay the same), `effects-director`
(effects), `scene-staging` (the floor plan and the line across cuts), `short-film` (clips
joined into a film), `fix-a-take` (mending a clip).

## Before you start

- `find` with the person's own words first. A video recipe carries its own direction; if
  one fits, use it. Direct with a model when none fits or the person wants control.
- You must know three things. Ask one at a time, only for what is missing.
  - **What happens**, in their words.
  - **Who is in it, and where.** Are there pictures: a character's reference, a plate of
    the place, a first frame? Check `get_my_context` and ask. If not, offer to make them
    first (`character-lock`, `scene-plates`). Words alone hold a face least well.
  - **What it is for**: the screen it plays on, and whether it needs sound or speech.
- Sort the person's fixed choices (who, the events, the lines, a named angle, how long it runs)
  from the ones left to you. If it can't work as asked (more events than seconds, a far
  view in a tiny room), hold on to the intent and alter the free choice that matters least. If a
  fixed choice has to change, tell them in one line and give the reason. Never alter it silently.
- Say your defaults, don't ask: eye level, the place's own light, the model's default
  length. For the camera, never just take the plainest. Offer a choice in one line, with a
  default: close and handheld, walking with them; a locked frame; or travelling beside them.
- Each prompt stands alone. The model has seen nothing before it: no "as before", no scene
  numbers, no one who is not in this shot.

## Stage 1. Route the job

| The job | Where it goes |
|---|---|
| One event in one place, one camera move | This guide, from Stage 2 |
| A short scene of several shots, or a long travelling take, made in one go | `shot-sheet` |
| A story in several clips, joined | `short-film`, which uses this guide for each clip |
| A drama episode or a drama ad, people talking | `drama-director` |
| An anime scene or episode in one drawn look | `anime-episode` |
| A cover or poster from a finished film's own frames | `film-cover` |
| A run-through, sketch or previs clip to follow | `previs-to-prompt` |
| A clip that came out wrong | `fix-a-take` |
| The right clip with the wrong person in it | The swap in the `oztend` guide |

Then the model. Read `get_details`: it is the whole truth. Add nothing from memory.
`modes` says how it starts (words alone, a first frame, a first and a last frame,
reference files, carrying on from a clip), `files` what it takes and how many, `fields`
its lengths, shapes, sizes and boxes.

| The shot needs | Look for |
|---|---|
| An exact opening picture: this face, this place | First frame. Make the still first |
| To end on an exact picture: a reveal, a change | First frame and Last frame |
| The same character, no opening still | References: their pictures and the plate |
| Speech or sound | Add sound, or a model `get_details` says makes sound |
| A cheap look before the full price | Draft first, then Draft to finish that same take |
| The same take again with one change | Repeat number: keep the number, change one line |
| Your words used as written | Improve my wording or Prompt expansion mode turned off |
| None of these | Words alone. Say the face and the place may not hold |

- A model takes file ids in `values`, under the field `files` lists; a recipe takes them in
  `files`, under the blank's name. `how_to_quote` says which.
- An action too long for the lengths on offer is two shots. Don't squeeze it.
- A new model is a new prompt. Read its `get_details` and rewrite for it.

## Stage 2. What the viewer discovers

One sentence before any camera word: "The viewer starts knowing ___ and finds out ___ when
the camera ___." Then: whose moment is it? Choose the frame by what it shows and hides,
not by a fixed meaning.

| Frame | Shows | Hides |
|---|---|---|
| Wide, the whole place | Who is where, how big it is | Faces; small acting is lost |
| Medium, from the waist | Hands and face together | Feet, and what is beside them |
| Close-up | Eyes, breath, a swallow | Where they are |
| A detail | The thing that matters | The action around it |
| Low, looking up | Weight, height, legs that carry it | The ground ahead |
| High, looking down | A pattern, a path, a crowd | Faces |
| Moving with them | Being there, energy | A calm, full read of a face |
| Locked frame | Stillness, a face read in full | Energy |

## Stage 3. Write the shot

Plain sentences in this order, one to three each. Skip a block the shot doesn't need.

1. **The take.** For a family that cuts on its own, its one-take line first (table below).
2. **The pictures.** Each by its name, in the order sent, with its one job, then the
   likeness line: "Image 1 shows the fisherman. Image 2 shows the beach. Keep the exact
   likeness of every person, place and object in the pictures." Never describe what a
   picture shows. Words carry only what changes or what no picture holds: what is in a
   hand, wet or dry, how many.
3. **The look.** One line: colour, grain, medium. The same line in every clip of a set.
4. **The camera.** Size, height, side, one move with its cause and its time.
5. **The place and its light.** Where, where the light comes from, what it does.
6. **Who.** Each person by one fixed label (the fisherman, the boy), tied to their picture
   the first time. Where the head sits in the frame, what is in the hands, where they look.
   A given name belongs in speech, not in what the camera sees.
7. **What happens.** The first frame already in action, then the event and its
   consequence in the order seen, with times where the model follows them.
8. **Speech.** In the family's form below. `acting-director` says how many words fit. On a
   model that makes the voice and the lips together, keep the line on its speaker.
9. **Sound.** Two or three real sources tied to what is seen, then the music line. A clip
   carries no music: one score, a cue for each scene, goes over the joined film.
10. **What stays true.** The counts and the sides, in the same words used above. Nothing
    new.

> Image 1 shows the fisherman. Image 2 shows the beach. Keep the exact likeness of every
> person, place and object in the pictures. Natural colour, fine grain. A medium shot from
> the sea side at his chest height; each time the rope comes in, the camera takes one step
> back up the beach, and it is still moving at the end. Low morning sun from past
> the frame's right edge lights the far side of his face; the near cheek is in soft
> shade, lifted by light off the wet sand. The fisherman from Image 1, his head a little left
> of centre, is already leaning back on the rope with both hands, the net breaking
> the surface behind him. He hauls twice, then his eyes go past the right edge of the frame
> at a shout up the beach. Sound: the rope creaking, small waves, gulls far off. No music.
> No on-screen text, no subtitles, no logos. Exactly one person, the fisherman, on the left.

**Each family's own words.** Movie Studio writes these for every model; write the same.
A field's help, where it shows a layout, wins.

| Family | A spoken line | Music line | Lettering line | One take |
|---|---|---|---|---|
| Seedance 2.5, 2.5 Flash, 2.0 | `The tailor says in English {Line}` | No BGM; generate only environmental sounds and action sounds. | Avoid generating any text or subtitles. | |
| Wan 3.0 - Video, Wan 3.0 Prime - Video | `The tailor says in English: "Line"` | No BGM, generate only ambient and action sounds. | Last: Negative prompt list: No subtitles, No watermark, No on-screen text. | Generate single shot. |
| HappyWan, HappyWan Prime | as Wan | No music. | No on-screen text, no subtitles, no logos. | |
| MAGI-2 | as Wan, with a short delivery note | Only the voices and the sounds of the scene are heard. | Leave it unsaid | |
| MiniMax H3 | as Wan | Last: Non-diegetic music: N/A | as HappyWan | One continuous take, no cuts. |
| Veo 3.1, Gemini Omni Video, Gemini Omni Flash 1.1 | `The tailor says in English, quietly: Line` (no quotation marks) | No music. | Leave it unsaid | Gemini Omni Video and Flash 1.1: In a single continuous shot. |
| Kling | `The tailor (calm tone, English): "Line"` | No music. | as HappyWan | |

- Pictures go by upload order as Image 1, Image 2; HappyWan writes "Image 1 shows",
  MiniMax H3 and Kling 4.0 Flash "@Image 1". Seedance 2.0 follows beats in order joined by
  first and then, not times.
- With a first frame, write the change (the movement, the camera, the sound), not what
  the frame already shows. With a first frame and no references, point at people by where
  they stand in it: "the man on the left".

## Camera language

**One move, with a cause and a time.** One camera line a shot: what in the frame starts
the move, how far it goes, over which seconds, and where it lands. "As she stands, the
camera rises with her to her eye height and stops on her face." Or a locked frame, said as
a result: "A locked frame: the four edges stay fixed; only the people and the water move."

- Name a move, then say what the camera does: "a push in: the camera moves toward her face
  across the whole shot". Big moves (a circle round someone, a rise over a wall, a long
  travel) need most of the shot; squeezed into a moment they jerk.
- A live camera goes where the person goes and repeats her movement: she straightens, it
  rises. If the camera just rocks on the spot, the shot feels flat.
- Handheld is a body carrying the camera: how it is held, what the body does with a count
  and a time (four steps in three seconds), what each step does to the frame (a small dip),
  what happens at the stop (it overshoots a little and comes back). If a camera person
  appears in the picture, make "the frame" the subject of those sentences.
- The end stays alive: the camera still moving at the cut, people breathing, listening,
  glancing. A settled end only when the clip will be cut straight into the next one, and
  you say so.

| Don't write | Because | Write |
|---|---|---|
| slowly, gently, barely, settles, holds, eases, creeps | The camera goes dead | One move with a cause and a time, or a locked frame |
| tripod, drone, crane, dolly, rig, any camera or lens name | The gear can appear | What the frame does: rises, travels beside her, stays fixed |
| lens numbers | Ignored or drawn | The look, as in the table below |
| shaky, jittery, documentary-style | A shake filter | The body that moves the frame |
| cinematic, epic, dramatic | A glossy stock look | What the camera and the light do |
| keeps her in the middle | Reads as machine-made | Where her head sits, left or right of the middle |
| pan left, track right | Left and right get swapped | A step toward her, away from her, after the boy |

**Size, height, angle, view.**

- Size by the body: "from the knees up", "her face and one shoulder". Height on a body or
  a thing: "at her chest height", "a palm's width above the table top".
- A three-quarter view of the face by default; profile or over a shoulder when it serves.
  Square to the lens only when the person asks. Turned toward frame-right, her right
  shoulder is nearest the lens; keep every sentence agreeing with that.
- The view, without lens words. Width comes from distance, so check the place can hold it:

| You want | Write |
|---|---|
| A big, open feel; near things loom | A wide view from close in: the table edge looms, the far wall small and far |
| Things as the eye sees them | A natural view from a few steps away |
| Layers pressed together | A long view from far off: the street pressed up close behind her, soft |

**Sides and the line.**

- Say who is frame-left and frame-right, and keep it the same in every sentence.
- A line runs between two people, or between a person and what they face. The camera keeps
  to one side of it. A camera on the other side flips which way things travel on screen;
  never write that the person turned when only the camera moved.
- Every person looks somewhere, in frame terms: "her eyes go past the right edge of the
  frame, at head height". A target in the shot is named; one out of shot is a direction,
  since naming it may draw it. With no gaze written, people look into the lens.
- Keep the main thing off the middle. A centred, straight-on frame reads as machine-made,
  unless a symmetric frame is the point.
- Depth: one soft near layer that belongs to the place (a door frame, a shoulder, cloth on
  a table), or a focus that moves from a thing to a face on a cue at a stated second. One
  depth device a shot, not both.

## Light

- A source out of the frame is a place beyond an edge or corner, plus what it does: "from
  beyond the top right corner; it slants down across the table". Name it as a glowing thing
  and a lamp or a disc may appear.
- The shadow side: the main light beyond the person, the camera on the far side of it. The
  face turns toward the light; the near cheek is in soft shade, filled by light off
  something in the place (a white wall, wet sand, a tablecloth). With two people, the light
  sits beyond the line between them and every camera stays on this side.
- A big near window gives soft shadow edges; a small bare source gives hard ones.
- Light belongs to the world: a thing glows only if it is a light. A light that changes
  gets its second and its effect: "at 5s the door opens; a cold stripe crosses her face".
- One light direction and one wind a shot.

## Words that get drawn

The model draws what is named. Read every sentence for these:

- A "no" names the thing: "no dog" can bring a dog. Write what is there and count it:
  "exactly two people". Keep the family's music and lettering lines, and the What to avoid
  field where the page has one.
- A comparison brings the second thing: "like a statue", "as if on a stage". Say the shape,
  the size, the way it moves.
- A printable name gets printed: call it "the SPICE tin" and the word may appear on it. Say
  its size, material and place instead.
- A body verb on a thing lands on the person beside it. Give things the verbs of things.
- A detail in a general sentence spreads to everyone and every second. Put it where and
  when it is seen.
- Moving away from a word keeps the word: "nearly side-on" gives side-on. Say what the
  view shows instead.
- No real people, celebrities, brands, films or living artists' styles; no "in the style
  of".

## Stage 4. Check before any quote

Read it as the model will, and tick each line:

- The first frame is full and already moving. An empty opening only if asked.
- One event and its consequence; no more events than seconds.
- Every person has a place in the frame, a gaze, and what is in their hands.
- One camera move with a cause, a time and a landing, or a locked frame. No rest or gear
  words.
- The light is a place and what it does.
- Each picture is named where its person or thing appears; nothing a picture shows is put
  into words; no picture is named that wasn't sent.
- Speech in the family's form and fitted to the count; a talk shot is its line and a breath
  either side, about 2s in a phone drama, never padded; the music line; the lettering line.
- No "no" that names something visible, no comparison, no real name.
- No two lines argue: still and walking, locked and travelling, one thing in two hands with
  no hand-over, a picture told to set a face and to be ignored.
- The end is alive, or settled only for a straight cut into the next clip.
- Length: a single shot rarely needs more than a few short paragraphs. If Oztend says the
  words are too long, cut repeats first, then the place said twice, then words a
  picture already carries. Never cut the event, the pictures' names, the speech, the counts
  or the sides.

## Stage 5. One test clip, then the rest

- Quote one shot first: the one that tests the hardest thing, be it the face, the movement
  or the speech. If the quote carries `adjustments` or `notes`, say them with the price.
- When it is done, `check_clip` it for free: `cuts_at_seconds` where one take was wanted,
  `barely_moves`, `has_sound`, `starts_on_a_blank_frame`. Tell the person what it found.
- Show the result and ask one thing: "Is this the look, or shall I change something before
  I make the rest?" If it is off, use `fix-a-take`.
- Then the rest, each its own quote and yes. Keep the model, shape, size, pictures, look
  line and light words the same across the set; one changed setting shows as a jump.
- To carry one shot into the next, `cut_frame` the last frame (free) and open the next on
  it, or on a still made for it (`scene-plates`). To join clips into one film, use
  `short-film`.
- Gestures play slower than written and timings slide by half a second or more. When the
  clip will be cut in an editor, give the action about twice the screen time it must fill
  and pick the in-point from the take.

## Fresh ideas

A new idea is not the same shot with new adjectives. Eight things can change: who stands
where, the camera's plan, how the place is used, the entrance, whose point of view, the
time and weather, the pace, the scale. Offer three ideas, each changing at least three of
the eight, each with a short title, one line of pitch, then the shot; end with your pick
and why. Carry every correction so far into every idea. "Love it, but..." changes only the
"but". Never bring back an idea already shown; "the same, a bit different" is not fresh.

## Never

- Never quote the batch before the person has seen the test clip and agreed.
- Never swap the person's words or lines for your own without saying which and why.
- Never put more than one event or one camera move in a shot.
- Never describe a first frame or a reference picture in words when the file is sent.
- Never point the words at a file the model was not given.
- Never name camera gear, lens figures, real people, brands or living artists.
- Never say from memory what a model takes. `get_details` says, each time.
- Never reword a refused job to get past the refusal.
- Never direct a real person's face or voice without their consent (`character-lock`).
