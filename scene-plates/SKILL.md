---
name: scene-plates
description: Use when the person wants a place that stays the same across pictures and clips. Covers an empty plate of a room, a street or a landscape, matching views of that same place, the same place by day and by night or in other weather, the person's characters placed into it, and a first frame for a clip. Not for making or fixing a character (use character-lock), for directing movement in a clip (use video-director), or for a product shot, advert or poster that a recipe already makes.
metadata:
  version: "1.0.1"
  updated: "2026-12-06"
---

# Scene plates

A plate is a picture of a place with nobody in it. Make it once, make every other view
from it, and the place holds still while people and stories move through it.

The `oztend` guide's rules hold here: the money rule, the files, the refusals, the two
voices. If it isn't loaded, read it with `get_guide`, topic `oztend`. Each paid step
below is its own quote and its own yes, as that guide says.

## Before you start

- Call `get_my_context`. The place may be saved already. A saved place that carries a
  `file_id` is the plate: go to stage 3 or 4. One that carries none can't be reached
  from here: ask the person to add its picture.
- The person's own photo of a place can be the plate. Add it (the `oztend` guide,
  Files) and go to stage 3.
- You must know four things. Ask one at a time, and only for what is missing.
  - **What place**, in the person's own words, and when: the era and the time of day.
  - **A photograph, or drawn?** Match the characters who will stand in it.
  - **What happens there.** A plate needs clear room for it.
  - **What it is for.** A wide screen, a phone, a square post: that sets the shape,
    chosen from the list in `get_details`.
- These have sensible defaults. Say them, don't ask: eye level, a wide view, daylight,
  nobody in frame, no signs that can be read.

## The method

Four stages. Each ends with something the person sees and agrees to before the next one
is quoted.

### Stage 1. The place in words

Talking costs nothing. Write a short place note and read it back. It is the map every
view must agree with.

- **Layout.** What is on the left, on the right, in the middle and far off. Where the
  door and the windows are.
- **Light.** Three things, always: where it comes from, how hard it is, how warm it is.
  "Low sun through the left-hand windows, hard-edged, warm amber." Say what the light
  does to the floor and the walls. Name a lamp only if the lamp should be in shot.
- **Colour.** Say each colour as what it is on: "deep green on the walls, worn brass on
  the handles". A bare list of colours reads as a tint over everything.
- **Air.** Clear, hazy, dusty, steamy, raining. Say what it softens: "a thin haze that
  softens the far wall".
- **Camera.** Like a film, or like a phone. Never both: they pull against each other.

### Stage 2. The master plate

- Use a picture model that works from words: `find` with `kind` `model` and `makes`
  `image`. Most recipes add people, products or lettering, so use one only if `find`
  shows a recipe made for empty places.
- Write it in plain sentences, from the place note:

> A wide, eye-level photograph of [the place], [time of day], with nobody in it.
> [Layout: what is near, in the middle and far; what is left and right.] [Light: from
> where, how hard, how warm, and what it falls on.] [Colours, each on its thing.] [Air.]
> [One or two surfaces: wet tarmac, dusty boards.] Clear, open floor [where the people
> will be]. [Shot like a film still, or shot on a phone.]

Composing it:

- Put the main feature off-centre, about a third of the way in from one side.
- Leave the spot for the people open and well lit.
- Give it depth: something near, something in the middle, something far.
- Keep the horizon level, and the camera at a height a person could hold it.
- Describe only what a camera would catch from there. Far things are shapes, not
  details.
- Signs tend to come out as scrambled letters. Ask for blank signs, or give the exact
  words in quotes.
- If the quote's answer carries `adjustments`, tell the person what Oztend set or left
  out before you ask for their yes.

The person picks the master. It is the file every other view is made from. Keep its
`file_id` from the job's results.

### Stage 3. Matching views, and day or night

Always from the master, never from another view. A copy of a copy drifts.

- `find` something that works from a picture: a picture model with `takes_files` true,
  or an editing tool (`kind` `tool`) that changes a picture the way it is described.
- Send the master's `file_id` in its picture input. A model takes file ids in `values`,
  under the field that `files` lists. A recipe or an editing tool takes them in
  `files`, under the blank's name. `how_to_quote` says which.
- Write only the change, and what must stay:

> The same place as in the reference picture, exactly: the same walls, furniture,
> colours and light. Now seen from [the far end, looking back at the door]. [What comes
> into view, from the place note.] The window light now falls from the right of the
> frame. Nobody in it.

- Light belongs to the place, not to the frame. When the camera turns, say which side
  of the frame the light now falls from.
- Useful views: the reverse of the master, a closer view of where things happen, one
  detail. Ask which the story needs, and make only those.
- Another time of day or other weather is the same plate with new light. `find` with
  `kind` `tool` for the one that changes light and colour and keeps everything else:

> The same place and the same camera. Nothing has moved. Now night: the sky is dark,
> the room is lit by the two wall lamps on the left, with warm pools on the floor and
> cool blue at the window.

- Each view is its own quote. Read the list back with each price, and get a clear yes.

### Stage 4. People in the place

Send the plate and the character files together. Never rebuild either from words.

- The character files come from the `character-lock` guide: the reference picture, and
  the sheet when the whole body shows.
- `find` with `kind` `tool` for the one that puts a person into a new scene. Its
  `get_details` lists a blank for the person and one for a picture of the scene. Or use
  a picture model whose `files` has room for several reference pictures.
- Say where they stand, what they do, which way they face, and how the place's light
  meets them:

> The person from the first picture stands [where in the place], [doing what], facing
> [which way]. Lit as the place is lit[: the light words from the place note, if there
> is one]. Their feet are on the floor, with a soft shadow under them. Everything else
> in the place stays as it is.

- A character reference is flat-lit on purpose, so the place's light can fall on it.
- For more than one person, place one, let the person see it, then place the next into
  that result.
- A real person placed in a scene follows the `character-lock` guide's rule on consent.
- This still is the best first frame for a clip. See the `video-director` guide.

## Keeping it

- Remember which `file_id` is the master, each view and each time of day for as long as
  this chat lasts. They are for the tools, never read out to the person.
- Keep the place note. Later prompts reuse its light and colour words unchanged.
- The files are in the person's Oztend library. To keep the place for other chats and
  for Oztend's studios, call `ask_to_save` with `kind` `place`, the name, the master
  plate first, then its other views, and `about` from the place note. The first picture
  becomes the place's own.
- That saves nothing. Give the person the link: they confirm the pictures are theirs to
  use and save the place on Oztend themselves. It is ready as soon as they do, and
  `get_my_context` lists it.
- In a new chat, call `get_my_context` first. If the place isn't there, `list_library`
  with `kind` `image` shows the newest pictures with previews. Files carry no names, so
  show the likely ones and let the person point.

## When something is off

Change one thing, say what you changed, and quote again. A changed job is a new quote
and a new yes.

| What the person sees | What to change |
|---|---|
| Furniture or walls move between views | Make the view from the master, not from another view. Say the layout in the place note's words. Ask for a smaller turn of the camera. |
| The light swaps sides | Say where the light comes from in the place, and which side of this frame it falls from. |
| People appear in the plate | Say "empty, nobody in frame". Use a what-to-avoid field only if `get_details` lists one. |
| Signs show scrambled letters | Ask for blank signs or fewer of them. For real words, give them in quotes, and with a recipe pick an engine that `get_details` marks as good with words. |
| The place looks flat | Add something near the camera, a little air (a thin haze), and one clear light with a direction. |
| Mist covers everything | Say how thin the air is and what it softens, not "foggy". |
| The night view changes the room | Use the tool that changes light and colour. Say "the same camera, nothing has moved". |
| It looks half film, half phone | Pick one and say only that. |
| No room for the people | Name the clear floor and where it is. Take things out of the note, not the frame. |
| A placed person looks stuck on | Give the plate's light in the same words, add the shadow under their feet, and say what they stand beside for size. |
| A placed person's face has changed | Send the character's reference picture, not only the sheet. See the `character-lock` guide. |
| The job is refused for what it shows | Say so plainly. Don't reword it. |

## Never

- Never put people in the master plate.
- Never make a second view from words alone once a plate exists.
- Never describe a plate or a character in words when the file can be sent.
- Never say from memory what a model takes. `get_details` says, each time.
- Never tell the person a place is saved on Oztend when it is a file in their library.
- Never make a set of views the person didn't ask for.
