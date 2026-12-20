---
name: property-film-director
description: Use when the person wants a walkthrough film of a home, a flat, an office or a shop made on their Oztend account, for a sale, a rental, a short-let or an off-plan launch, from their own photos or from a floor plan. Covers the honest-listing rules said first, the few questions, the two routes, reading the plan, the rooms in walking order, the three pictures each room needs, the host's script written and timed before any clip, the voice, one room per clip with close-ups between rooms, the checks before each sharp version, joining the film with the voice under it, the labels and handing over. Not for redesigning one room from a photo (use interior-concept-director), a single clip of any kind (use video-director), a film that tells a story (use short-film), or one listing photo changed by hand (use oztend).
metadata:
  version: "1.0.0"
  updated: "2026-12-20"
---

# Property film director

A property film is a promise. One day the viewer walks into that home, and everything the film
showed has to be there, at the size it looked. This guide makes walkthrough films that keep the
promise: calm room walks, close-ups between them, a warm host's voice, and a label wherever a
picture isn't a plain photo. It works in five stops, and nothing is paid for until the person
has agreed the stop before.

| stop | what the person agrees | what it costs |
|---|---|---|
| 1. The plan | the route, the rooms in order, the length, the shape, the voice | nothing |
| 2. The pictures | three checked pictures for each room | each picture quoted |
| 3. The script and the voice | every line, timed to its room, then voiced | the voice quoted |
| 4. The clips | one walk per room and its close-up, checked as drafts | each clip quoted |
| 5. The film | the order, joined with the voice under it | free |

The `oztend` guide's rules hold here: the money rule, files, refusals, jobs and results. If it
isn't loaded, read it with `get_guide`, topic `oztend`. Other guides own the parts around this
one:

- `interior-concept-director`: one room redesigned from a photo, in three directions.
- `scene-plates`: views of one place that agree with each other.
- `video-director`: the words for one clip. `fix-a-take`: a clip that came out wrong.
- `short-film`: joining clips into a film.

## 1. The honest-listing rules

Say these in one short message before anything is made, and hold to them at every stop.

- **The one-line test.** Would the buyer or guest find this, or not find this fault, on the day
  they walk in? A change that fails the test stays out of the film.
- **What may change:** loose things that leave with the owner (clutter, dishes, laundry, cables,
  bags, family photos); dark corners lifted to how the eye sees them; a tilted photo
  straightened; an empty room furnished, with a label; a renovation idea shown beside the real
  photo, with a label.
- **What never changes:** walls, windows, doors, floors, ceilings, fixed kitchens and wardrobes,
  tiles, sockets, burglar bars, louvres, fans, air conditioners, water heaters, the view, and
  any damage (a crack, a damp patch, a stain).
- **True sizes.** No extra-wide views, no small furniture to make a room look bigger, and no
  room, window, balcony or stair the home doesn't have.
- **A short-let shows what the guest gets.** Tidy it; never stage it.
- **A home not built yet says so,** in the film's first line and its last, and on the pictures.
- **Sizes** come from the plan or a tape measure, said exactly, never rounded up. Not measured:
  no number at all.
- **The area:** the district, never the street or the house number. Places, never people: no
  "perfect for families", nothing about who lives nearby. No claims about safety or crime. No
  price unless the client gave it, and then only in the caption.
- **Faces and voices:** a real person's only with their clear yes.

The labels, in the caption or on the picture: "Virtually staged"; "Renovation idea, not the
current condition"; "Artist's impression; finishes may differ"; "Sky edited".

## 2. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things, say
  so; the plan and the script are still free to work out together.
- What Oztend doesn't do here: measure a home, draw plans a builder can use, lay a voice and
  music together under one film, fade, lay one clip over another, add titles or a small floor
  plan in the corner, or post anything. Say so at stop 1. The person's phone video editor does
  those.

## 3. Ask little

Ask in one message, each question with the default you will use. No answer means wait; it is
never a yes.

1. **The property and what the film is for:** a sale, a rental, a short-let, an off-plan launch,
   a builder's show flat. Default: a rental of a built home.
2. **What they have:** photos, a floor plan, measured sizes, the district, the client's own
   script or recording. Default: photos, if they have them.
3. **Length and shape.** Default: about a minute, wide. Upright for a status or a reel.
4. **The voice:** one from Oztend's list, the person's own saved voice from `get_my_context`, or
   none; and the language it is spoken in. Default: a warm voice, in English.

## 4. Stop 1, the plan

**The route.**

| route | for | the pictures come from | the label |
|---|---|---|---|
| A, from photos | a built home | the person's own photos, tidied | none for a tidy; "Virtually staged" if any room was staged |
| B, from a plan | a home not built yet, or a redesign | room pictures made from the plan and one look | "Artist's impression; finishes may differ" |

If the person can film a steady walk on site, say so: a real walk is always the most honest, and
their own phone clips join like any other.

**Read the plan** (route B, or route A when there is one). Find the scale from a scale bar or
the labelled sizes, never from the printed ratio, which a screenshot changes. Scale each
direction on its own: brochure plans are often stretched. With nothing labelled, scale from
standard pieces (an inside door, a bed, the depth of a kitchen worktop). Each room's area,
worked out, should come within a few per cent of its label; when one doesn't, ask. Count the
doors, windows, openings and stairs room by room: those counts check every picture later. State
every assumption in one line the person can correct, such as the ceiling height or which door is
the entrance.

**The rooms in walking order.** Number them from the entrance and never change the numbers, so
every later message agrees: the arrival, the hall, the living room, dining, kitchen, bedrooms,
bathrooms, a balcony straight after the room it opens from, then staff quarters, the yard and
parking, shown plainly if they are part of what's sold. Name each room by its label, then a
fixture, then its place: "the bedroom with the en-suite, the larger one". For each, note its
size if measured, its doors and windows, the main piece a person could walk round, and one
close-up subject.

**Length.** A room walk of about ten seconds and its close-up of about four set the length.
Under a minute: the rooms only. One to two minutes: a one-line welcome and goodbye. Over two: an
open over the best close-ups, a welcome, the rooms, and an outro. Read what `join_clips` takes;
a bigger home makes two films, or gives two small rooms one clip.

Show the plan in one message: the route, the rooms in order with their sizes, the length, the
shape, the voice, and what Oztend can't do. Changes are free.

## 5. Stop 2, the pictures

Each room needs three pictures, all one shape and in one light:

- **Doorway:** standing in the room's doorway, looking in. It opens the walk.
- **Middle:** a few steps in, turned toward the main feature. One to three of these.
- **Best view:** the far side or a corner, looking across. It ends the walk.

**Route A.** Give the person this shot list: daylight and every lamp on; the phone at chest
height and level; its normal view, never the extra-wide one; every door and window in full;
nothing private and nobody in shot. Add the photos as the `oztend` guide's Files section says.
Tidy each with an editing tool from `find` (kind `tool`) that changes a picture as described, or
a picture model whose `get_details` shows `takes_files`, the photo first.

- **Keep lines name, count and place; they never describe.** "The two windows on the left wall
  with their bars; the door in the far wall, shut." The photo carries the colours and finishes.
  Words that describe them pull the picture away from the photo.
- Take away only named loose things, each with where it lies, and say the surface under it
  carries on clean. Damage is never clutter.
- Lift only the named dark areas. Bright, brighter, relight and clean white raise the whole
  picture and burn white walls flat.
- Staging an empty room: the room keeps its own surfaces; every piece at its true size, clear of
  doors and windows; a sheer and open drapes at every window; lamps on; labelled. Never for a
  short-let.

**Route B.** One look for the whole home: one floor through the dry rooms, one door style, one
window dressing. Two rooms of one kind get a difference line (the headboard or the wall behind
the bed, the colour of the textiles, the lamp, one accent) so they never come back as copies.
Write each main piece in one line and use that line word for word in every prompt that shows it.
To work out a room's look in three directions with the person, hand that room to
`interior-concept-director`.

- Make each room's own picture first, starting with the fullest room: it sets the look the
  others follow. Give its true size, and its doors and windows by side.
- Then the room's three views, each from that room picture, never from another view: say where
  the view stands and which side each big piece is on now.

**Quote** a room's pictures, tell the person what each one is with its price, and start only
those they say yes to.

**Check every picture** beside its photo or its room picture, yourself first if this app lets
you see pictures:

1. Doors, windows, columns and steps: the same number, in the same places.
2. Bars, louvres, fans, air conditioners, water heaters and sockets: all still there.
3. The frame: the same crop. Wider, or a ceiling that wasn't there, has failed.
4. Sizes: seats at knee height, tables at hip height, a double bed under two door-widths.
5. Nothing the home lacks, no lettering, and any TV switched off and black.
6. Route B: the same pieces, in the same numbers, in all three views of a room.

A wrong wall found now costs one picture. Found after the clips, it costs every clip that shows
it. Show every picture at stop 2, and fix them before any clip is quoted.

## 6. Stop 3, the script and the voice

Write the script before any clip: the voice sets how long each room's clip runs.

- **The host is a warm friend showing you round,** not an agent selling. Present tense, short
  sentences, everyday words.
- **Every room opens with a place word:** "Through here", "On your left", "Up the stairs". A
  listener with their eyes shut still knows where they are.
- **A room in four beats:** the place word and the room's name; its size in words, exactly, when
  it was measured; two or three things the clip shows, then a reaction or a reason; one short
  line for its close-up.
- **Name only what's on screen.** What the film can't show (backup power, water, internet, a
  service charge) goes in the caption, as facts the owner stands behind.
- A different reaction in every room. One favourite room, with its reason. One fair note about
  something on screen, said with a smile. Each material word once in the film.
- **Never:** stunning, breathtaking, nestled, boasts, dream home, luxury, exclusive, spacious,
  cosy, must-see, safe, secure, perfect for families; and never figures as the first line.
- **Pace:** one count for every voice: a line takes its words divided by 3 in seconds, plus
  0.3 s, never faster than 3.5 words a second. With its pauses, a relaxed host comes to about
  2.4 words a second overall, a calm one about two. A voice made first sets the clock. A room's
  clip runs its words at that pace plus a second and a half. Never speed a clip up to fit: cut words.
  No silence longer than about two and a half seconds.
- **The client's own script or recording** is used as it is: never rewritten, shortened or
  reordered.

Lay the script out as a table for the person to approve: room, seconds, the words, what the clip
shows then, the close-up. Everything a line names must be on screen while it is said.

**The voice.** `find` the studio step that reads words aloud. Offer voices by their
`choice_names`, or the person's saved voice. Use delivery tags only on a model whose
`get_details` says it reads them; otherwise take them out. Quote the first room on its own and,
on the yes, voice it: the person listens for a misread place name or a dropped word. Then quote
the whole script as one file, so the voice and the pace stay the same. A new voice from a
recording starts on Oztend (`ask_to_save`, kind `voice`), and only with that voice's owner's
yes. Note each room's start and end in the voice: they set the clips' lengths.

## 7. Stop 4, the clips

**One room, one clip.** Video models melt one room into the next where a clip crosses a doorway.
So each walk starts on its doorway picture, goes in and round, and ends on its best view; a
close-up sits between two rooms and hides the jump while the voice's place word carries the
viewer across. An open-plan floor is one longer walk with more middle pictures. Where two walks
must meet with no close-up, both use the same approved still, never a frame cut from the first
clip: frames chained from clip to clip drift.

**The model.** `find` with `kind` `model` and `makes` `video`, and read the modes in
`get_details`:

- a mode with middle frames passes through every picture in order: the smoothest walk;
- a first-and-last-frame mode walks between two pictures: small rooms and short moves;
- a long-take model with a first and a last frame: an open-plan floor in one breath, where the
  first and last pictures show the same things.

Make every clip with sound off and as long as its line, a draft first where the model offers
one. Quote each room's walk and close-up, and start only on the yes.

**The walk in words.** Plain words, no figures, no gear:

- "the view", never "camera", "lens" or "gimbal": those can draw one into the room;
- standing eye height, an unhurried walking pace, slower in a small room, easing in at the start
  and out at the end;
- slow turns, a quarter turn over about four seconds; through the middle of each doorway; an
  arm's length from the furniture; level all the way; it never zooms;
- only the view moves; a sheer curtain may stir;
- names, counts and sides, never the look: "the sofa with its 2 cushions, on the right";
- no rest words (hold, settles, lingers) and no "no" lines: naming a thing draws it.

> The pictures, in order: the [room] from its doorway, [each middle view], [the best view]. One
> continuous walk at standing eye height, unhurried, level and smooth. The view eases in past [a
> piece] on the [side], turns slowly toward [the feature], and eases out on [the best view]. The
> room is the same all the way: [the main pieces, counted], every lamp on, daylight from the
> [side] window. Only the view moves. A real, finished home, natural colours.

**Close-ups.** About four seconds each, one small move each (a slow slide, a slight curve round,
a turn across, a creep closer, a rise, a near-still drift), aimed at the middle of the subject,
never the same move twice in a row. In route A the person's own steady phone clips are best;
otherwise a close picture on a first-frame mode.

**Stairs** break every model: a short look up from the bottom, a close-up of the rail, then the
walk on the landing. Count the steps in the clip.

**Check every draft,** watched to the end, before its sharp version is quoted:

- `check_clip` each one, free: its real length (lengths drift), any cut where one walk was
  wanted, and `barely_moves`.
- `cut_frame` at a few moments, free, and lay the frames beside the room's pictures: doors and
  windows still there, furniture whole and not swapping, light steady, the floor straight, no
  corridor or room that isn't there.
- A walk that rushes: a longer clip or a shorter path, never faster. One that barely moves: a
  best view further across the room. A room that isn't there: never use that clip.
- Two tries, then keep the better one and say what is still wrong. A clip that fails twice the
  same way needs a better picture, not more words. One bad moment in a good clip goes to
  `fix-a-take`.

## 8. Stop 5, the film

- **The order:** the open (long films only, the best close-ups); the arrival with the welcome;
  the rooms in walking order, each walk then its close-up; the outro in the favourite room,
  never a toilet, a store or a hall.
- Every clip the same shape, each at its real length from `check_clip`.
- `join_clips` with the clips in order and the voice file as the `music`, `music_level` `loud`.
  It is free and needs no quote. The voice starts with the first clip, so the film starts where
  the voice does. Follow it with `check_join`.
- Captions are a studio step: `find` it, quote it, wait for the yes. Voice and music together, a
  fade, a small floor plan in the corner and labels on screen go in the person's phone editor.

## 9. Handing over

- Give the film and every picture and clip as links, in order, one line on each. Say what was
  charged as `check_jobs` reports it.
- Give the labels the film needs, and caption lines for what it couldn't show, as the owner
  stated them.
- Say what it is: route A is the real home, tidied; route B, an artist's impression from the
  plan. Sizes come from the plan or the tape, never from the film. The originals stay the
  record.
- To keep a designed room for other chats, `ask_to_save` with `kind` `place`, its room picture
  first.
- Offer one next step: an upright version (new clips from upright pictures), a second language
  (the voice translated, then joined again), or the next property.

## 10. Never

- Never change what stays with the home, hide damage, make a room look bigger, add what isn't
  there, or stage a short-let.
- Never guess a size, round one up, or leave a staged or designed picture unlabelled.
- Never describe a photo in words instead of sending it, or the look of what a picture shows.
- Never speed a clip up to fit the words, or start clips before the pictures and script are
  agreed.
- Never use a real person's face or voice without their clear yes.

