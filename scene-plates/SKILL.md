---
name: scene-plates
description: Use when the person wants a place that stays the same across pictures and clips. Covers the place note (its shape, drawn roomy enough to act in, a map with a job for every empty area, a fixed list of lights and what stays dark, light by genre, materials and air), a high master view that shows the whole layout, eye-level plates from where scenes are filmed, the reverse view with every side worked out, one light shared by every place in a film, the same place at another time or in other weather, checking each plate for stray people and against the scenes that will use it, and the person's characters placed into it. Not for making a person or an animal (use character-lock), an invented creature (use creature-design), where people stand and where the camera goes in each shot (use scene-staging), directing a clip (use video-director), or product photos (use product-shoot).
metadata:
  version: "2.1.0"
  updated: "2026-12-20"
---

# Scene plates

A place holds still when every picture of it is made from one approved picture, not from the
same words said twice. This guide writes the place down first, makes one high view of the
whole place, and then makes every other view from that picture.

Two kinds of picture, two jobs:

- **The master** looks down on the whole place from high in one corner. It shows the layout,
  so every later view can agree with it. It is a map you can see, not a film frame.
- **A plate** is an empty view at eye height, from the spot a scene will be shot from. A
  clip, or a person placed into the place, starts from a plate.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step below
is its own quote and its own yes, as that guide says. Other guides own the jobs around this
one: `scene-staging` plans where people stand and where the camera goes in each shot,
`character-lock` makes the people, `creature-design` the creatures, `video-director` the clip,
`drama-director` a whole drama episode.

## Before you start

- Call `get_my_context`. A saved place that carries a `file_id` is ready: go to stage 3, 4 or
  6. One that carries none can't be reached from here: ask the person to add its picture.
- The person's own photo of a place can be the master or a plate. Add it (the `oztend` guide,
  Files), read its light (end of stage 1), and go to stage 3.
- If the scene was staged with `scene-staging`, its floor plan, its light and its list of
  views to make are the start of the place note. Don't ask for them again.
- You must know four things. Ask one at a time, and only for what is missing.
  - **What place**, in the person's words, and when: the era, the time of day, the weather.
  - **A photograph, or drawn?** Match the characters who will stand in it.
  - **What happens there, and how big it is.** A chase needs a long clear run; a dance needs
    a ring of open floor.
  - **What it is for.** A wide screen, a phone, a square post. The shape is chosen in the
    shape field from the list in `get_details`, never written in the words.
- These have defaults. Say them, don't ask: daylight, nobody in frame, no signs that can be
  read, finished natural colour.
- Places in one film share one time of day and one weather, written once and used word for
  word in every place note, until the story moves the clock. They don't share lamps: each
  place keeps its own sources, so the light changes as the film moves. One light over every
  place looks like one long shot.

## Stage 1. The place note

Talking costs nothing. Write the note, read it back, and get the person's yes. Every picture
of the place must agree with it. A roadside canteen makes the examples.

1. **Shape and size.** One plain shape, a rough size, and its ends named by what is there: "a
   long open-fronted room, about five metres deep and twelve wide, the road along the front,
   the kitchen doorway at the back". Give a small room about twice its real width and half
   again its depth, so people have room to move in it.
2. **The map.** As the master will see it: left, middle and right, and in each, what is near,
   in the middle and far. Give every empty area a job: "a clear aisle from the road to the
   counter", "open floor in front of the counter where people queue". An area with no job
   fills with clutter. Then check the map: nothing in two places, the paths open, big things
   with clear outlines, nothing that doesn't belong in this kind of place.
3. **The stage.** The clear space for the action, sized against something in the place:
   "floor clear for a crowd of ten round the counter", "a yard wide enough for a lorry to
   turn". A middle you could walk through, and the doors closed until someone opens one.
4. **The light, as a closed list.** How many sources, and for each: what it is, where, hard
   or soft, warm or cool, what it lights and where it stops. A big source close by (a wide
   opening, an overcast sky) gives soft-edged shadows; a small or far one (a bare bulb, the
   sun) gives hard ones. Then say what stays dark: "the back corners and the kitchen doorway
   stay in shadow". Write what the light does, not what it is called: "low sun from the road
   lays bright stripes across the benches and up the front of the counter". Every source you
   name gets drawn, so name only real things in the place, and never add one for mood. The
   genre sets how much is dark: a romance bright and open; a thriller hard, about two-fifths
   of the frame in shadow; horror dim and cold; a dark fantasy half in cold shadow.
5. **Materials, by their state.** The material and its condition: "a cement floor, swept,
   worn smooth along the aisle", "blue benches, the paint rubbed through where people sit".
   Wear goes where hands and feet touch. Clean is real too.
6. **Colour on things.** A main colour, a second, one accent, each on what carries it: "sky
   blue on the benches, dark steel on the covered pots, one red plastic jug". A bare list of
   colours reads as a tint over everything.
7. **Air and weather, with what they do.** Haze softens far things. Rain darkens walls and
   ground and pools in the low spots. Wind moves every loose thing the same way.
8. **Life without people.** Signs of use, not people: "stacked enamel plates by the pots, the
   counter edge worn pale". Leave out little story details (a door left ajar, a bag left on a
   bench): they start a story nobody asked for.
9. **The camera feel.** Like a film, or like a phone. Never both.
10. **The last line.** A reprise of the few facts that must survive a long prompt: "Counter
    and pots on the left, three benches on the right, the kitchen doorway at the back, one sun
    source from the road, nobody in it." It closes every prompt for this place.

To match the person's own photo, read its light first: the brightest spot and what lights it,
where the source is and from which side, hard or soft, its colour, any second source, what
stays dark, and whether the air shows. If this app can't show you pictures, ask the person.
These words are only for views the photo can't show. The photo is still sent every time.

Words that pull a still off course (`video-director` has the general list of words that get
drawn):

| Said | What it does | Say instead |
|---|---|---|
| "Warm" on its own | Tints every grey orange | Warmth on one source and what it lights |
| "Raw", "old", "gritty" | Dirt and streaks everywhere | The material, kept, worn where it is touched |
| "Cream", "pale", "off-white" | Turns beige | "White" |
| A year, or "of the period" | Real, branded things of that time | The era in materials and shapes, all made up |
| A style named after a place or a decade | That whole place and time arrive | The shapes and materials you want |
| "Cinematic", "moody", "natural light" | Flat light everywhere | The closed list of sources |
| A picture-phrase ("a blade of light") | The thing named appears | What the light does to the floor |
| A soft, toy-town look on a wide view | It looks like a model | Sharp near to far, with air between |
| Size words such as "ultra-detailed" | Change the look, not the size | The size field in `get_details` |

## Stage 2. The master

- `find` with `kind` `model` and `makes` `image`: a model that works from words. Most recipes
  add people, products or lettering, so use one only if `find` shows a recipe made for empty
  places.
- Write it from the note, in plain sentences, in this order:

> A high view of [the place], [time and weather], from the upper corner above [landmark],
> looking down across the whole space towards [landmark]. Two walls and the floor are in view,
> the layout reads at once, sharp from near to far, its lines straight. [Shape and size.] [The
> map, left to right and near to far, with each empty area's job.] [The light list, and what
> stays dark.] [Materials by state.] [Colours on things.] [Air.] The place stands empty of
> people; life shows only in [signs of use]. [The last line.]

- Outdoors, the same idea: from a raised point (a rooftop, a bank, a balcony) looking across.
- Signs: blank, or a few exact words in quotes on something that would carry them, such as a
  painted board. Long or small writing comes out scrambled.
- Give a number only where getting it wrong would spoil the picture: "exactly three benches".
- Far things are shapes, not details. Texture belongs on what is near the camera.
- Before quoting, read the prompt for lines that fight: empty and a busy crowd; sharp
  throughout and a soft background; a sun and a night sky; a source not on the list; one thing
  in two places. Fix them first.
- If the quote's answer carries `adjustments` or `notes`, say them with the price.
- The person picks the master. Keep its `file_id` from the job's results.

## Stage 3. Plates and other views

Always from the master, or from an approved plate of the same spot. Never from a copy of a
copy: it drifts.

- `find` something that works from a picture: a picture model with `takes_files` true, or an
  editing tool (`kind` `tool`) that changes a picture the way it is described and takes
  pictures to follow. Send the master's `file_id` where `how_to_quote` says.
- Every view says three things: where the camera now stands, by landmarks, and how high;
  which side of this frame each big thing and each light is on now; what comes into view.

**The eye-level plate.** From where a scene will be filmed, at a standing person's eye
height. It shows what sits behind a standing person. A soft background is fine here: say what
is sharp and what falls soft behind it.

**The reverse.** The camera at the other end, looking back. Two things make it work:

- Write the new side of every big thing: "the counter, on the left before, is now on the right
  of the frame". Left out, the tool tends to hand back the same view.
- Describe the side nobody has seen, the one behind the master's camera. No picture shows it
  yet: "the road edge, a gutter with a plank across it, a mango tree, a parked motorbike".
  Ask the person what they picture there first.

The lights don't move in the place. What changes is the side of the frame they come from.

> The same place as in the first picture: the same walls, objects, materials, colours and
> light. Now from the kitchen doorway at eye height, looking out to the road. The counter and
> pots are now on the right of the frame, the benches on the left. [The unseen side, from the
> note.] The low sun now comes from the road ahead, and the benches' shadows fall towards us.
> The place stands empty of people. [The last line, sides swapped.]

**Closer views.** Where the action happens; one detail. Make only the views the story needs.

- Every side a clip will look at needs a picture or words. A model fills an unseen side with
  more of what is in front.
- If a view comes back squeezed, or the same as the master, make it as a new picture from the
  note's words with the master sent as a reference.
- On the Oztend website the person can also turn round a picture with the Image Editor's
  Angles, or make Another view of a saved place on its Worlds page. Those start there.

## Stage 4. Another time, other weather

A new time of day is safest as a new picture: the master sent, the note's map and materials
unchanged, and a new light list. Light painted over a finished picture tends to squeeze the
space, and a lamp named in those words tends to appear as a new object.

For a small change, `find` with `kind` `tool` for the one that changes light and colour and
keeps everything else. Say that nothing moves, then what the light does to surfaces, naming
only sources the place already has:

> The same place and the same camera; nothing moves. Now after dark: the bare bulb already
> hanging over the counter is the only light, a hard yellow pool on the pots and the floor in
> front of them, the benches fading into shadow, the road outside a deep blue band.

Weather the same way, by what it does: rain darkens the cement and the benches, drips from the
roof edge in a line, and pools by the step.

On the Oztend website, the Image Editor's Colour changes colour and light at no cost, and its
Relight adds light from where the person places a lamp.

## Stage 5. Check each plate against its scenes

Before any clip, take each scene that will use the plate and check it against the picture:

- **Is anyone in it?** A plate asked to be empty can still come back with a person: in one
  test, six of eight did. Look at every plate before it is used. A person left in a plate
  turns up in every clip made from it: make it again.
- Is the stage big enough for what happens, at the size it happens?
- Are things where the scene needs them: the door the character comes in by, the window on
  the side the light must come from, a roof high enough for the jump?
- A place seen inside and outside shares its details exactly: the same blue benches from the
  road as from the counter.
- One place picture per clip is best, two at most. A close picture of one surface puts every
  shot on that surface. A big place needs a wide or high view to feel big.

Fixing the plate now costs one picture. Finding the fault in a clip costs a clip.

## Stage 6. People in the place

Send the plate and the character files together. Never rebuild either from words.

- The character files come from `character-lock`: the reference picture, and the sheet when
  the whole body shows.
- `find` with `kind` `tool` for the one that puts a person into a new scene. Its blanks take
  the person, a picture of the scene, and the person's promise that they may use the face: ask
  it as the `oztend` guide says. Or use a picture model whose `files` has room for several.
- Say where they stand, by landmark and side of the frame, what they do and which way they
  face. Then make them belong:
  - **Weight.** Feet on the floor, weight in the seat, the cushion pressed under them.
  - **In front of them.** What passes before them: a bench back, a doorframe.
  - **Light.** From the place's list: the same side, hardness and warmth. A dark face keeps
    its depth and colour, with light reaching the eyes; never grey or lightened.
  - **Shadow.** On the floor beside them, falling the way the place's shadows fall.
  - **Focus and grain.** The same as the plate's.
  - **Size.** Against something beside them: the counter, the doorway.

> The person from the first picture stands behind the counter in the second picture, left of
> centre, one hand on a pot lid, facing the road. The low sun lights her from the front, warm
> and hard, and her shadow falls back towards the kitchen doorway. The counter hides her below
> the waist. Everything else in the place stays as it is.

- A character reference is flat-lit on purpose, so the place's light can fall on it.
- More than one person: place one, let the person see it, then place the next into that.
- A real person follows `character-lock`'s rule on consent.
- This still is the best first frame for a clip. See `video-director`.

## Keeping it

- Remember which `file_id` is the master, each plate, each view and each time of day for as
  long as this chat lasts. They are for the tools, never read out to the person.
- Keep the place note, its last line and the film's light line. Later prompts reuse them word
  for word.
- The files are in the person's Oztend library. To keep the place for other chats and for
  Oztend's studios, call `ask_to_save` with `kind` `place`, the name, the files and `about`
  from the note. Put first the plate people will most often be placed into: it becomes the
  place's own picture. The master goes next, then the other views.
- That saves nothing. Give the person the link: they confirm the pictures are theirs to use
  and save the place on Oztend themselves. It is ready as soon as they do, and
  `get_my_context` lists it.
- In a new chat, call `get_my_context` first. If the place isn't there, `list_library` with
  `kind` `image` shows the newest pictures with previews. Files carry no names, so show the
  likely ones and let the person point.
- Ready places are kits in the Academy at https://oztend.com/academy: thirty drama places,
  twenty of them African; sixteen new views from one photo; and two trailer styles with the
  light of every place written out.

## When something is off

Change one thing, say what you changed, and quote again. A changed job is a new quote and a
new yes.

| What the person sees | What to change |
|---|---|
| Clutter in the empty parts | Give each empty area a job in the map. |
| People in the plate | Make it again: "The place stands empty of people; life shows only in [signs of use]." A what-to-avoid field only if `get_details` lists one. Never use a plate with a person in it. |
| People have no room to move | Make the room about twice as wide and half again as deep as real. |
| One thing appears twice | Look through the map for anything named twice, and say how many there are. |
| Flat, even light | The closed list of sources, and what stays dark. Take out mood words. |
| A lamp appears that the place hasn't got | A light word was used for mood. Name only the place's own sources. |
| The reverse came back as the same view | Write every big thing's new side of the frame. |
| Master and reverse disagree | Work the map out again as the new camera sees it; what was left is now right. |
| Furniture moves between views | Make the view from the master, not another view. Turn the camera less. |
| The light swaps sides | The lights stay in the place. Say which side of this frame each comes from now. |
| A night or rain version squeezed the space | Make that time as a new picture, with the master sent. |
| It looks like a model | Sharp near to far, real sizes, air between near and far. |
| Dirt and streaks everywhere | The material kept, worn only where it is touched. |
| White came out beige, or greys went orange | "White", not "cream". Warmth on one source only. |
| Real old products in a period place | The era in materials and shapes, all made up. |
| A stray story detail | Take it out of the note. |
| Signs show scrambled letters | Blank signs, or a few exact words in quotes. With a recipe, an engine `get_details` marks good with words. |
| It looks half film, half phone | Pick one and say only that. |
| A placed person looks stuck on | Go through the belonging lines: weight, in front, light, shadow, focus, size. |
| A placed person's face changed | Send the character's reference picture, not only the sheet. See `character-lock`. |
| A clip invents what was behind the camera | That side needs its own picture or words (stage 3). |
| The job is refused for what it shows | Say so plainly. Don't reword it. |

## Never

- Never put people in the master or a plate.
- Never make a second view from words alone once a master exists.
- Never describe a plate or a character in words when the file can be sent.
- Never name a new lamp in words that repaint a finished picture.
- Never say from memory what a model takes. `get_details` says, each time.
- Never tell the person a place is saved on Oztend when it is a file in their library.
- Never make views the person didn't ask for.
