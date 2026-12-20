---
name: interior-concept-director
description: Use when the person has a photo of a room and wants to see it redesigned on their Oztend account. Covers the few questions to ask (what the room is for, the budget feel, who lives there, what must stay), three truly different design directions, a style written surface by surface, the brief with frame shares and words that break interior pictures, the redesigned still, tidying, staging an empty room and showing a renovation honestly, matching views from other spots, several rooms told apart, an optional before-and-after or walk-through clip, the checks for doors, windows, placement and sizes that could not exist, and handing over. Not for a walkthrough film of a whole home for a listing (use property-film-director), an empty place or a set for a story (use scene-plates), pictures of a product (use product-shoot), or one quick change to a picture (use oztend).
metadata:
  version: "1.1.0"
  updated: "2026-12-20"
---

# Interior concept director

Most room redesigns go wrong in the first line: "make it modern" lets the model move the
window too. This guide works the other way round. From the person's photo and a few
answers, offer three directions that really differ, let the person pick one, write a brief
that says what may change and what must stay, and only then make it on their Oztend
account. Every result is a design idea made with AI, never a plan to build from.

The `oztend` guide's rules hold here: the money rule, refusals, files, jobs and results.
If it isn't loaded, read it with `get_guide`, topic `oztend`. `scene-plates` has the craft
of views that agree, and `video-director` the craft of a clip. A walkthrough film of a whole
home for a sale or a rental, from photos or a floor plan, is `property-film-director`'s.

Oztend's Academy (oztend.com/academy) has a free guide, Words that break interior pictures,
and paid kits that fit here: Room styles bible (looks surface by surface), Listing pictures
(tidy, stage and renovate honestly) and Floor plan to 3D plan. If the person gives you one,
follow its plan exactly; this guide's rules still hold. If not, mention the one that fits
once, plainly, never as a push.

## 1. Before you start

- Call `get_started` if you haven't in this chat. If `can` doesn't include making things,
  say so; the directions are still free to talk through.
- What Oztend makes here: the redesigned room from the person's photo, with an editing
  tool that changes a picture as described; matching views; the same room in new light; a
  sharper finish; and clips from those pictures, joined with `join_clips` for free.
- What it does not do: measure the room, draw plans a builder can use, find or price
  furniture, or post anything. Say so with the directions, not at the end.

## 2. Ask little

Ask one question at a time, and only for what is missing. Give short choices where you
can. No answer yet means wait; it is never a yes.

1. **The photo.** If they mean a room they saved, look in `get_my_context` first: a saved
   place may carry a `file_id`. Otherwise add the photo the way the hub's Files section
   says. A good photo is level, in daylight with the curtains open, taken from a corner or
   the doorway, with the door and every window in frame, and nothing private and nobody in
   it. If theirs is dark, crooked or cluttered, say so now: a better photo is the cheapest
   fix there is. Two or three more from other spots, at the same height and in the same
   light, make views that hold far better than views a model has to imagine.
2. **What the room is for, and who lives there.** Sleep, work, guests, children, a couple,
   pets, someone who needs room to move. This decides the furniture more than any style.
3. **The budget feel.** A light refresh (paint, textiles, lamps, art), a fuller redo (new
   furniture), or no limit (new floor, built-in storage). Never ask for a figure.
4. **What must stay.** The walls, the windows, the door, the ceiling and the camera view
   always stay. Ask what else does: the bed, the floor, a family piece.

Choose the rest yourself and say it in one line the person can change: one style for the
room, daylight from the photo's own window, and the photo's shape. Clips keep the shape of
the picture they start from, so a phone feed wants an upright photo.

## 3. Three directions that really differ

Talking costs nothing. Offer three directions in one message, each short enough to judge
at a glance. Three colour schemes for one idea are one idea: change how far the room goes
and what it is built round.

| direction | what it does |
|---|---|
| Close to now | Keeps the furniture where it is; changes colour, textiles, lamps and art. Suits a light refresh. |
| Built round the use | The same walls, with furniture chosen and placed for how the room is lived in: a desk by the window, storage, a reading corner. |
| A strong look | One style carried through every surface, for a change they can feel the moment they walk in. |

For each direction, write:

- **A name**, two or three words.
- **The style**, named and said in plain words ("warm minimal: soft whites, pale oak,
  rounded shapes, little on show"). A style name alone is read differently every time.
- **The style surface by surface**: walls, floor, ceiling, doors and what hangs at the
  windows, each in a few words; then two or three hero pieces; plants one a line (the plant,
  its pot, its height). Colours as materials ("limewashed clay", "pale oak"), each on a thing
  ("walls warm white, sofa sage green, rug oatmeal").
- **The light**, from the photo's own window. **What changes and what stays**, a line each.
- **Who it suits**, from their answers, and what it asks of the budget feel.

Then ask which one, or which parts of two. One style a room: two in one brief give neither.

**Several rooms with one job** (three bedrooms, two offices): give each a four-part
difference line: its headboard or feature wall, its textile colour, its lamp and one accent
piece. Otherwise they come back as one room.

## 4. The brief

The chosen direction becomes a short brief. Show it to the person before any price: a
change to the words is free. It is reused in every step that follows.

> Redesign this room in [style]: [a few plain words]. Materials: [three or four].
> Colours: [colour on thing], [colour on thing], [colour on thing]. Light: [time of day],
> from the [left or right] window, as in the photo. Change only: [the list, with plain
> sizes]. Keep exactly as they are: the walls, every window and the door in the same place
> and size, the ceiling, the floor plan and the camera view.

- The shorter the change list, the more of the real room survives. Use plain sizes ("a
  three-seat sofa", "a double bed"), and leave the floor off unless they want a new one.
- **Frame shares** pin the room: each door, window and large piece as a share of the frame
  ("the window fills the right third"), and what the frame's edges cut ("the bed's foot is
  cut by the bottom edge").
- **Which picture wins:** the person's own photo, then a reference for that room, then what
  most references share. Never average two references.
- **Words that break interior pictures:** "3D render", "CGI", "plastic", "real-estate
  photo", "photorealistic", "film grain", "cinematic", "deep shadows", "dark corners",
  "vignetting", "chipped", "worn", an "abstract painting" left undescribed, light from
  outside the frame, and any "no [thing]" line. A screen or TV is "switched off, glossy
  black", or it lights up.
- Pictures say what words can't: a fabric, a wood, a paint card. Use only the person's own
  pictures, send them as files, and give each a job in the brief ("the colours of the
  second picture"). Leave out pictures with a brand or logo on show.

## 5. The redesigned room

- Try `find` with `kind` `recipe` and plain words (room, interior, bedroom) first. Use a
  recipe only if its `preview` shows a real room redesigned from a photo.
- Otherwise `find` with `kind` `tool` for the one that changes a picture as described.
  `get_details` lists its blanks: the photo goes in the picture blank, the brief in the
  words, and the person's guide pictures in the blank for pictures to follow.
- Or use a picture model whose `get_details` shows it `takes_files`, with the photo first
  and the guide pictures after it.
- `quote`, say the price with any `adjustments` or `notes`, and start only after the yes.

Judge the result beside the photo, in this order, yourself first if this app lets you see
pictures: the window and the door (same number, size and place); the walls and ceiling
(straight, upright, same height); the light (from the window, shadows falling away); the
furniture (real sizes, on the floor); and only then the style. A handsome room with a
moved window is no use for anything that follows.

When one is right, offer the editing tool that makes a picture sharper and larger. That
picture is the redesign: keep its `file_id`.

**Three other jobs on the same photo**, each its own brief:

- **Tidy:** list the clutter to remove, item by item. Lift only the dark areas you name.
  Never write "bright", "brighter", "relight", "clean white" or "studio light": the walls
  bleach and the windows burn out. Check the windows still show the view, and that upright
  lines stay upright.
- **Stage an empty room:** its own walls, floor and windows stay; the style is for the
  pieces only, never taken from a reference's walls or floors. One rug, lamps on, a sheer
  and a full-length curtain drawn open at every window, every piece clear of doors and
  windows.
- **Show a renovation:** name each thing that stays in one sentence; each old piece is
  replaced by a new one of the same size in the same place. For a listing, say it is a
  design idea, not the room as it is.

## 6. Matching views and new light

Each view is its own quote and its own yes. Make only the views the person asks for.

- **From their other photos (best).** The same editing tool: the new photo in the picture
  blank, the redesign in the blank for pictures to follow.

> Redesign this room to match the reference picture exactly: the same furniture, colours,
> materials and light, seen from this spot. Keep the walls, every window and the door of
> this photo exactly where they are. Anything both pictures can see must look the same.

- **From the redesign alone.** As `scene-plates` stage 3 says, with a small turn of the
  camera, and one thing a side: "door on the left, window ahead, bed on the right". The
  far side of the room is invented, so check those views harder.
- Always from the redesign, never from another view: a copy of a copy drifts.
- **Evening, or lamps on.** `find` with `kind` `tool` for the one that changes light and
  colour and keeps everything else: "The same room and the same camera. Nothing has moved.
  Now evening: the two lamps are on, with warm pools of light on the floor."

## 7. Clips, only if asked

Every clip is quoted once its pictures exist, and each is its own yes. `find` with `kind`
`model` and `makes` `video`, and read each model's modes in `get_details`.

- **Before and after.** Only on a model whose `get_details` shows a last frame: the
  person's photo opens the clip, the redesign of the same view closes it. "The camera
  stays completely still. The room changes slowly from the first picture into the last,
  piece by piece. Each piece stays whole. The window, the door, the walls and the ceiling
  never move." If the two pictures don't line up, the middle melts: redo the still first.
- **A walk-through.** For a film of a whole home, use `property-film-director`. For one
  room: the views in walking order, each a small step from the last: a first and a last
  frame walk between two; a model that takes frames in between passes through several, as
  `get_details` says. A slow walk forward or a slow turn holds; fast spins, flying up and
  doorways into rooms not made break the room.
- **Them in their room.** Their own clip filmed at home, on a model whose `get_details`
  shows a mode that edits a clip with pictures to follow. Keep the person, the camera path
  and the timing; change only the room, and match the light on them to it.
- Make a draft first where the model offers one. Join clips with `join_clips`, free, as
  the `short-film` guide says, each ending on a calm moment.

## 8. Rooms that can't exist

Check every picture and clip, say plainly what you found, and never pass on a room that
breaks one of these as finished.

- **Doors.** The same number, in the same places, a little taller than a tall person, and
  opening onto somewhere: not into a wall, a bed or a wardrobe.
- **Windows.** The same number, size and place. The light comes from them, and the view
  outside stays the same in every picture.
- **Scale.** A seat at about knee height, a table at about hip height, a bed a little
  longer than a tall person, a ceiling well above a standing head.
- **Living.** A path a stride wide from the door to the bed, the sofa and the window;
  wardrobe doors that can open; a bed someone can get into. Every seat passes the sit test:
  a person could sit there. Chairs face their table; a sofa sits well back from what it
  faces; one feature on a wall; an open door lies flat, away from the path; a sill behind a
  sheer curtain stays clear.
- **The framing.** Lay the result beside the photo by eye: the doors, windows and big
  pieces fill the same shares of the frame, cut by the same edges.
- **Lines and clips.** Straight upright walls, floorboards that don't bend, nothing
  floating or half-sunk. In a clip: walls that slide, furniture that melts or swaps, a
  room that grows, light that jumps sides.

## 9. When something is off

Change one thing, say what you changed, and quote again. Every fix is a new job at its own
price.

| what the person sees | what to change |
|---|---|
| The window or door moved | Say the keep list again at the end of the brief, and "do not add or remove any window or door". |
| Too little or too much changed | Firmer words ("replace the bed", not "update the bed"), or a shorter change list and the keep list said twice. |
| The style is off | Change one line of the brief. Three lines at once, and nobody knows which one worked. |
| Furniture the wrong size | Give plain sizes in the brief, and the thing it stands beside. |
| One small thing is wrong | A change in words naming only that thing. To brush over it by hand, the person can use Mark and change in Oztend's Image Editor. |
| Views don't agree | Make each view from the redesign, not from another view. A smaller turn. |
| The clip melts in the middle | Pictures closer in layout, a shorter clip, or a still camera. |
| It was refused for what it shows | Say so plainly. Don't reword it to get past the refusal. |

## 10. Handing over

- Give the pictures and clips as links, in order, one line on each, with previews if this
  app can. Say what was charged as `check_jobs` reports it: `credits_charged`, and
  `credits_given_back` for anything that failed. Don't add figures up unless asked.
- Say what it is: a design idea made with AI. Before anyone buys, orders or builds from
  it, they measure the real room and check with someone qualified. Shared, it is said to
  be made with AI.
- To keep the new room for other chats and Oztend's studios, call `ask_to_save` with
  `kind` `place`, the redesign first, then its views, and `about` from the brief. Give the
  person the link; they save it on Oztend themselves.
- Offer one next step: another of the three directions, or the next room.

## 11. Never

- Never promise that a room can be built, that furniture will fit, or what it would cost.
- Never move, add or take away a wall, a window or a door unless the person asked. If one
  moved, say so.
- Never name a shop, a brand, a furniture maker or a real designer, or copy a real home.
- Never describe the photo in words instead of sending it.
- Never put people in the room unless asked, nor a real person without their clear yes.
- Never make views or clips before the person has agreed the redesign.
