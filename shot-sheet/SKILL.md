---
name: shot-sheet
description: Use when one generation must hold several shots or one long timed take, such as a short scene with cuts, a fight beat, a product film or a walk-and-talk made in one go on a model whose words take a timed cut list. Covers choosing one generation over several clips, the cut list with times that add up, each maker's way of writing a cut, the opening frame already in action, long shots with a camera path and checkpoints, a short last shot, talk shots timed by their line and kept on the speaker, speech kept whole inside one shot and fitted to its seconds, room to trim, what each shot hands to the next, a worked sheet, the check before the quote, and checking where the cuts landed. Not for one shot (use video-director), clips joined into a film (use short-film), a drama episode (use drama-director), following a run-through or previs clip (use previs-to-prompt), how people act and speak (use acting-director), fights and crowds in detail (use motion-director), or mending a take (use fix-a-take).
metadata:
  version: "1.1.0"
  updated: "2026-12-20"
---

# Shot sheet

Some models take a whole short scene in one generation: several shots with hard cuts at
stated seconds, or one long take that travels through a place. One generation keeps the
faces, the light and the sound the same across every cut, and it is one job. It also fails
as one: a broken second half means the whole thing is made again. A shot sheet is the plan
written so the model keeps the clock.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Each shot inside a
sheet is written as `video-director` says: the pictures, the camera, the light, and each
family's speech, music and lettering lines. This guide adds the clock. Use
`acting-director` for faces and speech, `motion-director` for bodies and fights,
`stop-the-morph` for counts and things that must hold, `effects-director` for effects, and
`scene-staging` for the floor plan and the line. A drama episode or a drama ad, made as long
talking clips, has its own clip shape in `drama-director`; an anime episode has its staging
cards and clip plan in `anime-episode`.

## 1. One generation, or several clips?

| One generation, with a sheet | Several clips (`short-film`) |
|---|---|
| One place, or places joined by a camera move | Many places, or a jump in time |
| The whole scene fits the model's longest length | Longer than that |
| Faces, light and sound must match across the cuts | Each shot needs its own first frame |
| Quick cuts round one moment | A shot needs a model only one page has |
| The person accepts one bigger bet | The person wants to approve shot by shot |

Read the lengths in `get_details`, never from memory. Say the trade before quoting: "One
generation, one price. If the second half goes wrong, it is made again whole."

**Which models take a timed sheet, and how each writes a cut.** These are the forms
Oztend's Movie Studio writes; use the same.

- **Seedance 2.5, Seedance 2.5 Flash**: `Shot 2 | 4-9s: ...`, in whole seconds.
- **Wan 3.0 - Video, Wan 3.0 Prime - Video**: `Shot 2 [4-9s]: ...`, in whole seconds.
- **Veo 3.1**: `[00:04-00:09] ...`, in whole seconds.
- **Gemini Omni Video, Gemini Omni Flash 1.1**: `[4-9s] ...`, in whole seconds.
- **MiniMax H3 - Image to Video, MiniMax H3 - Reference to Video**: `[Shot 1] ...`, then
  `[Shot 2] At 00:04.000, the camera cuts to a close-up of ...`.
- **HappyWan, HappyWan Prime**: plain sentences with the cuts said in words (section 4),
  in whole seconds.
- **Seedance 2.0, 2.0 Fast, 2.0 Mini**: `Shot 2: ...`, in order. Times are not followed;
  only the order is.
- **A page with a Several shots switch** (some Kling, PixVerse and Wan 2.6 pages): turn it
  on and describe the shots in order. The model plans its own cuts; you can't time them.
- **MAGI-2**: no cut form is known. Write timed beats as one take, or test a sheet small.

## 2. The cut list

Plan it in words, read it back, and get a yes before writing the sheet. It costs nothing.

- **One job a shot**: arrive, notice, speak, react, act, land. Each shot holds one event and
  its result. Write each action once, in the shot and the seconds where it is seen.
- **The clock.** Shots start at 0s, follow on with no gap and no overlap, and end at the
  Length you set. Where two things happen at once, write them as one: "while her hand is
  still on the door, she turns her head".
- **Density.** At most two events in any second. More events than seconds is the
  commonest break: split the shot or drop events. Most shots run 2s or more. A lone
  one-second shot can carry a hit; a run of them blurs together.
- **The line sets a talk shot's length**: the line's own seconds (section 4) and a breath
  either side, never padded. Most lines are short, so in a tall, phone drama a talk shot
  runs about 2s (measured on finished episodes, the middle shot with a line runs 1.8s, and
  most shots 1-2.5s); a long line in a slower wide film may need 4-5s. Action shots run
  2-3s. Two shots of a kind, then the turn with the strongest move, then a shot that lets it
  land. In a tall frame, never more than 5s without a close face.
- **Room to trim.** Gestures play slower than written, and cuts slide by half a second or
  more. When the person will cut the take in an editor, give each shot about twice the
  screen time it must fill, between 2s and 4s, put the beats that matter early, and pick
  the in-point from the take, not from the written times.
- **Each cut makes a clear change**: a big jump in size (wide to close), or two of size,
  height, angle and side together. A small change reads as a jump. Sides stay the same in
  frame terms on every cut (`scene-staging` for a deliberate crossing of the line).
- **One camera line a shot**: one move with its own cause in the frame and its own time.
- **What matters goes early.** The first shots get the best camera and composition, and
  the first few seconds carry the hook.
- **A long sheet climbs.** Something new every few seconds, a turn past the middle, the
  peak near the end. If the second half sags in a take, keep the first half word for word
  and rewrite only what follows.
- **The last shot is short**: 5s at most, framed medium or close, with an action. Ending
  on a wide view tends to copy the place picture. When it ends a film or an episode, it
  stops on a face a second or two after the last line, and the cut is hard: no freeze, no
  title, no "To be continued".
- **Slow motion** takes a whole shot of its own, opens at the peak of the movement, and has
  no speech. Speed changes at a cut, or in one sentence: "snaps back to real speed at 6s".
  Never "ramps" or "gradually".

Show the person the list as a small table: shot, seconds, its job, size and camera, how it
ends. They agree to it before anything is quoted. A drama episode planned to the second, and
thirty reaction shots with their seconds, are ready kits in the Academy at
https://oztend.com/academy.

## 3. Long shots and the long take

A shot of 7s or more with nothing travelling goes dead. Give it a locked frame chosen on
purpose, or a camera route with timed checkpoints, and spread the beats over all of it.

- **The path**: where the camera starts, its route, where it is beside the person (ahead,
  beside, behind, falling back), where it ends. "By 5s it is level with the counter; at
  8s it stops at her shoulder."
- It never passes through walls or crowds. People along the route turn to look at the lens
  unless their facing is written.
- The safest live move is a short walk in, just a few steps. A long fast
  travel without checkpoints comes out as one smooth glide, and the life goes.

**One continuous take**, the whole generation as one travelling shot:

1. The layout first: who and what is where, how far apart, which way things move, what is
   behind the camera.
2. The camera's path through it, with checkpoints.
3. The beats along the path, each starting where the last one ended, with time for the
   camera to get there.
4. Say it is one take. Use the family's one-take line (`video-director`); where the family
   has none, write "one continuous take in real time, with no cuts".
5. End on action, the camera still moving.

## 4. Write the sheet

In this order. The place, the light and the look are written once; the shots carry only
action, framing and what changes.

1. **The time map**: "A 15s scene in 3 shots, with hard cuts at 6s and 11s." For a long
   take: "One continuous take in real time, with no cuts."
2. **The pictures**, each named with its job, then the likeness line (`video-director`).
   For a sheet of several views of one character: "The views in Image 1 are one person;
   take only the person from it."
3. **The look**, in one line.
4. **The place, once**: the layout in frame terms, what is behind the camera, the light as
   a place and what it does.
5. **The first frame**: each person at their mark, the action already under way.
6. **The shots**, each in its family's form. Inside each: everyone present, each with their
   picture name (one left unnamed tends to vanish); one camera line; timed beats in whole
   seconds; any line inside its beat; the light only if it changes; how the shot ends.
7. **Sound**: real sources in the order they happen, then the music and lettering lines.
   A clip carries no music: one score, a cue for each scene, goes over the joined film
   (`short-film`).
8. **What stays true**: the counts, the sides, who holds what, the shot lengths in order,
   in the same words used above. Two or three lines, nothing new.

**Across a cut.** Hand the state over once, at the start of the next shot: where each
person is now, what is in whose hand, what got wet or broke, the light. A cut changes the
camera, never the facts. Nobody appears where the last shot didn't take them, and a line
is never started again.

**Speech in a sheet.** The safest sheet keeps speech for a generation of its own. When a
line must sit in a sheet:

- It lives whole inside one shot, never across a cut, with a breath before it and a living
  moment after.
- The shot gives it room, by `acting-director`'s count: a line takes its words ÷ 3 in
  seconds, plus 0.3 s, never faster than 3.5 words a second; a heavy line half as long
  again. The last line ends 2s before the generation does. A clip of ten seconds holds
  about 18 words.
- On a model that makes the voice and the lips together, the line stays on its speaker: the
  lips must be seen. A listener gets a cut of half a second to a second only for a reaction
  the scene needs (`scene-staging`).
- Two speakers at most in the whole generation. `acting-director` has the rest.
- Give the line its seconds. Never pin a movement to a word in quotes: it brings captions in.
- Each line once, word for word, in the family's form.

**HappyWan, in plain sentences.** No cut form is published for it, so the cuts go in
words, with the time map first and the lengths repeated last:

> A 15s scene in three shots, with hard cuts at 6s and 11s. Image 1 shows the tailor ...
> From 0s to 6s, a medium shot at her chest height ... At 6s, a hard cut to a wide view
> from low by the shelves ... At 11s, a hard cut to a close-up of the tailor ... The three
> shots run 6s, 5s and 4s. No music. No on-screen text, no subtitles, no logos.

## 5. A worked sheet

The person: "My tailor is finishing a wedding dress when her nephew runs in to say the
bride is early. Fifteen seconds, warm, no music." Seedance 2.5, three pictures sent.

```
A 15s scene in 3 shots, with hard cuts at 6s and 11s.
Image 1 is the tailor. Image 2 is the boy. Image 3 is the shop. Keep the exact likeness of
every person, place and object in the pictures.
Warm natural colour, fine grain, dust in the air where the sun falls.
The shop from Image 3, seen along its length: its cutting table at the left of the frame,
its open doorway to the market at the right, shelves of folded cloth behind the camera.
Late sun comes in low from past the frame's right edge and lays a long bright
stripe across the floor. Faces turned toward the doorway are lit on the far side; the near
cheek is in soft shade, lifted by light off the white cloth.
First frame: the tailor from Image 1 is already drawing a long thread through the hem of a
white dress on the table, her head a little left of centre.
Shot 1 | 0-6s: Medium shot at her chest height, the table edge soft along the bottom of the
frame. Each time the thread draws tight, the camera takes a small step toward her hands;
it is still moving at the cut. 0-3s: she pulls the thread through and bites it off. 3-6s:
running feet outside; her eyes rise past the frame's right edge, toward the doorway.
Shot 2 | 6-11s: Wide view from low by the shelves: the tailor from Image 1 at her table on
the left, the doorway bright on the right. 6-7s: the boy from Image 2 runs in through the
doorway into the stripe of sun and skids to a stop, the sun rimming his hair; the camera
turns with him as he runs and stops when he stops. 7-9s: the boy (out of breath) says in
English {Aunty, she's here!} 9-11s: he bends, hands on his knees, breathing hard, eyes on
the tailor; she is still at her table, the dress in her hands.
Shot 3 | 11-15s: Close-up of the tailor from Image 1 at her eye height, her head a little
left of centre, turned toward the doorway. 11-13s: she smooths the dress once with
both palms and breathes out. 13-15s: a smile starts at one corner of her mouth, her eyes
still past the right edge of the frame; on her out-breath the camera moves a hand's width
closer, still moving at the end.
Sound: the snip of the thread, market voices through the doorway, running feet on
concrete, his hard breathing. No BGM; generate only environmental sounds and action
sounds. Avoid generating any text or subtitles.
Exactly two people: the tailor from Image 1 at the table on the left, the boy from Image 2
by the doorway on the right. The shots run 6s, 5s and 4s.
```

What it shows: the clock said three times and agreeing; the first frame moving; every
camera move with a cause; the line whole inside shot 2 with a breath either side; each cut
changing size and height; the place and the sun said once, with every person named by
their picture in every shot; the last shot short, close and alive.

## 6. Check the sheet before the quote

- The time map, the shot headers and the closing line agree: the total, the cuts, the
  lengths.
- Times begin at 0s, run on without gaps or overlaps, and finish at the Length set. Whole seconds.
  Every beat sits inside its shot.
- Most shots 2s or more, never a run of one-second shots; never more than two events in a
  second.
- Every shot of 7s or more has a path with checkpoints, or a locked frame chosen on purpose.
- The last shot is short, medium or close, with an action.
- Each cut makes a clear change (a big jump in size, or two of size, height, angle and
  side); the sides never flip.
- Everyone present is named in every shot they are in, with their picture name.
- The state is handed over at each cut; nothing appears where it wasn't taken.
- No line crosses a cut; each line fits its seconds and plays on its speaker; a talk shot
  is its line and a breath either side, never padded; two speakers at most.
- The place, the light and the look are written once, not again in every shot.
- Every shot ends alive, the camera still moving at the cut, unless a locked frame was
  chosen.
- Each shot passes the `video-director` check for its words.
- Length: most sheets fit in a few thousand characters. Length comes from story, space and
  shots, never from piles of rules. If Oztend says the words are too long, cut repeats
  first, then the place said twice, then words a picture already carries.

## 7. Test it, then read the take

- One sheet is one bet, so test it the cheapest way `get_details` offers without changing
  the clock: on Seedance 2.5, Draft first, then Draft to finish that same take; elsewhere a
  smaller Size from its list. A shorter Length breaks the clock, so it is no test.
- Quote it, say the price and what kind of test it is, and wait for the yes.
- When it is back, `check_clip` it for free. `cuts_at_seconds` against your cut times;
  `longest_shot_seconds` against your longest shot; `has_sound`. A cut between two
  similar frames can be missed, so look before you blame the sheet.
- `cut_frame` at the middle of each shot (free) to see every shot.
- Name each fault by its shot and its second. One change a run, with everything else kept
  word for word; `fix-a-take` has the mending. If one shot keeps failing, take it out of
  the sheet and make it as its own clip (`video-director`), then join with `short-film`.
- To go on from a sheet, `cut_frame` its last frame and open the next generation on it.
  The next sheet's first frame says in words the state this one ended in.
- On the Oztend website, Movie Studio's Edit step can move where a clip starts; cutting
  inside a take is for the person's own editor.

## 8. Never

- Never quote a sheet before the person has agreed the cut list.
- Never let a cut fall inside a spoken line.
- Never write times that don't add up to the Length set.
- Never squeeze in more events than the seconds hold. Split the shot, or make two
  generations.
- Never describe a picture in words, name camera gear or lens figures, or use real people,
  brands or living artists' styles.
- Never promise the cuts land exactly. `check_clip` says where they landed.
